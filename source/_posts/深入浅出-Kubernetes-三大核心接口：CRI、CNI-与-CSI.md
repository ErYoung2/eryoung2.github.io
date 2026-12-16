---
categories: 云原生
cnblogs_id: '23876377'
date: 2026-12-04 20:59:41
tags: k8s
title: 深入浅出 Kubernetes 三大核心接口：CRI、CNI 与 CSI
---

# 深入浅出 Kubernetes 三大核心接口：CRI、CNI 与 CSI

在云原生领域，Kubernetes（K8s）之所以能够成为容器编排的事实标准，很大程度上归功于其**高度可扩展的插件化架构**。Kubernetes 本身并不直接“制造”容器、搭建物理网络或提供底层存储，而是将自己定位为“控制平面与编排大脑”，通过定义清晰的**标准接口**，把计算、网络、存储的具体实现彻底解耦并交给社区与生态厂商。

这三大支柱接口，正是我们常说的 **CRI、CNI 与 CSI**。

本文将带你全面梳理这三者的设计初衷、核心原理、主流实现，以及当一个 Pod 启动时，它们是如何协同工作的。

---

## 一、全局视角：三驾马车各司其职

如果把一个 Pod 的运行比作搭建一栋房子：
* **CRI（Container Runtime Interface，容器运行时接口）**：负责“盖房子并启动家电”，即容器与镜像的全生命周期管理（**计算维度**）。
* **CNI（Container Network Interface，容器网络接口）**：负责“通水通电通宽带”，即为 Pod 分配 IP 并打通容器间的通信链路（**网络维度**）。
* **CSI（Container Storage Interface，容器存储接口）**：负责“提供仓库与储物柜”，即持久化存储卷的创建、挂载与卸载（**存储维度**）。

```mermaid
flowchart LR
    Kubelet["kubelet (节点代理)"]
    APIServer["kube-apiserver"]

    Kubelet -- "gRPC (Unix Socket)" --> CRI["CRI 实现 (containerd / CRI-O)"]
    CRI -- "调用 CNI 二进制 (stdin JSON)" --> CNI["CNI 插件 (Calico / Cilium / Flannel)"]
    Kubelet -- "gRPC (Unix Socket)" --> CSINode["CSI Node 插件 (DaemonSet)"]
    APIServer <-- "Watch PVC/PV/VolumeAttachment" --> CSIController["CSI Controller + Sidecar (Deployment)"]
```

---

## 二、CRI：容器运行时接口

### 1. 为什么需要 CRI？
在 Kubernetes 早期版本中，对容器运行时的调用是**硬编码**在 `kubelet` 源码中的。最初 `kubelet` 只支持 Docker，后来为了引入 rkt，代码里开始充斥大量的 `if/else` 分支。每增加一个新的容器运行时，都要修改 Kubernetes 核心代码，这种紧耦合让社区和第三方开发者都苦不堪言。

为了解决这个问题，Kubernetes 在 1.5 版本正式引入了 **CRI**。

### 2. 核心原理与通信方式
CRI 是一套基于 **gRPC** 的客户端-服务端协议，通过本机 **Unix Domain Socket** 进行通信：
* **客户端**：`kubelet`。
* **服务端**：实现了 CRI 接口的容器运行时（称为 CRI Shim 或原生支持 CRI 的运行时）。

CRI 协议主要包含两组 gRPC 服务：
1. **`RuntimeService`**：负责 Pod Sandbox（沙箱，即 Pod 的共享网络与资源边界，通常表现为一个 `pause` 容器）和业务容器的生命周期管理（创建、启动、停止、删除、状态查询、执行 `exec` 命令等）。
2. **`ImageService`**：负责容器镜像的管理（拉取、列出、删除、获取镜像文件系统信息等）。

### 3. 历史插曲：为什么 K8s 移除了 Docker？
很多人曾经困惑：“K8s 弃用 Docker 是不是不用 Docker 镜像了？”其实并非如此。

Docker Engine 诞生于 CRI 出现之前，自身并没有原生实现 CRI 接口。Kubernetes 为了兼容 Docker，在 `kubelet` 内部维护了一个名为 `dockershim` 的转换层。随着生态成熟，Kubernetes 发现 `containerd`（原本就是 Docker 底层剥离出来的运行时）和 `CRI-O` 等运行时已经**原生支持 CRI**，维护 `dockershim` 成了多余的负担。于是 Kubernetes 在 1.20 宣布弃用、并在 **1.24 版本正式移除了 `dockershim`**。容器镜像依然遵循 OCI（Open Container Initiative）标准，Docker 构建的镜像完全可以无缝运行在 `containerd` 或 `CRI-O` 上。

* **常见 CRI 实现**：`containerd`、`CRI-O`、`cri-dockerd`（第三方桥接）。

---

## 三、CNI：容器网络接口

### 1. 为什么需要 CNI？
与 CRI 不同，**CNI 并非 Kubernetes 独创**，它最初由 CoreOS 发起，现已成为 CNCF 托管的通用容器网络规范（Mesos、Podman 等也使用它）。

容器网络方案百花齐放：有的基于 Overlay 隧道（如 VXLAN），有的基于路由直连（如 BGP），还有的利用现代 Linux 内核的 eBPF 技术实现高性能转发。CNI 的目标就是用最简单的方式，屏蔽底层网络实现的差异，只专注做好一件事：**配置容器的网络接口与 IP 地址**。

### 2. 核心原理与调用方式
相比于 CRI 和 CSI 使用 gRPC 长驻进程通信，CNI 的设计极其轻量——它采用**可执行二进制文件 + 环境变量 + 标准输入/输出（JSON）**的规范：

1. **配置与二进制目录**：
   * 网络配置文件默认存放在 `/etc/cni/net.d/`（JSON 格式，定义网段、插件类型等）。
   * 插件可执行文件默认存放在 `/opt/cni/bin/`。
2. **谁来调用 CNI？**
   在现代 Kubernetes 架构中，由**容器运行时（如 `containerd` 的 CRI 插件）**在创建或销毁 Pod Sandbox 时，直接调用 CNI 插件。
3. **执行过程**：
   运行时通过环境变量传递上下文（如 `CNI_COMMAND`、`CNI_CONTAINERID`、`CNI_NETNS`、`CNI_IFNAME`），并将 `/etc/cni/net.d/` 中的配置通过标准输入（`stdin`）传给 CNI 二进制文件。
4. **核心操作指令（`CNI_COMMAND`）**：
   * `ADD`：将容器加入到指定网络（通常包括创建 veth pair、一端放入容器 Network Namespace、另一端连入网桥或路由、调用 IPAM 插件分配 IP）。
   * `DEL`：当 Pod 销毁时，清理网卡与释放 IP。
   * `CHECK`：检查容器网络状态是否符合预期。
   * `VERSION`：查询插件支持的 CNI 规范版本。

### 3. 常见 CNI 实现
* **Flannel**：简单易用，常用于入门或中小规模集群，默认使用 VXLAN Overlay 模式。
* **Calico**：生产环境主力之一，支持 BGP 路由、IPIP/VXLAN 以及强大的 `NetworkPolicy` 网络策略控制。
* **Cilium**：基于 **eBPF** 技术的新一代网络方案，绕过传统 `iptables` 瓶颈，在高性能转发、服务网格和可观测性上表现突出。

---

## 四、CSI：容器存储接口

### 1. 为什么需要 CSI？
早期的 Kubernetes 将云厂商的存储驱动（如 AWS EBS、GCE PD、Ceph 等）直接编译在 K8s 的核心代码库中（即 **In-tree** 模式）。这带来了两个严重问题：
* **发布周期绑定**：存储厂商修复一个 Bug 或支持一个新特性，必须等待 Kubernetes 发布新版本。
* **安全与稳定性风险**：第三方存储驱动的代码缺陷可能直接导致核心组件（如 `kube-controller-manager` 或 `kubelet`）崩溃。

为了彻底实现存储插件的 **Out-of-tree（核心库外独立演化）**，Kubernetes 联合 Mesos、Cloud Foundry 等社区共同推出了 **CSI** 规范。

### 2. 核心原理与架构拆解
CSI 同样基于 **gRPC** over Unix Domain Socket，规范定义了三个核心服务：`Identity`（插件身份与能力探测）、`Controller`（集群级控制面）和 `Node`（节点级数据面）。

在 Kubernetes 中部署一个 CSI 驱动，通常采用 **“厂商业务容器 + 官方通用 Sidecar 容器”** 的组合模式：

1. **Controller 组件（通常以 Deployment 部署）**：
   * 负责不依赖于特定节点的集群级存储操作。
   * 常见官方 Sidecar：`external-provisioner`（监听 PVC 创建存储卷）、`external-attacher`（监听 `VolumeAttachment` 将磁盘挂载到目标节点）、`external-resizer`（扩容）、`external-snapshotter`（快照）。
   * 对应 CSI 接口：`CreateVolume` / `DeleteVolume`、`ControllerPublishVolume`（Attach）/ `ControllerUnpublishVolume`（Detach）。
2. **Node 组件（以 DaemonSet 部署在每个节点上）**：
   * 负责节点本地的存储格式化与挂载操作。
   * 常见官方 Sidecar：`node-driver-registrar`（通过 `/var/lib/kubelet/plugins_registry/` 向 `kubelet` 注册该节点上的 CSI 插件）。
   * 对应 CSI 接口：
     * `NodeStageVolume`：对刚 Attach 到节点的块设备进行格式化，并挂载到节点上的一个全局临时目录。
     * `NodePublishVolume`：通过 Bind Mount 将全局目录挂载到特定 Pod 的容器目录中，使容器可见。
     * （卸载时则逆向执行 `NodeUnpublishVolume` 和 `NodeUnstageVolume`）。

### 3. 常见 CSI 实现
* 云厂商驱动：AWS EBS CSI Driver、阿里云 Disk/NAS CSI 等。
* 开源分布式存储：Ceph-CSI（常配合 Rook 使用）、Longhorn、OpenEBS、NFS CSI Driver 等。

---

## 五、横向对比：一张表看懂 CRI、CNI、CSI

| 对比维度 | CRI (容器运行时接口) | CNI (容器网络接口) | CSI (容器存储接口) |
| :--- | :--- | :--- | :--- |
| **管理资源** | 计算（Pod 沙箱、容器、镜像） | 网络（IP 分配、虚拟网卡、路由） | 存储（存储卷创建、挂载、快照、扩容） |
| **通信机制** | **gRPC** (Unix Domain Socket) | **可执行二进制文件** + JSON (stdin/stdout) + 环境变量 | **gRPC** (Unix Domain Socket) |
| **主要调用方** | `kubelet` | 容器运行时（如 `containerd`） | Controller 侧由 Sidecar 调用；Node 侧由 `kubelet` 调用 |
| **标准归属** | Kubernetes 原生定义 | CNCF 通用网络规范 | 跨编排器通用存储规范（K8s 主导演化） |
| **部署形态** | 宿主机守护进程（systemd 管理） | 节点上的二进制文件 + 配置文件（通常由 DaemonSet 分发） | K8s 内的 Deployment (Controller) + DaemonSet (Node) |
| **典型实现** | containerd, CRI-O | Calico, Cilium, Flannel | Ceph-CSI, AWS EBS CSI, NFS CSI |

---

## 六、实战串联：创建一个 Pod 时，它们如何协作？

假设我们提交了一个带有 PVC（持久化存储声明）的 Pod YAML，整个节点侧与存储侧的协作流程如下：

1. **存储卷准备（CSI Controller）**：
   * `external-provisioner` 发现新的 PVC，调用 CSI Controller 的 `CreateVolume` 在后端存储创建一个新卷，并生成对应的 PV 完成绑定。
   * `kube-scheduler` 将 Pod 调度到目标节点 `Node A`。
   * `external-attacher` 监听到调度结果，调用 CSI Controller 的 `ControllerPublishVolume`，将存储卷挂载（Attach）到 `Node A` 宿主机上。
2. **本地挂载准备（CSI Node）**：
   * `Node A` 上的 `kubelet` 监听到 Pod 调度过来，开始处理卷挂载。
   * `kubelet` 通过 Unix Socket 调用 CSI Node 插件的 `NodeStageVolume`（格式化并挂载到节点全局目录）和 `NodePublishVolume`（Bind Mount 到 Pod 专属目录）。
3. **创建沙箱与打通网络（CRI + CNI）**：
   * `kubelet` 通过 CRI 调用 `containerd` 的 `RunPodSandbox`，创建一个 `pause` 容器以初始化 Pod 的 Network Namespace。
   * `containerd` 随即读取 `/etc/cni/net.d/` 配置，调用 `/opt/cni/bin/` 下的 CNI 插件（执行 `ADD` 命令），为 `pause` 容器配置虚拟网卡、分配 Pod IP 并打通路由。
4. **拉取镜像并启动业务容器（CRI）**：
   * `kubelet` 通过 CRI 的 `ImageService` 检查并拉取业务镜像（`PullImage`）。
   * `kubelet` 通过 CRI 的 `RuntimeService` 调用 `CreateContainer` 与 `StartContainer`，加入 `pause` 容器的网络命名空间，并将第 2 步准备好的存储目录挂载进业务容器。

至此，一个拥有独立网络 IP 和持久化存储的 Pod 就正式运行起来了。

---

## 结语

CRI、CNI、CSI 的设计体现了软件工程中经典的**“依赖倒置”与“面向接口编程”**原则：

* Kubernetes 只定义标准边界，不干涉底层实现细节；
* 容器运行时、网络与存储厂商只需专注于实现标准接口，就能无缝接入庞大的云原生生态。

理解这三者的边界与协作流程，不仅是深入掌握 Kubernetes 底层原理的必经之路，在日常排查诸如 *“Pod 卡在 ContainerCreating”*（通常涉及 CNI 分配 IP 失败或 CSI 挂载卷超时）等生产故障时，也能让你快速精准地定位问题所在。


## 铭谢
**Gemini生成，eryoung2审核。**
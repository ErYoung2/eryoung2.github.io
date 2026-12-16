---
categories: 云原生
cnblogs_id: '23785322'
date: 2026-11-26 03:20:15
tags: k8s
title: K8S Service的四种暴露方式
---

## Service的概念与作用
Service是K8S当中的一种资源，是将一组提供相同功能的 Pod 抽象为统一网络入口的资源对象，用于解决 Pod IP 动态变化、服务发现与流量负载均衡问题的组件。其核心作用有：
1. 屏蔽Pod变化：Pod 重建或扩缩容时 IP 会改变，Service 提供稳定的虚拟 IP（ClusterIP）和域名访问入口。
2. 负载均衡：将发往 Service 的流量分发到匹配标签选择器（selector）且处于就绪状态的后端 Pod。
3. 服务发现：支持通过环境变量（{SVCNAME}_SERVICE_HOST / {SVCNAME}_SERVICE_PORT）和集群 DNS（如 CoreDNS）进行解析。

## 常见的暴露方式
#### ClusterIP
Service默认的暴露方式，分配集群内部虚拟IP，仅限集群内访问。若 spec.clusterIP: None，则为无头服务（Headless Service），DNS 直接返回后端 Pod IP 列表。


#### NodePort
在 ClusterIP 基础上，在每个节点上开放静态端口（默认 30000-32767），通过 <节点IP>:<NodePort> 从集群外部访问。


#### LoadBalancer
在 NodePort 基础上，向云厂商申请外部负载均衡器（比如AWS ALB/NLB），分配外部 IP 或域名暴露服务。


#### ExternalName
通过 DNS CNAME 记录将 Service 映射到外部域名，不使用选择算符和后端端点。



## 关键字段与机制
#### 端口映射
port 为 Service 暴露端口，targetPort 为后端 Pod 容器监听端口，nodePort 为节点映射端口。


#### EndpointSlices
记录 Service 对应的后端网络端点，替代已弃用的 Endpoints API，支持双栈和更细粒度的流量路由。


#### 流量控制
可通过 externalTrafficPolicy、internalTrafficPolicy、sessionAffinity（客户端 IP 会话亲和性）和 trafficDistribution 控制路由行为。

    
## 典型的Service yaml文件
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  type: ClusterIP
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```
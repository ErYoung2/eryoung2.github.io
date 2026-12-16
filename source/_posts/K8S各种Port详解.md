---
categories: 云原生
cnblogs_id: '23820172'
date: 2026-11-29 23:36:57
tags: k8s
title: K8S各种Port详解
---

## 各种Port
在K8S中，Service这个API负责转发流量，鉴于K8S各种资源（Container、Pod、Service）的结构特点，以及路由转发的情况，我们对其进行讲解。

1. NodePort（对集群外的资源暴露）：这个是Service对外暴露服务的一种方式，在每个节点上开放静态端口（默认 30000-32767），通过 <节点IP>:<NodePort> 从集群外部访问。


2. Port（对集群内的资源暴露）：这个是Service对内部暴露的端口，是K8S集群内部服务之间进行访问的端口。


3. targetPort（Pod上的端口）：从Port和nodePort进来的流量，会被导入到Pod端的targetPort端口。


4. containerPort（Container内部的端口）：targetPort映射到containerPort上，实现Container资源的最后真实访问。

## YAML举例
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-web
  template:
    metadata:
      labels:
        app: demo-web
    spec:
      containers:
        - name: web-container
          image: nginx:1.27-alpine
          ports:
            # 1. containerPort：容器内部进程实际监听的端口（提示/文档与端口映射参考）
            - name: http
              containerPort: 80
              protocol: TCP
---
apiVersion: v1
kind: Service
metadata:
  name: demo-web-svc
  namespace: default
spec:
  # 必须为 NodePort（或 LoadBalancer，底层也会分配 NodePort）才能指定 nodePort 字段
  type: NodePort
  selector:
    app: demo-web
  ports:
    # 2. port：Service 自身对外暴露的虚拟端口（集群内其他 Pod/Service 访问此 Service 时使用的端口）
    - port: 8080
      # 3. targetPort：流量进入 Service 后，转发到后端 Pod 的目标端口（通常对应 containerPort，也可写端口名称）
      targetPort: 80
      # 4. nodePort：集群中每个 Node 宿主机上监听的端口（默认范围为 30000-32767，不填则由 K8s 自动分配）
      nodePort: 30080
      protocol: TCP
```

外部流量的走法为：外部 -> nodePort(30080) --> targetPort(80) --> containerPort(80)


内部流量的走法为：内部 -> port(8080) --> targetPort(80) --> containerPort(80)

    

## 鸣谢
[Service的四种暴露方式](https://eryoung2.github.io/2026/11/26/K8S-Service%E7%9A%84%E5%9B%9B%E7%A7%8D%E6%9A%B4%E9%9C%B2%E6%96%B9%E5%BC%8F/)
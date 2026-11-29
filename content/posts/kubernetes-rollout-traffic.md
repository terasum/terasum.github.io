{
  "title": "Kubernetes 滚动更新时，新 Pod 何时开始接收流量",
  "date": "2023-10-14",
  "url": "/posts/kubernetes-rollout-traffic/",
  "description": "旧版本的接口返回 A，新版返回 B。发布期间你每秒访问一次 Service，Deployment 已经显示新 Pod 为 Running，连续十次响应却全是 A。后来第一次出现 B，Deployment 的 Available 数字仍没动。要解释这一分钟，得找四个不同的时刻：开始监听、就绪、进入端点列表，以及真正收到请求。",
  "categories": [
    "云原生"
  ],
  "tags": [
    "Kubernetes"
  ],
  "cover": "banners/kubernetes-rollout-traffic.webp"
}

旧版本的接口返回 A，新版返回 B。发布期间你每秒访问一次 Service，Deployment 已经显示新 Pod 为 Running，连续十次响应却全是 A。后来第一次出现 B，Deployment 的 Available 数字仍没动。要解释这一分钟，得找四个不同的时刻：开始监听、就绪、进入端点列表，以及真正收到请求。

## 端口打开时，能回答哪种问题

假设 B 先打开监听端口，再用十秒从本地索引装载路由表。这段时间 TCP 握手可能成功，真正的查询却答不全。用 TCP 探针检查端口，平台只能知道连接能建立。若打算让 Service 等到索引就绪，readinessProbe 应查询一个能反映路由表是否可用的检查入口。应用知道索引何时切换完成，应由它通过这个入口报告。

探针配置也带来观察间隔。索引在启动后第十秒准备好，不表示第十秒整 Pod Ready 就一定翻转，还取决于探针周期和成功阈值。livenessProbe 用来判断是否需要重启，把一个暂时不能接流量但仍在正常预热的进程反复杀掉，有可能让它永远预热不完。若启动确实很慢，可以单独设计 startupProbe，再把日常就绪和存活判断放回各自的位置。

![新版本收到第一个请求之前。观察到 B 响应，时间可能更晚。](/diagrams/kubernetes-rollout-traffic.svg)

## Ready 之后还有一段路

对按标签选择 Pod 的普通 Service，EndpointSlice 控制器观察 Pod 状态，把它的地址和 ready 条件发布到 EndpointSlice。读 `kubectl get endpointslice -l kubernetes.io/service-name=服务名 -o yaml`，用 targetRef 和地址找到 B。再看对应节点上的转发规则何时更新。控制器和转发组件各自观察 API 变化，中间不会在同一瞬间完成。这里假设没有开启 publishNotReadyAddresses，也没有客户端绕过 Service 直连 Pod。

即便转发面已经把 B 列为可选后端，下一秒访问也可能命中 A。一个保持 HTTP 长连接的客户端还可能沿用先前连到 A 的连接，整个连接生命周期都不重新选后端。做对照时可以持续记录响应版本、连接是否复用以及请求时间，再用一组新建连接的请求作比较。“第一次看到 B”证明流量已经到过 B，却不能拿它当作整个集群刚刚完成切流的精确时间。

## 为什么 B 已经服务，Available 还没增加

给 Deployment 配置 minReadySeconds，例如 20 秒。这个字段要求新副本持续就绪一段时间，Deployment 才把它算作 available。在普通 Service 的选端点过程中，并没有“再等 Deployment 那 20 秒”这一项。B 很可能刚就绪就开始接一小部分流量，而发布控制器仍在观察它能不能稳定工作。此时看见 B 响应与 Available 尚未增加，两项读数可以同时为真。

若担心旧副本退出时丢掉在途请求，同样要看连接本身。旧端点停止承接新连接和进程把已接下的请求处理完，也是两个时刻。给应用留出优雅关闭时间，能让已有连接得到有序处理。判断这次发布是否顺利，我会保留每个新 Pod 的就绪变化、对应端点变化与响应中的版本号。它们各自回答一个可以查证的问题，单看 Running 只能说明进程已经走过了其中一段。

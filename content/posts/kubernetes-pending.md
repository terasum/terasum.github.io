{
  "title": "从调度器的决策看 Kubernetes Pod 为何一直处于 Pending",
  "date": "2023-08-26",
  "url": "/posts/kubernetes-pending/",
  "description": "两台节点的 CPU 利用率都不到一半，新 Pod 却一直 Pending。监控看着还有一大截空闲，调度事件偏偏写着 Insufficient cpu。先不要急着加节点，打开这个 Pod 的 YAML 看一眼 spec.nodeName。这个字段有没有值，会把排查引向两条相差很远的路。",
  "categories": [
    "云原生"
  ],
  "tags": [
    "Kubernetes"
  ],
  "cover": "banners/kubernetes-pending.webp"
}

两台节点的 CPU 利用率都不到一半，新 Pod 却一直 Pending。监控看着还有一大截空闲，调度事件偏偏写着 Insufficient cpu。先不要急着加节点，打开这个 Pod 的 YAML 看一眼 spec.nodeName。这个字段有没有值，会把排查引向两条相差很远的路。

## 已经选好机器了吗

Pending 是 Pod 的一个阶段。即使调度成功、已经绑定到一台机器，只要容器环境尚未准备好，它仍可能停在这个阶段。例如镜像拉取失败，屏幕上一边显示 Pod 还没跑起来，一边已经可以找到 kubelet 发出的拉取事件。继续翻调度器日志解决不了镜像凭据问题。

节点名为空时，看 PodScheduled 条件、reason 和最近的 FailedScheduling 事件。若该 Pod 使用自定义 schedulerName，也要确认相应调度器在运行。事件会折叠重复记录，还会过期。排查一个反复被 Deployment 替换的 Pod，先记下 UID 和创建时间，避免把上一个同名工作负载的警告贴到新对象上。

## 空闲的 CPU 为何放不下 Pod

假设事件中涉及两台候选节点。扣除已有 Pod 的 CPU requests 后，A 剩 500m，B 剩 800m；新 Pod 只有一个容器，声明 1000m。m 表示千分之一核，1000m 就是一核。调度器按每个节点的 allocatable 和已承诺的请求做判断。A、B 合起来剩 1300m，可一个 Pod 要放在一台节点上，两个余额不能拼到一起。

![一份 1000m 的请求能放在哪台机器。B 通过 CPU 条件，仍要检查其他约束。](/diagrams/kubernetes-pending.svg)

这一刻节点实际只用了多少 CPU，是另一张表。以请求做资源匹配，允许一个流量暂时很低的服务保留它事先申请的份额。核对时用 `kubectl describe node` 查分配情况，再回到最终保存的 Pod 规格。准入阶段可能补了默认 requests，看到工作负载模板里没写，不代表调度器收到的对象也没写。多容器时还要按各容器及初始化容器的资源规则计算，并计入适用的 Pod overhead。

把这个例子的请求降到 600m，B 现在通过 CPU 过滤。若它有 Pod 无法容忍的 NoSchedule 污点，或者 Pod 的 required 节点亲和性要求 A 才具备的标签，B 仍然不合格。容忍污点只是允许调度到那里，不会替它创造 CPU。事件里“资源不足”和“亲和性不匹配”可能分别来自不同节点；把节点和失败理由逐一对应，比简单相加提示中的数量可靠。

## 调小 requests 之前先看业务要什么

用 600m 做对照适合定位过滤条件，却不能据此认定线上配置应该改小。若业务高峰确实需要一核，低报请求会让更多 Pod 挤进同一节点，调度虽然成功，延迟问题会在高峰时还回来。此时更实际的做法可能是给符合标签和容量约束的节点组加机器，或者调整已经过时的放置要求。

回到屏幕：nodeName 空、事件指向资源过滤，先按单节点算；nodeName 已有、事件指向镜像拉取，就到那台机器的 kubelet 和镜像仓库找。只有先回答“这份工作交到谁手里了”，CPU 图上那片空白才有诊断意义。

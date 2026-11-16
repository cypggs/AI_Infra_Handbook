# AI Infra Handbook

面向 AI Infrastructure 工程师的开源中文知识库。

> 目标：打造中文最完整、最系统、最工程化的 AI Infrastructure 学习体系。

[![Deploy](https://img.shields.io/badge/Deploy-Vercel-black?logo=vercel)](https://ai-infra.cypggs.com)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

## 在线阅读

**[https://ai-infra.cypggs.com](https://ai-infra.cypggs.com)**

## 项目定位

这不是博客，不是文章合集，不是官方文档翻译，也不是 AI 总结。

这是一本长期维护的**工程 Handbook**，帮助一名有 Kubernetes / Linux 基础的工程师成长为能够设计和构建 AI 基础设施的平台工程师。

## 目标读者

- AI Infra Engineer
- AI Platform Engineer
- LLMOps Engineer
- AI SRE
- Platform Engineer
- Staff Engineer
- 架构师

## 内容标准

每个主题都按照统一结构执行：

```
Research → Understand → Architecture → Source Code → Engineering Practice
    → Production Experience → Best Practice → Interview → Documentation
```

每个主题包含 11 个章节：

1. 背景
2. 核心思想
3. 架构设计
4. Runtime 工作流程
5. 核心模块
6. 源码分析
7. 工程实践（Mini Demo）
8. 企业生产实践
9. 最佳实践
10. 面试题
11. 延伸阅读

## 目录结构

```
docs/
├── 01-foundation/      # Linux、网络、存储、GPU/CUDA、分布式系统、大模型从 0 到 1
├── 02-cloud-native/    # Docker、Kubernetes、容器运行时、Helm、Operator、CNI/CSI、AI 集群网络
├── 03-ai-platform/     # Kubeflow、KServe、Ray、MLflow、Airflow、特征平台
├── 04-llmops/          # vLLM、SGLang、TensorRT-LLM、Triton、LLM Gateway、RL Post-Training、AI 编译器、KV Cache、多模态推理、量化
├── 05-agent/           # Agent Runtime、Memory、Multi-Agent、Reflection、MCP、Planning、Tool Use、Agent OS、Personal AI Agent
├── 06-rag/             # Embedding、Retriever、Hybrid Search、GraphRAG、向量数据库
├── 07-ai-sre/          # OpenTelemetry、Observability、AIOps、SLO
├── 08-security/        # IAM、Secrets、Zero Trust、合规
├── 09-case-study/      # OpenAI、Anthropic、Meta、Google、DeepSeek、xAI、Perplexity、Cursor 案例研究
└── 10-roadmap/         # 学习路线、面试指南、术语表
```

## 本地开发

```bash
pnpm install
pnpm docs:dev
```

构建：

```bash
pnpm docs:build
```

预览构建产物：

```bash
pnpm docs:preview
```

## 已上线主题

- [大模型从 0 到 1：训练与推理全链路之旅](docs/01-foundation/llm-from-zero/) — 用通俗易懂的方式走完数据 → Tokenizer → Transformer → 预训练 → 后训练 → 推理服务 → 优化加速的完整旅程，穿插真实模型案例（Llama 4 / DeepSeek-V3/R1 / Kimi K2 / Qwen3 / Claude 4）与 2025-2026 前沿动态（内容更新至 2026-07-04）
- [GPU 架构与 CUDA 基础](docs/01-foundation/gpu-cuda/) — 覆盖 GPU 设计哲学、SIMT/Warp/SM、CUDA 编程模型、内存层次与合并访问、NVIDIA 架构演进（Fermi→Blackwell）、Tensor Core/NVLink/HBM、cuBLAS/NCCL/DCGM 软件栈、PyTorch CUDA 调用栈、Nsight 性能分析、生产 GPU 选型与故障排查，含 CPU 可运行 Mini Demo（模拟 warp 调度、coalescing、bank conflict、tiling、occupancy，11 测试）（内容更新至 2026-10-17）
- [Linux 系统与性能调优](docs/01-foundation/linux-systems/) — 覆盖 Linux 内核与用户空间、系统调用、进程/线程/协程、CFS 调度器、nice/RT/CPU 亲和性、虚拟内存/页表/TLB/HugePages/NUMA/swap/page cache、VFS/ext4/xfs/块层/I/O 调度器、网络协议栈/NAPI/RPS/RFS/XDP/RDMA、cgroup v2/namespace/systemd、性能分析工具链（top/vmstat/iostat/mpstat/perf/bpftrace），含 CPU 可运行 Mini Demo（CFS vruntime、LRU page cache、OOM score、noop/deadline/cfq I/O 调度、cgroup CPU/memory 限制，11 测试）（内容更新至 2026-10-17）
- [计算机网络](docs/01-foundation/computer-networks/) — 覆盖 OSI/TCP-IP 分层、分组交换、可靠传输、AIMD/CUBIC 拥塞控制、数据中心 Spine-Leaf/Clos/fat-tree/3D-torus、InfiniBand/RoCEv2/RDMA/RNIC、Kubernetes CNI（bridge/Calico/Cilium/Multus）、kube-proxy（iptables/ipvs/eBPF）、CoreDNS、Service/Ingress/Gateway API、service mesh、L4/L7 负载均衡、DNS/NAT/ARP/VXLAN、网络可观测（ping/traceroute/tcpdump/ss/iperf/nccl-tests/perftest/bcc），含 CPU 可运行 Mini Demo（LPM 路由、滑动窗口、CUBIC-like 拥塞控制、ring/tree all-reduce、DNS TTL + L4 LB，14 测试）（内容更新至 2026-10-17）
- [存储系统](docs/01-foundation/storage-systems/) — 覆盖块/文件/对象三种存储语义与 API、一致性模型、RAID、复制与纠删码、CAP、DAS/NAS/SAN/对象存储/并行文件系统/Lustre/GPFS/WEKA、云端存储服务、Kubernetes PV/PVC/StorageClass/CSI、本地 NVMe checkpoint、异步/增量 checkpoint、对象存储成本治理、缓存与分层（Alluxio/JuiceFS）、PyTorch Distributed Checkpoint 源码、AI 模型服务权重加载，含 CPU 可运行 Mini Demo（块分配、inode 文件系统、对象存储版本/multipart/最终一致性、三副本/XOR 纠删码、热/暖分层缓存、AI checkpoint 保存/加载，12 测试）（内容更新至 2026-07-27）
- [分布式系统基础](docs/01-foundation/distributed-systems/) — 覆盖故障模型、CAP/PACELC、一致性谱系、复制/分区/quorum、共识（Raft/Paxos）、分布式事务/锁/幂等、逻辑时钟/向量时钟，配合 CPU 可运行 Mini Demo（内容更新至 2026-07-04）
- [Kubernetes 详解](docs/02-cloud-native/kubernetes/) — 覆盖声明式 API、控制循环、调度框架 12 扩展点、CRI/CNI/CSI、Device Plugin + GPU 调度（MIG/MPS/拓扑感知）、Gang 调度（Volcano/scheduler-plugins/v1.36 原生 PodGroup）、Deployment 滚动升级、源码分析、Mini Demo（调度框架 + GPU + 滚动 + Gang，56 测试）、生产实践、最佳实践与面试题（内容更新至 2026-10-17）
- [容器运行时详解](docs/02-cloud-native/container-runtime/) — 覆盖 K8s 之下的执行层：从 chroot/LXC/Docker 演进到 OCI 标准化、namespace/cgroup/overlayfs 三件套、Docker→containerd→runc 分层架构、containerd-shim、CRI 与 dockershim 移除、OCI runtime/image spec、源码分析（runc/libcontainer + containerd）、镜像分层与内容寻址、镜像优化（多阶段/distroless/zstd）、镜像供应链安全（cosign 签名/SBOM/trivy/SLSA）、运行时安全（seccomp/capabilities/rootless）、沙箱运行时（gVisor/Kata）、多架构 buildx、惰性拉取（stargz/nydus）、Mini Demo（镜像分层 + overlayfs COW + namespace 隔离 + cgroup throttle/OOM + OCI create/start + 多架构 manifest，40 测试）、生产实践、最佳实践与面试题（内容更新至 2026-10-17）
- [Helm 详解](docs/02-cloud-native/helm/) — 覆盖 K8s 包管理器：裸 YAML 四宗罪、Chart/values/template/Release 四要素、version/appVersion/apiVersion 辨析、Go template + Sprig、values 深合并与分层覆盖、Tiller 移除与客户端渲染、Release Secret 存储、Hook/test/post-renderer、OCI 仓库与 cosign 签名、三方合并 Patch（升级保留人工改动的核心机制）、helm/helm 源码三条主线、GitOps（Argo CD/Flux）部署、External Secrets、AI 推理/Ray/多租户 GPU 配额落地案例、Mini Demo（模板渲染 + Release 生命周期 + 三方合并端到端，55 测试）、生产实践、最佳实践与面试题（内容更新至 2026-10-17）
- [Operator 模式详解](docs/02-cloud-native/operator/) — 覆盖把领域运维知识编码成控制循环：CoreOS 2016 定义、CRD/Controller/Reconcile 四铁律（level-triggered/幂等/不阻塞/乐观）、controller-runtime 全景（Manager/Cache/Client/Workqueue/Leader Election）、finalizer/owner reference/级联 GC/status 子资源/webhook、generation 与 observedGeneration、controller-runtime 源码主干调用链、KubeRay/Training Operator/GPU Operator 三大 AI Operator 对照、Helm+Operator+GitOps 组合、多租户与金丝雀、Mini Demo（纯 Python 从零实现 apiserver/informer/workqueue/reconciler，37 测试，精确复现 reconcile 收敛时间线）、生产实践、最佳实践与面试题（内容更新至 2026-10-17）
- [CNI / CSI 深度详解](docs/02-cloud-native/cni-csi/) — 覆盖 Kubernetes 把网络与存储外包给插件的两根柱子：CNI 接口与插件链（bridge/host-local/IPAM/Flannel/Calico/Cilium/Multus/SR-IOV）、CSI Identity/Controller/Node 三面 gRPC、external-provisioner/attacher/resizer/snapshotter 侧车、NetworkPolicy 数据面（iptables/nftables/eBPF）、VolumeAttachment 一致性、RWO/ROX/RWX、controller/node expand、snapshot/restore、生产排障与 AI 场景选型、Mini Demo（纯 Python 从零实现 CNI/CSI/kubelet，46 测试，精确复现 Pod 网络 + 存储生命周期）、生产实践、最佳实践与面试题（内容更新至 2026-10-17）
- [GPU 在 Kubernetes 上的调度详解](docs/02-cloud-native/gpu-scheduling/) — 覆盖 NVIDIA Device Plugin gRPC 协议（registration、ListAndWatch、Allocate、PreStartContainer、health check）、GPU Operator 组件与生命周期、`nvidia.com/gpu` 资源模型、MIG/MPS/time-slicing/vGPU 共享、拓扑感知调度（NUMA/PCIe/NVSwitch）、Gang/队列/公平调度（Volcano/scheduler-plugins/Kueue/v1.36 PodGroup）、多租户配额/优先级/抢占、生产排障与可观测、源码分析（k8s-device-plugin/GPU Operator/scheduler-plugins/Volcano/Kueue）、纯 Python 可运行 Mini Demo（44 测试，复现 Device Plugin → kubelet → scheduler → Gang → 拓扑 → 共享全链路）、面试题与最佳实践（内容更新至 2026-10-17）
- [vLLM 详解](docs/04-llmops/vllm/) — 覆盖 V1 引擎、PagedAttention、Continuous Batching、源码、Mini Demo、生产实践与面试题；2026-11 增量刷新：锚定 v0.32.0（2026-10-18，v0.33 RC 中），MRV1 退场口径修正（v0.32 起 ROCm 默认 MRV2 并移除模型特定 MRV1 例外），新增 v0.32 三线亮点（低精度 KV cache 全代际覆盖、`/v1/systemone` 结构化决策、多 API server 负载均衡）（内容更新至 2026-11-17）
- [SGLang 详解](docs/04-llmops/sglang/) — 覆盖 LLM Program、RadixAttention、Structured Generation、源码、Mini Demo（8 测试）、生产实践与面试题；2026-10 二轮校对：v0.5.21（2026-10-02）锚定，Kimi K3 day-0（v0.5.17，2.8T LatentMoE/1M 上下文）、DSpark 投机解码（383.7 tok/s @ B300）、SWA 分叉点缓存数据归属修正（60.8% 命中率与 1.07s TTFT 归 v0.5.20 非 v0.5.19）、Rust 前端演进线、Decisions/Score API、两个真实 breaking change；2026-11 增量刷新：锚定 v0.5.23（2026-11-02），新增低延迟模式（megakernel/monokernel，GB300 decode +44%）、DeepSeek-V4.1 GB300 prefill +1.5x / H200 每 GPU +2.3x、v0.5.22/23 day-0 模型线（内容更新至 2026-11-17）
- [TensorRT-LLM 详解](docs/04-llmops/tensorrt-llm/) — 覆盖 NVIDIA 编译型推理引擎、Builder/Engine/Runtime/Executor、In-flight Batching、Plugin、量化、源码、Mini Demo、生产实践与面试题；2026-11 增量刷新：1.3 未转正式版，主线进入 1.4 RC（最新 1.4.0rc3，2026-11-06），稳定版仍为 1.2（内容更新至 2026-11-17）
- [Triton Inference Server 详解](docs/04-llmops/triton/) — 覆盖多框架推理服务、Model Repository、Backend 抽象、Dynamic/Sequence/Ensemble 调度、BLS、源码、Mini Demo、生产实践与面试题；2026-11 增量刷新：锚定 26.10 / 2.74.0（2026-11-02），vLLM backend 支持 vLLM ≥ 0.30、请求取消检查前移、迁移 cuda-dl-base 基础镜像（内容更新至 2026-11-17）
- [AI 编译器与 Kernel 生成详解](docs/04-llmops/ai-compiler/) — 覆盖从 torch.compile/Inductor 到 Triton 语言编译器、NVIDIA cuTile/CUTLASS、TileLang、Mirage megakernel 的算子编译与 GPU Kernel 生成层：图捕获、算子融合、tiling/scheduling、auto-tuning、MLIR dialect、生态对比、纯 Python Mini Demo（计算图 IR + 融合 pass + autotuner + tile 模拟器，45 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [LLM Gateway 详解](docs/04-llmops/llm-gateway/) — 覆盖访问控制与抽象层、Provider 抽象、统一 OpenAI-compatible API、路由、负载均衡、限流、重试降级、认证、请求/响应转换、成本追踪、可观测、源码、Mini Demo、生产实践与面试题（内容更新至 2026-10-17）
- [RL Post-Training 基础设施详解](docs/04-llmops/rl-post-training/) — 覆盖 o1/R1 后 RL 成为大模型训练主战场：RLHF/RLVR 区别、PPO/GRPO/DPO 算法工程化、可验证奖励 vs Reward Model、Rollout/Train 分离四种拓扑（Co-located/Disaggregated/Hybrid/微服务化全异步）、权重同步（NCCL/量化 delta_sharded/MXFP4/无损 ~100x 压缩）、三重陈旧性控制（版本打标+深度上界+TIS）、Agentic RL 沙箱平台化（DSec 38 万并发/AgentENV <50ms fork）、veRL v0.9.1/OpenRLHF 0.10.x/AReaL 2.0/slime v0.4.x 源码分析、Kimi K3（2.8T LatentMoE/多教师 OPD）/字节 CUDA-Agent 生产实践、纯 Python Mini Demo（GRPO + 权重版本同步 + 半异步陈旧样本治理，34 测试）、最佳实践与面试题（内容更新至 2026-10-17）
- [Ray 详解](docs/03-ai-platform/ray/) — 覆盖 Ray Core tasks/actors/objects、所有权模型、spillback 调度、Plasma 对象存储、引用计数、lineage 重建、Ray Serve/Train/Data/Tune/RLlib/KubeRay、源码与生态分析、Mini Demo（ownership + hybrid 调度 + object store spilling + lineage 重建 + autoscaler，25 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [KServe 详解](docs/03-ai-platform/kserve/) — 覆盖 Kubernetes 模型服务平台：InferenceService / Predictor / Transformer / Explainer / ServingRuntime / ClusterServingRuntime / InferenceGraph、Serverless（Knative）与 RawDeployment、V1/V2/OpenAI-compatible 协议、runtime 自动匹配与模板化、控制面 controller/webhook/ingress/autoscaler 源码链路、Mini Demo（纯 Python 模拟 runtime 选择 / reconcile 渲染 / 网关 canary / HPA 扩缩，20 测试）、生产实践、最佳实践与面试题（内容更新至 2026-10-17）
- [Kubeflow 详解](docs/03-ai-platform/kubeflow/) — 覆盖 Kubernetes 上的 ML 平台：Notebook / Pipelines / Katib / Training Operator / KServe / Central Dashboard / Profiles，KFP v2 DSL → Compiler → IR YAML → Run 链路、Katib Experiment/Trial/Suggestion、Training Operator TFJob/PyTorchJob/MPIJob、多租户与 Istio 认证、源码与调用链、Mini Demo（纯 Python 模拟 Profile → Notebook → Pipeline → Katib → PyTorchJob/TrainJob → KServe，9 测试）、生产实践、最佳实践与面试题；2026-10 二轮刷新：**CNCF 正式毕业（2026-08-17 宣布，260M+ 下载/33k+ star）**、26.03.1 稳定基线（K8s 1.36 CI、Dashboard v2 必迁）、Trainer v2.3（OptimizationJob + 运行时快照 + 两段式升级硬约束）、SDK 0.5（百万下载）、KServe 0.19–0.21、KFP 2.17（原生 MLflow 集成 KEP）（内容更新至 2026-10-17）
- [MLflow 详解](docs/03-ai-platform/mlflow/) — 覆盖开源 ML 生命周期平台：Tracking（Experiment/Run/params/metrics/artifacts/tags）、Projects、Models（MLmodel / flavors / signature / input_example / pyfunc）、Model Registry（Registered Model / Version / Stage / Alias / Tag）、Tracking Server + Backend Store + Artifact Store 架构、REST API 与 Fluent/MlflowClient 调用链、源码分析、Mini Demo（SQLite backend + 本地 artifact 的 sklearn 训练 → log → 注册 → alias → 加载预测）、生产实践、最佳实践与面试题；2026-10 核验刷新：3.9→3.17 版本线逐条对齐官方 release notes（3.11.1 Gateway 预算按时间窗口、3.13 RBAC/Trace Archival/Helm、3.14 agent setup、3.15 MCP Registry、3.16 Span Links、3.17 细粒度权限/daily rollups），修正 Trace 归档 YAML 为官方真实 schema，Databricks 侧 Unity Catalog 默认 registry（Workspace Registry 标记 legacy）（内容更新至 2026-10-17）
- [KubeRay 详解](docs/03-ai-platform/kuberay/) — 覆盖 Ray 官方 Kubernetes Operator：RayCluster / RayJob / RayService CRD、head/worker 映射、自动扩缩容（Autoscaler sidecar / v2 / idleTimeout / upscalingMode）、GCS Fault Tolerance、声明式升级（NewCluster / Incremental Upgrade）、controller-runtime 架构与三大 Reconciler 调用链、Batch Scheduler 集成（Volcano/YuniKorn/scheduler-plugins）、GPU/TPU 调度、认证与 TLS、Prometheus/Grafana 监控、Mini Demo（FakeClock + FakeApiServer + Informer + WorkQueue + Reconciler 模拟集群创建/扩缩容/RayJob 生命周期）、生产实践、最佳实践与面试题（内容更新至 2026-10-17）
- [Airflow 详解](docs/03-ai-platform/airflow/) — 覆盖工作流编排平台：DAG / Operator / Task / TaskInstance / DAG Run / Executor（Sequential/Local/Celery/Kubernetes/Dask，Airflow 2.10+ 多 Executor）/ Metadata Database / Triggerer / DAG Processor / XCom / Deferrable Operator / Dataset/Asset 调度、Airflow 3 Execution API + JWT 演进、源码分析（models/jobs/executors/providers）、Mini Demo（纯 Python 模拟 DAG 解析/Scheduler/Executor/XCom/Triggerer，11 测试）、生产实践、最佳实践与面试题；2026-10 二轮刷新：3.4.0b1（2026-10-13，GA 面向 2026-11 初）增量——Task Loops（AIP-111）/Dag Importer（AIP-85）/xcom_v2 表/psycopg3 默认/batch_asset_events 行为变化，2.11.2 为 Airflow 2 最后补丁（EOL 2026-04-22，Astro 延长支持至 2027-04），托管矩阵一手锚点（Astro Runtime 3.3-9=3.3.2、MWAA 3.3.1、Composer 3 支持 3.1）（内容更新至 2026-10-17）
- [特征平台与训练数据基础设施详解](docs/03-ai-platform/feature-store/) — 覆盖特征生命周期：Michelangelo 史、训练/服务偏斜与数据泄漏、point-in-time 正确性、离线/在线双存储、Lambda vs Kappa、Feast 0.67 源码走读、Hopsworks/Tecton（Databricks 收购）/SageMaker/Vertex 路线对比、实时上下文工程、纯 Python Mini Demo（PIT join + TTL 在线存储 + PSI 偏斜检测，50 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [LLM 推理缓存与 KV Cache 管理详解](docs/04-llmops/kv-cache/) — 覆盖 KV 经济学（token 占用公式、GQA→MLA 演进）、复用/迁移/分层三大思想、分层缓存架构、PD 分离六工序、vLLM v0.32 KV connector/SGLang 0.5.23 HiCache/Mooncake 0.3.14/LMCache 0.5.7.post1/NIXL 1.5.2/Dynamo 1.6.2/3FS 生态对比、纯 Python Mini Demo（paged block 分配 + radix prefix + 三层迁移 + PD 流水线传输，62 测试）、生产实践与面试题；2026-11 增量刷新：全生态版本锚点更新至 2026-11-17（内容更新至 2026-11-17）
- [AI 集群网络详解](docs/02-cloud-native/ai-networking/) — 覆盖 scale-up（NVLink/NVSwitch/NVL72/UALink 1.0/NVLink Fusion）与 scale-out（InfiniBand/RoCE/Spectrum-X Photonics/UEC 1.1）fabric、Rail-optimized 与 Clos 拓扑、集合通信流量工程（TP/EP/PP 流量模式、incast、DCQCN/PFC）、Meta 双织物/阿里 HPN（SIGCOMM'24）/腾讯星脉/Falcon（SIGCOMM'25）量化案例、纯 Python Mini Demo（拓扑路由 BFS 与闭式互证 + 流量矩阵 + 拥塞模型 + ring/tree all-reduce α-β 模型，45 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [Agent Runtime 详解](docs/05-agent/agent-runtime/) — 覆盖 ReAct 循环、工具注册与 function calling、记忆、状态机、护栏、可观测、恢复、与 LLM Gateway 集成、源码、Mini Demo（30 测试，新增确定性 compact()）、生产实践与面试题；2026-10 刷新：Runtime 托管化浪潮（Agents API 公测 09-10/Claude Managed Agents dynamic workflows 10-09/AgentCore 配额 5 倍）、上下文压缩成内生阶段（Compaction 一等模块+PreCompact 护栏）、Agents SDK v0.19→v0.24 版本线、沙箱生态增量（E2B/Modal/Cloudflare，快照 fork 并行 subagent 标准玩法）、Grok Build leader-follower 开源（内容更新至 2026-10-17）
- [Memory 详解](docs/05-agent/memory/) — 覆盖 Agent 记忆系统、工作记忆、短期记忆、长期语义记忆、episodic 记忆、向量检索、存储后端、与 Agent Runtime 集成、源码、Mini Demo（32 测试，新增 supersede/merge 生命周期状态）、生产实践与面试题；2026-10 二轮刷新：Mem0 Dream 后台整合与 DolphinBench Pareto 实证（弱模型 26.5%→48%、强模型内置记忆 65.7% 且最便宜）、Bemula 遗忘基准（无系统通过 >1.5% 遗忘请求）、Graphiti v0.29-0.31、Letta Code v0.34.x/服务端 v0.16.8（128K 默认上下文）、FEB-30/TEM/压缩综述 2026-10 arXiv（内容更新至 2026-10-17）
- [Multi-Agent 详解](docs/05-agent/multi-agent/) — 覆盖多 Agent 协作、角色定义、消息通信、协调调度、共享黑板、团队可观测、源码、Mini Demo、生产实践与面试题（内容更新至 2026-10-17）
- [Reflection 详解](docs/05-agent/reflection/) — 覆盖 Agent 自我反思与纠错、生成—批判—评估—修订闭环、Generator/Critic/Evaluator/Revision Controller/Workspace/Observer、源码、Mini Demo、生产实践与面试题（内容更新至 2026-10-17）
- [MCP 详解](docs/05-agent/mcp/) — 覆盖 Model Context Protocol、Host/Client/Server 角色、Tools/Resources/Prompts、JSON-RPC 协议流程、Capability negotiation、Transport（stdio/SSE/HTTP）、官方 SDK 源码、Mini Demo（29 测试，覆盖协议级 -32601/-32602 与业务 isError 区分）、企业生产实践与面试题；2026-10 刷新：2026-07-28 规范仍为 latest（Python SDK v2.3.0/TS 1.32.1 版本锚点）、官方扩展清单（MCP Apps/Skills over MCP/Enterprise 授权）、ToolHive v0.54.0 开源参照、SSE 弃用窗口与 Roots/Sampling 移除时间一手纠错、MRTR inputRequests/inputResponses 机制补正、OTel _meta 传播（SEP-414）（内容更新至 2026-10-17）
- [Planning 详解](docs/05-agent/planning/) — 覆盖 Agent 规划系统、任务分解范式、计划表示（列表/DAG/树/状态图）、Plan-Execute-Observe-Replan 循环、动态重规划、与 Runtime/Memory/Reflection/Multi-Agent/MCP 集成、源码、Mini Demo、生产实践与面试题（内容更新至 2026-10-17）
- [Tool Use 详解](docs/05-agent/tool-use/) — 覆盖 Agent 工具调用、JSON Schema 工具定义、Tool Choice、并行调用、解析/校验/执行/结果格式化、OpenAI/Anthropic/Google/LangGraph/OpenAI Agents SDK/AutoGen/MCP 源码对比、Mini Demo（45 测试，新增 policy 模块：允许清单/次数预算/超时预算）、生产实践与面试题；2026-10 刷新：BFCL v4 主版本（BTL-3 88.5%）、DevDay 2026 Agents API 公测（托管 computer use/tool search/context compaction）、Gemini structured outputs 关键字扩展与 google-genai SDK 迁移、OSWorld 2.0 口径修正、Claude 5.5 家族对齐（内容更新至 2026-10-17）
- [Personal AI Agent 详解](docs/05-agent/personal-agent/) — 覆盖 2026 年爆火的个人智能体：Muse（Secure VM + Sentinel + eBPF 污染追踪）、OpenAI Dots、Grok Bot、Google Personal Intelligence、Apple Siri AI、Claude Cowork、国内豆包/夸克全景，个人数据连接器、记忆分层、主动感知循环、常驻执行、权限与隐私模型，纯 Python Mini Demo（记忆层 + 主动循环 + 连接器模拟，40 测试）（内容更新至 2026-10-17）
- [Agent OS 详解](docs/05-agent/agent-os/) — 覆盖 Agent 运行时操作系统、进程/生命周期、调度、沙箱、Workspace、Capability/权限、Registry、MCP Host 与 A2A IPC、AIOS/Agent libOS/Quine 等源码；2026-10 二轮刷新补 CLI Agent Runtime 格局（Claude Code 四层扩展面/Skills/Plugins/Hooks/Agent SDK、Codex 本地+云、Gemini CLI、Qwen Code）、Cowork 产品形态、上下文工程与 Agent 层级（orchestrator-worker、系统控制 vs Agent 控制压缩，EMNLP 2026 综述）、Letta 源码参照，Mini Demo（40 测试，新增 per-process ContextBuffer 上下文预算/压缩）、生产实践与面试题（内容更新至 2026-10-17）
- [RAG 详解](docs/06-rag/) — 覆盖检索增强生成、Chunking、Embedding、Vector Store、Dense/Sparse/Hybrid 检索、RRF、Reranking、GraphRAG、Agentic RAG（grader/critique 节点成 2026 标配）、Contextual Embedding（voyage-context-3）与 Contextual Retrieval、2026 reranker 选型与许可证核查（Qwen3-Verify/Reranker、jina-reranker-v3）、CRAG 内化、评估体系（RAGAS 0.4）、源码与生态分析（LangChain 1.4.x/1.6.x、LlamaIndex 0.14.x）、Mini Demo（43 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [向量数据库与 Embedding 基础设施详解](docs/06-rag/vector-db/) — 覆盖 ANN 不可能三角、HNSW/IVF-PQ/DiskANN-Vamana、量化（SQ/PQ/RaBitQ）、Milvus 2.6/Qdrant ACORN/pgvector 等 9 系统对比、GPU 索引 CAGRA、Embedding 服务（TEI/Infinity/BGE-M3/Qwen3-Embedding）、纯 Python Mini Demo（Flat/IVF/HNSW + 量化 + 玩具 embedding 服务，69 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [GraphRAG 与知识图谱检索详解](docs/06-rag/graphrag/) — 覆盖向量检索盲区与图检索三范式、GraphRAG 分层社区索引（v3.3.0）、LightRAG（EMNLP'25，论文编号已更正）/HippoRAG 2（ICML'25）/LazyGraphRAG/KAG 生态对比、实体抽取与 Leiden 社区检测、local/global/多跳查询、成本优化（LazyGraphRAG 索引 0.1%）、纯 Python Mini Demo（抽取 + 图构建 + 社区摘要 + 多跳查询 + 成本对比，78 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [模型量化与压缩基础设施详解](docs/04-llmops/model-quantization/) — 覆盖 PTQ/QAT/QAFT、GPTQ/AWQ/SmoothQuant/QuIP# 算法、FP8/FP4/NVFP4/MXFP4 格式（Blackwell Microscaling、OCP MX v1.0）、GGUF 规范、llm-compressor v0.15.0/Quark（NVIDIA Model Optimizer，仓库迁至 NVIDIA/Model-Optimizer）/GPTQModel v7.10.0/llama.cpp 工具链、vLLM/SGLang/TRT-LLM 量化支持矩阵（AutoAWQ 已归档）、纯 Python Mini Demo（量化误差 + GPTQ 补偿 + SmoothQuant α 扫描 + KV 分组量化 + FP4 块浮点，45 测试）、生产实践与面试题；2026-11 增量刷新：llm-compressor 0.15.0（HIGGS/QAD/MoNe/REAP/MXFP6）、Quark 死链修复、GPTQModel 版本锚（内容更新至 2026-11-17）
- [多模态与语音推理基础设施详解](docs/04-llmops/multimodal-inference/) — 覆盖模态爆炸与延迟预算、统一 token 序列调度、VLM 推理（动态分辨率/视觉 token 账/encoder 重叠）、实时语音链路（三段式 vs 端到端、VAD/打断/双工状态机、first-audio 600ms SLO 分解）、OpenAI Realtime（WebRTC/WebSocket）/Gemini Live/LiveKit 契约、纯 Python Mini Demo（多模态调度 + 语音预算模型 + codec token 账 + 双工状态机，60 测试）、生产实践与面试题（内容更新至 2026-11-17）
- [端侧与边缘推理基础设施详解](docs/04-llmops/edge-inference/) — 覆盖端侧 AI 四力四墙、带宽/异构/隐私三本账、llama.cpp v1.0.0（GGUF/ggml v1.0，2026-11-13）/MLX v0.32.4/Core ML/ExecuTorch v1.6.0/ONNX Runtime v1.32.0+QNN/MLC 运行时生态、内存受限解码与 KV 容量规划、闪存流式加载（mmap/预取）、异构算子放置与回退、LoRA 热切换、MTP 投机解码、端云协同路由与 Private Cloud Compute、纯 Python Mini Demo（带宽账 + KV 容量 + 回退税 + 流式加载 + LoRA 切换 + 端云路由，84 测试）、生产实践与面试题；2026-11 增量刷新：llama.cpp v1.0.0（API 清理/FP8 KV/MoE CPU 专家缓存/server 加固）、ExecuTorch v1.6.0、ONNX Runtime v1.32.0 锚点（内容更新至 2026-11-17）
- [AI SRE 详解](docs/07-ai-sre/) — 覆盖 AI 系统可观测性、OpenTelemetry GenAI 语义约定、SLI/SLO/Error Budget、Burn Rate 告警、AIOps、事故响应与复盘、源码与生态分析、Mini Demo、生产实践与面试题（内容更新至 2026-10-17）
- [Benchmark + Evaluation 详解](docs/07-ai-sre/benchmark-evaluation/) — 覆盖 Agent / LLM / RAG 的可复现评测框架：评测维度（正确性、工具使用、延迟、成本、鲁棒性）、trace-based eval、benchmark 数据集、LLM-as-judge 与规则评估器、离线/在线评测、CI 评估门与生产回归检测，含 CPU 可运行 Mini Demo（确定性 ReAct Agent + tool use + tracer + evaluators，15 测试）（内容更新至 2026-10-17）
- [GPU 故障与大规模训练可靠性工程详解](docs/07-ai-sre/training-reliability/) — 覆盖万卡训练可靠性账本：故障 taxonomy 与统计（Llama 3 466 次中断/78% 硬件/SDC 6 次、Kokolis 1024 卡 MTTF 7.9h）、fail-stop/fail-slow/SDC 三态模型、ETTR 分解与 Daly checkpoint 间隔（网格精确解对照）、冷/热/超热三恢复路径（6.47min 逐段拆解）、热备二项模型与等效算力账、straggler 中位数缓解（FALCON 60.1%）、SDC 双跑/指纹/尖刺检测、PyTorch DCP/torchrun elastic/nvidia-resiliency-ext 子包/Megatron/veRL 生态、TrainMover/ByteRobust/Gemini SOSP'23/CheckFreq FAST'21 学术系统、纯 Python Mini Demo（MTBF/ETTR + Daly 优化 + 故障注入恢复 + straggler + SDC，60 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [安全详解](docs/08-security/) — 覆盖 AI 系统安全、IAM/AuthN/AuthZ、Secrets 管理、Zero Trust、Guardrails、合规与隐私治理、源码与生态分析、Mini Demo、生产实践与面试题（内容更新至 2026-10-17）
- [AI 供应链与模型安全详解](docs/08-security/model-supply-security/) — 覆盖模型工件/训练数据/Agent 工具链三条供应链线：pickle 反序列化与 safetensors 边界、picklescan/Fickling/ModelScan 对比、Sigstore+model-transparency 权重签名链、HF 安全机制边界、MCP tool poisoning/rug pull 与完整性校验、代码执行沙箱选型、投毒 canary 检测、LLM 水印与存活率、模型抽取防御、SLSA 模型化与 G1-G4 门禁、EU AI Act GPAI 义务 2026-08 强制执行与中国标识办法时间线、纯 Python Mini Demo（opcode 扫描 + 签名链 + MCP 完整性 + canary + 水印，57 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [OpenAI 案例研究详解](docs/09-case-study/openai/) — 覆盖 OpenAI 训练与推理基础设施、Azure AI 超级计算机、H100/H200/InfiniBand、连续批处理与 KV Cache 管理、推测解码与预测输出、流式生成、RLHF 与对齐、Red Teaming/Preparedness Framework/System Cards、Triton/Whisper/CLIP、源码与生态分析、Mini Demo（能力分层 + reasoning_effort 路由，19 测试）、生产实践与面试题；2026-10 刷新：GPT-6 Astra（首个 Critical 网络安全评级、Daybreak 门槛、两次训练暂停）、GPT-6 Sol/Luna 永久降价、DevDay 2026（Dots 常驻 Agent/Agents API 公测）、Jalapeño Hot Chips 基准与部署收敛口径、Stargate 交付期（10 GW 宣称/Abilene 0.3GW 在运）、完整退役日历（10-14→2027-01-14），单源高风险事实按宁缺毋滥舍弃（内容更新至 2026-10-17）
- [Anthropic 案例研究详解](docs/09-case-study/anthropic/) — 覆盖 Anthropic 异构算力（AWS Trainium Project Rainier >100 万芯片/5GW、SpaceXAI Colossus 22 万 GPU）、Constitutional AI/RLAIF 两阶段对齐、机制可解释性（transformer-circuits/dictionary learning/Circuit Tracing）、prompt caching（prefix hash + 20-block lookback、5m/1h TTL、pre-warm、workspace 隔离）、extended thinking/computer use/Batch API、RSP/ASL 安全治理、源码与可解释性生态分析、Mini Demo、生产实践与面试题；2026-10 刷新：Opus/Sonnet/Haiku 5.5 三发布（9-22/9-28/10-07，Haiku 双档计价+可调 effort）、2026 Q3 三次缓存读调价（Fable/Mythos 5.1 降至 0.025x）、RSP v3.4 生效日期修正（2026-07-08）、独立评估者机制与 Cyber Mission/Genesis Mission $150M、Trainium3（3nm/2.52 PFLOPS FP8），排除未证实的「Fable 5.5」（27 测试）（内容更新至 2026-10-17）
- [Meta 案例研究详解](docs/09-case-study/meta/) — 覆盖 Meta 基础设施演进（LAMP/Twine/Tectonic → GPU 推荐系统 → 24k/129k H100 GenAI 集群 → Prometheus 1GW/Hyperion 5GW）、开放权重 + OCP 硬件协同设计（Grand Teton/Catalina GB200/MTIA 300–500）、RoCE 与 InfiniBand 双网络织物 + fat-tree 拓扑、同步训练可靠性工程（SDC 治理 Fleetscanner/Ripple/Hardware Sentinel、~50x 中断下降、>95% 有效训练时间）、Tectonic/Hammerspace 存储、PyTorch/FSDP/torch.compile/Triton/Llama Stack/vLLM 开源生态、Llama 3/4 训练与 MoE/iRoPE 推理、Mini Demo（训练集群可靠性 + checkpoint/SDC 模拟器）、生产实践与面试题（内容更新至 2026-07-03）
- [Google 案例研究详解](docs/09-case-study/google/) — 覆盖 TPU 十年自研硅演进（v1→Ironwood，MXU 权重驻留脉动阵列/SparseCore 5×–7×/3D-torus/OCS 可重配拓扑）、NSDI'24 大规模可靠性（healthd + preflight end-to-end check + intent-driven checker、reconfigure 迁移 vs reroute 容错 ICI 路由双路径、99.98% 可用率、每日 0.08% 机器/0.005% ICI 缆/0.04% OCS 故障率、reroute 0.5%–8.6% 步时税）、Falcon 硬件传输（不依赖 PFC、8× 优于 RoCE）、Multislice 跨 Pod 训练（58.9% MFU）、GSPMD/Pathways 编译器自动并行与单控制器、Borg 调度协同、JetStream/tpu-inference 原生推理 + DFlash 投机解码（~3×）、Gemma 3、AI Principles/Frontier Safety Framework、可持续性（PUE 1.09/24/7 CFE）、开源软件栈（JAX/XLA/MaxText）+ 闭源硬件、Mini Demo（3D-torus 延迟优势 + NSDI 双路径恢复模拟器，38 测试）、生产实践与面试题（内容更新至 2026-07-03）
- [DeepSeek 案例研究详解](docs/09-case-study/deepseek/) — 覆盖算法-系统协同设计哲学、DualPipe 流水线气泡消除（45.0%→16.8%）、细粒度专家并行（EP64 all-to-all 重叠）、FP8 混合精度训练（细粒度缩放 + FP32 提升累加）、MLA 低秩 KV 压缩（56.9×）与 DSA 稀疏注意力、HAI-LLM 训练框架、3FS（fire-Flyer File System，SC'24）/DeepEP/DeepGEMM/FlashMLA 开源栈、V3 278.8 万 H800 GPU 小时训练全记录、R1 推理现象与开源策略、V3.2/V4 演进、纯 Python Mini Demo（DualPipe vs 1F1B + FP8 误差 + EP 通信 + MLA 压缩，97 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [xAI 案例研究详解](docs/09-case-study/xai/) — 覆盖 Memphis Colossus 超集群（122 天 10 万卡 H100、Spectrum-X 网络、Supermicro 液冷整柜、200k 扩展与百万卡 Colossus 2 规划）、供电工程（电网容量 + 燃气轮机）、单训练域 vs 多园区权衡（跨园区 AllReduce 吞吐损失 9.9%）、Grok 模型迭代线（Grok-1 开源 → Grok-4.6 上架 AWS Bedrock）、X 数据-分发垂直整合、建设排程关键路径（串行 425 天 vs 压缩 122 天）、三级证据纪律（官方/报道/未证实）、纯 Python Mini Demo（供电规划 + 网络模型 + 排程 + 散热，58 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [Perplexity 案例研究详解](docs/09-case-study/perplexity/) — 覆盖答案引擎推理经济学（成本-质量帕累托、tail latency 哲学）、一次查询的生命线（检索→重排→生成延迟预算）、模型无关主义与 Sonar 系列（定价/退役时间线一手）、Photon（p99 800→65ms）/CobbleDB/SPACE 开源栈、r1-1776、缓存与流式感知延迟、版权对峙与供应商风险、四级证据分类（一手/访谈/报道/未公开）、纯 Python Mini Demo（模型路由 + 缓存 + TTFT + 重排，48 测试）、生产实践与面试题（内容更新至 2026-10-17）
- [Cursor 案例研究详解](docs/09-case-study/cursor/) — 覆盖 AI 编程产品基础设施：ARR $100M→$4B 增长与三次博弈（OpenAI 求购/Windsurf 崩塌/SpaceX 收购，标注报道口径）、Tab 补全 260ms 九段延迟预算、Tab/Apply/Agent 三档模型阶梯、instant-apply（~1000 tok/s、13x/9x 口径）、speculative edits 命中率模型、tab-rl 在线 RL（4 亿次/天、-21%/+28%）、Router（AFC/keep rate/cost-per-commit）、数十万并发云沙箱、索引 Merkle 增量、订阅制推理经济学（225/550/650 盈亏平衡）、三级证据纪律与信息核实声明、纯 Python Mini Demo（索引增量 + 延迟预算 + 投机编辑 + 沙箱调度 + 订阅经济学，89 测试）、生产实践与面试题（内容更新至 2026-10-17）

## 内容更新说明

- 本手册优先引用官方文档、论文、源码与生产实践，避免依赖过时第三方内容。
- vLLM 主题已基于 2026 年中主分支（默认 V1 引擎）进行更新。
- SGLang 主题已基于 2026 年 7 月 v0.5.14 进行更新。

## 贡献

欢迎提交 Issue 和 PR。请遵循统一的章节结构与文档风格。

## License

[CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

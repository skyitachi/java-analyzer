# `perf_memory` 性能与内存 A/B 实测分析

## 1. 标题与核心结论（Executive Summary）

- **对比基线**：`main`（`f111e00`，代码等同 `72ae06d`） vs `perf_memory`（`47a2f8a`，`fix: perf memory`）。
- **一句话结论**：两处改动均带来真实可测的内存收益与小幅 Maven 导入加速，且行为 100% 等价。
- **核心指标速览**：
  - Maven 导入峰值堆内存下降 **64.1%–68.0%**（真实项目节省 47–51 MB；合成 BOM 下降 94.8%），CLI `classpath` 进程 RSS 下降 **48.1%**（102.9 MB → 53.4 MB），导入耗时提速 **4.3%–5.9%**。
  - `ClassPath` 常驻活堆下降 **19.1%–23.9%**（节省 13.5–17.2 MB）。
  - 端到端 `analysis-stats`（`spring-ai-alibaba`，`mimalloc`）峰值 RSS 下降 **~20.2 MB（-3.7%）**。
  - 微基准下热缓存 `ClassPath::build` 耗时增加约 1–10 ms（+2%–14%），但在真实 `mimalloc` 端到端测试中未见回归。

## 2. 改动概览与优化机制

- `crates/project-model/src/maven.rs`：
  - 将有效 POM 的 `<dependencyManagement>` 从单个 `FxHashMap` 拆成 `ManagedTable { own: FxHashMap<...>, imported: Arc<FxHashMap<...>> }`，其中 `own` 保存当前 POM（含继承链）自己声明的条目，`imported` 保存按顺序导入的 BOM 合并表，查找时 `own` 优先。
  - 新增 `Resolver::imported_managed`，以“按顺序解析出的 BOM 路径列表 `Vec<PathBuf>`”为键缓存合并后的 `Arc<FxHashMap<...>>`；导入同一组 BOM 的模块共享同一张只读表，不再为每个 POM 复制上千条受管依赖及其 `String` 键。
- `crates/classfile/src/lib.rs`：
  - `ClassPath::build` 先统计各容器索引结果的总长度，通过 `summaries.reserve_exact(total)` 预留上限容量，结束后 `summaries.shrink_to_fit()` 收回被遮蔽类留下的多余容量，消除 `Vec::push` 按 2 倍增长的容量浪费。
  - `ClassPath::add_summaries` 复用已有 `SmolStr` 键：`shadowed` 复用 `self.classes` 中的键，`super_name` / `interfaces` 在 `self.subtypes` 命中 `Entry::Occupied` 时用表中已有键替换（`*parent = entry.key().clone()`），避免同一父类型名的重复 `Arc<str>` 堆分配；`Entry::Vacant` 使用 `vec![summary_idx]` 精确初始化子类列表。

## 3. 测试方法与正确性校验

- **工具链与构建配置**：rustc 1.99.0、cargo 1.99.0；基准程序与工作区使用一致的 release 配置：`opt-level = 3`、`lto = "thin"`、`codegen-units = 16`、`debug = 1`。
- **三层验证**：
  1. **单元测试与等价性**：在 `perf_memory` 上运行 `cargo test -p classfile -p project-model`，`classfile` **22/22** 通过、`project-model` **131/131** 通过（含新增的 `managed_versions_prefer_own_then_earlier_boms`）。四个 Maven 基准输入的工程图结构哈希与消息哈希在两分支间完全一致；两个真实项目的 `ClassPath` 摘要哈希一致（`ruoyi-vue-pro` `defb5e90074dfbc5`，`spring-ai-alibaba` `2209502b692d9360`）；CLI `classpath` 输出逐字节相同（`ruoyi-vue-pro` 7,979 行，`spring-ai-alibaba` 2,053 行）。
  2. **独立精确堆/耗时计数**：两个独立的 release 基准 crate 分别以路径依赖指向 `main` 与 `perf_memory` 的 `classfile` / `project-model` / `base-db`，使用包装 `std::alloc::System` 的自定义 `GlobalAlloc`（`Relaxed` 原子计数）统计 `live_bytes`、阶段峰值、累计分配字节数与分配调用次数；Maven 导入显式使用离线参数 `maven_use_cli = false`、`gradle_allow_run = false` 以排除 `mvn` 外部进程的干扰。每项先跑 1 次预热，再计时 5 次，并在所有结果释放后做一次干净的单独分配测量。
  3. **真实 Release 二进制**：使用带 `mimalloc` 的 `--release` `java-analyzer` 二进制，配合 `/usr/bin/time -v` 采集墙钟时间、Max RSS，以及 `classpath` / `analysis-stats` 输出。
- **输入状态说明**：最终所有基准与 CLI 实测均在本地 Maven 仓库稳定后执行，两分支看到完全相同的输入。静态导入结果为：`ruoyi-vue-pro` 60 个模块 / 607 个库 / 3 条消息（JDK 8），`spring-ai-alibaba` 12 个模块 / 588 个库 / 0 条消息（JDK 17）。

## 4. 实测结果

### 4.1 Maven 工程导入（`project_model::load_projects`）

运行条件：`LoadOptions { maven_use_cli: false, gradle_allow_run: false, jdk_home: None }`，1 次预热 + 5 次计时。工程规模：

| 用例 | 模块数 | 库数 | 消息数 | 说明 |
|---|---:|---:|---:|---|
| `ruoyi-vue-pro` | 60 | 607 | 3 | 真实多模块 Spring Boot 工程，JDK 8 |
| `spring-ai-alibaba` | 12 | 588 | 0 | 真实多模块 Spring Boot + Spring AI 工程，JDK 17 |
| `synth-bom` | 61 | 300 | 0 | 合成工程：根父 POM 导入 2 个 BOM 共 1,500 条受管依赖，60 个子模块各声明 5 个无版本依赖 |
| `synth-control` | 61 | 300 | 0 | 对照组：根父 POM 直接声明 1,500 条 `<dependencyManagement>`，无 `<scope>import</scope>` |

完整耗时（毫秒，中位数与最小–最大）：

| 用例 | main 中位数（最小–最大） | perf 中位数（最小–最大） | Δ 中位数 | Δ% |
|---|---:|---:|---:|---:|
| `ruoyi-vue-pro` | 3210.415（3188.525–3564.248） | 3072.695（3050.022–3138.052） | -137.720 | -4.29% |
| `spring-ai-alibaba` | 1337.493（1334.896–1340.268） | 1277.995（1272.059–1278.559） | -59.498 | -4.45% |
| `synth-bom` | 47.111（46.632–58.422） | 13.799（13.724–14.030） | -33.312 | -70.71% |
| `synth-control` | 163.481（163.032–164.152） | 162.746（162.124–163.291） | -0.735 | -0.45% |

精确堆分配（释放此前所有结果后的单次干净测量）：

| 用例 | 指标 | main | perf | Δ | Δ% |
|---|---|---:|---:|---:|---:|
| `ruoyi-vue-pro` | `peak_delta_bytes` | 73,357,177 | 26,307,613 | -47,049,564 | -64.14% |
| | `retained_delta_bytes` | 412,172 | 412,172 | 0 | 0.00% |
| | `total_alloc_bytes` | 2,123,425,665 | 1,760,798,613 | -362,627,052 | -17.08% |
| | `total_alloc_count` | 18,203,238 | 16,082,942 | -2,120,296 | -11.65% |
| `spring-ai-alibaba` | `peak_delta_bytes` | 74,563,405 | 23,833,893 | -50,729,512 | -68.04% |
| | `retained_delta_bytes` | 247,264 | 247,264 | 0 | 0.00% |
| | `total_alloc_bytes` | 849,668,703 | 675,396,386 | -174,272,317 | -20.51% |
| | `total_alloc_count` | 6,803,643 | 5,905,615 | -898,028 | -13.20% |
| `synth-bom` | `peak_delta_bytes` | 53,422,366 | 2,777,355 | -50,645,011 | -94.80% |
| | `retained_delta_bytes` | 190,680 | 190,680 | 0 | 0.00% |
| | `total_alloc_bytes` | 114,647,641 | 16,892,003 | -97,755,638 | -85.27% |
| | `total_alloc_count` | 912,172 | 192,183 | -719,989 | -78.93% |
| `synth-control` | `peak_delta_bytes` | 94,327,080 | 94,350,368 | +23,288 | +0.02% |
| | `retained_delta_bytes` | 194,800 | 194,800 | 0 | 0.00% |
| | `total_alloc_bytes` | 418,421,181 | 418,464,965 | +43,784 | +0.01% |
| | `total_alloc_count` | 4,377,743 | 4,378,585 | +842 | +0.02% |

进程 Max RSS 对比（Maven 基准进程整体，`/usr/bin/time`）：

| 用例 | main Max RSS | perf Max RSS | Δ | Δ% |
|---|---:|---:|---:|---:|
| `ruoyi-vue-pro` | 101,548 KB | 44,864 KB | -56,684 KB | -55.82% |
| `spring-ai-alibaba` | 102,308 KB | 42,304 KB | -60,004 KB | -58.65% |
| `synth-bom` | 77,156 KB | 8,204 KB | -68,952 KB | -89.37% |
| `synth-control` | 131,684 KB | 131,308 KB | -376 KB | -0.29% |

说明与边界：

- `retained_delta_bytes` 为 0 变化，是因为 `Resolver`（含缓存的有效 POM 与共享的 BOM 受管表）只在导入过程中存在，导入结束后全部释放；返回的 `ProjectGraph` 布局与内容在两分支间完全相同（如 `ruoyi-vue-pro` 的 412,172 字节、`spring-ai-alibaba` 的 247,264 字节来自图结构本身）。
- 共享 BOM 场景收益显著：`synth-bom` 峰值堆下降 94.8%、累计分配下降 85.3%、耗时下降 70.7%；真实项目峰值堆下降 64.1%–68.0%，累计分配下降 17.1%–20.5%。
- 边界确认：`synth-control` 中子模块仍通过继承的 `<dependencyManagement>` 各自构造 1,500 条 `own` 条目，无法共享 BOM 表，因此指标基本中性（峰值、字节数、次数 +0.01%–0.02%，耗时 -0.45%）。

### 4.2 类路径索引构建（`classfile::ClassPath::build`）

运行条件：`project_model::build_class_path(&graph)`，先执行 1 次预热构建并丢弃（使磁盘索引缓存与线程池热启动），再计时 5 次；另做一次反序 10 次复测验证稳定性。

完整耗时（毫秒，中位数与最小–最大）：

| 用例（类数；容器数） | main 中位数（最小–最大） | perf 中位数（最小–最大） | Δ 中位数 | Δ% |
|---|---:|---:|---:|---:|
| `ruoyi-vue-pro`（184,094 类；625 容器，含 JDK 8） | 76.931（73.572–77.602） | 78.194（76.592–84.484） | +1.263 | +1.64% |
| `spring-ai-alibaba`（155,241 类；589 容器，含 JDK 17） | 75.098（74.446–79.361） | 85.489（81.419–90.329） | +10.391 | +13.84% |
| `ruoyi-vue-pro` 复测（10 次，perf 先跑） | 68.838（66.955–74.114） | 77.760（76.673–80.851） | +8.922 | +12.96% |
| `spring-ai-alibaba` 复测（10 次，perf 先跑） | 75.051（69.167–93.182） | 81.476（75.597–84.927） | +6.425 | +8.56% |

精确堆分配（测量时 `ClassPath` 仍存活；基线为已加载的 `ProjectGraph`）：

| 用例 | 指标 | main | perf | Δ | Δ% |
|---|---|---:|---:|---:|---:|
| `ruoyi-vue-pro` | `retained_delta_bytes`（`ClassPath` 活堆） | 71,045,699 | 57,498,155 | -13,547,544 | -19.07% |
| | `peak_delta_bytes` | 74,545,835 | 65,850,175 | -8,695,660 | -11.66% |
| | `total_alloc_bytes` | 195,695,504 | 184,721,740 | -10,973,764 | -5.61% |
| | `total_alloc_count` | 749,652 | 765,410 | +15,758 | +2.10% |
| `spring-ai-alibaba` | `retained_delta_bytes`（`ClassPath` 活堆） | 72,197,536 | 54,953,836 | -17,243,700 | -23.88% |
| | `peak_delta_bytes` | 75,275,856 | 67,741,712 | -7,534,144 | -10.01% |
| | `total_alloc_bytes` | 202,618,465 | 189,028,357 | -13,590,108 | -6.71% |
| | `total_alloc_count` | 790,953 | 805,934 | +14,981 | +1.89% |

结构诊断（两分支的 `summaries()` 结构与计数完全一致）：

| 项目 | `summaries.len()` | `size_of::<ClassSummary>()` | `next_pow2` | `Vec::push` 理论容量浪费 | 父类型/接口总条目 | `len <= 23` 内联条目 | `len > 23` 堆条目（出现次数） | `len > 23` 唯一字符串数 | 重复出现次数 | 可省负载字节 | 估算可省 `Arc` 分配字节 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ruoyi-vue-pro` | 184,094 | 80 | 262,144 | 6,244,000 | 259,392 | 120,052 | 139,340 | 31,082 | 108,258 | 4,566,914 | 6,685,928 |
| `spring-ai-alibaba` | 155,241 | 80 | 262,144 | 8,552,240 | 219,290 | 98,077 | 121,213 | 31,259 | 89,954 | 4,288,202 | 6,041,240 |

记忆节省来源说明（三者叠加后与实测常驻活堆下降 13.5–17.2 MB 吻合）：

1. **`summaries` 精确容量**：`Vec::push` 增长到 `next_pow2 = 262,144` 容量时，`ClassSummary` 大小 80 字节，理论冗余分别为 6.24 MB（`ruoyi-vue-pro`）与 8.55 MB（`spring-ai-alibaba`）；`reserve_exact(total)` 与 `shrink_to_fit()` 消除了这部分浪费。
2. **>23 字节父类型/接口名的 `SmolStr` 去重**：`SmolStr` 对长度 ≤23 字节的字符串内联存储、0 堆分配；超过 23 字节时使用 `Arc<str>`（16 字节头 + 负载，8 字节对齐）。两个项目分别有 139,340 与 121,213 次堆字符串出现，只有 31,082 与 31,259 个唯一值，重复 108,258 与 89,954 次；按 `Arc<str>` 实际分配大小估算共节省约 **6.69 MB** 与 **6.04 MB** 堆分配（仅负载字节为 4.57 MB 与 4.29 MB）。`shadowed` 路径同样复用 `self.classes` 已有键，避免被遮蔽类名的重复字符串。
3. **`Entry::Vacant` 初始容量与剩余差额**：`vec![summary_idx]` 初始容量为 1（此前 `Vec::new()` 首次 `push` 直接分配到容量 4），对子类很少的父类型减少了 `subtypes` 中各 `Vec<u32>` 的容量冗余。实测常驻堆总节省比“第 1 项 + 第 2 项”理论值之和还多约 0.6 MB（`ruoyi-vue-pro`）至 2.65 MB（`spring-ai-alibaba`），量级与该项贡献一致。其代价是 `Vec` 从容量 1 向后增长时会多触发若干次小分配/重分配，导致 `total_alloc_count` 上升约 2%（+2.10% / +1.89%）。
4. **耗时解释**：在 `System` + 原子计数分配器的微基准下，热构建耗时略慢几毫秒（+1.3–10.4 ms，约 +2%–14%，10 次反序复测结论一致），主要来自额外的 `reserve_exact` / `shrink_to_fit` 工作、上述更多的小分配，以及计数分配器的原子操作/多线程竞争放大开销；`total_alloc_bytes` 仍下降 5.6%–6.7%。在真实 `mimalloc` 端到端测试中未观察到该回归（见 4.3，`Class path` 阶段反而略快但存在噪声，整体墙钟时间持平）。

### 4.3 端到端 Release CLI（`mimalloc`）

#### `java-analyzer classpath`

- `spring-ai-alibaba`（每分支 3 次，无 `mvn` 调用、0 条告警）：

| 分支 | 墙钟时间（3 次） | 墙钟中位数 | Max RSS（3 次） | RSS 中位数 |
|---|---|---|---:|---:|
| main | 1.31 s / 1.25 s / 1.26 s | 1.26 s | 93,004 / 102,992 / 102,860 KB | 102,860 KB |
| perf | 1.19 s / 1.19 s / 1.20 s | 1.19 s | 53,676 / 53,428 / 53,436 KB | 53,436 KB |
| Δ（main → perf） | — | -0.07 s（-5.56%） | — | **-49,424 KB（-48.05%）** |

两分支标准输出逐字节一致（2,053 行）。

- `ruoyi-vue-pro`：由于本地 Maven 仓库缺少 `yudao-module-*-api:2.2.0-jdk8-snapshot` 等构件，CLI 默认配置（`maven_use_cli = true`）在两分支上都会触发 `mvn` 兜底且解析失败（各 4 条 WARN、输出 9 条提示），耗时受外部 `mvn` 进程主导（main 9.10 s / 696,712 KB，perf 8.88 s / 705,528 KB，RSS 含 `mvn` 子进程），因此不做 3 次计时统计；两分支标准输出仍逐字节一致（7,979 行）。不计 `mvn` 外部干扰的纯静态导入数据见 4.1。

#### `java-analyzer analysis-stats spring-ai-alibaba`

每分支各运行 2 次，单次墙钟约 21.5–22.2 s；功能输出完全一致（588 个库、155,241 个类、564 个文件 / 100,689 行、8,202 个符号、0 个语法错误、2 个语义错误、表达式类型已知率 99.7%，各类诊断计数相同）。

| 指标 | main 第 1 / 第 2 次 | perf 第 1 / 第 2 次 | 中位数 Δ（main → perf） |
|---|---|---:|
| `Project` 导入阶段耗时 | 1.31 s / 1.25 s | 1.22 s / 1.19 s | -0.075 s（-5.86%） |
| `Class path` 阶段耗时 | 89.61 / 84.58 ms | 74.46 / 78.55 ms | -10.59 ms（-12.16%，噪声较大） |
| 总墙钟时间 | 21.91 / 21.65 s | 21.48 / 22.23 s | +0.075 s（+0.34%，基本持平） |
| `/usr/bin/time -v` Max RSS | 546,712 / 536,152 KB | 517,576 / 524,960 KB | **-20,164 KB（-3.72%）** |
| 进程内打印的内存峰值 | 534 / 524 MB | 505 / 513 MB | **-20 MB（-3.78%）** |
| 补全命中率采样耗时 | 4.65 / 4.55 s | 4.42 / 4.38 s | -0.20 s（-4.3%） |
| 编辑后延迟阶段耗时 | 14.37 / 14.29 s | 14.30 / 15.10 s | 基本持平 / 噪声内 |

在 `mimalloc` 端到端分析中，内存收益与组件微基准一致（约减少 20 MB 峰值 RSS），耗时为噪声水平，未见 `ClassPath::build` 微基准中几毫秒量级的回归。

## 5. 后续可继续优化方向

- `crates/classfile/src/lib.rs`：
  - `subtypes` 插入时复用 `self.classes` 已有的 `SmolStr` 键（可再消去约 3.1 万跨表重复键，并减少 `entry(parent.clone())` 带来的 `Arc` 引用计数抖动）。
  - 为 `self.classes` 预留容量（目前仅 `summaries` 做了 `reserve_exact`）。
- `crates/project-model/src/maven.rs`：
  - 针对非 BOM 的大型 `<parent>` `<dependencyManagement>` 继承场景（对照组峰值约 94 MB），在子模块未覆盖相关属性时可考虑复用父级 `own` 表。

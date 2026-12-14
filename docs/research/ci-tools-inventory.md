# SpinalHDL CI 工具 × 作业矩阵（ci-tools-inventory）

- 研究日期：2026-07-13
- 一手来源：SpinalHDL `dev` @ `0180bd922775b5c9e77db085dd73795cda1d5656`（= `ls-remote github dev`，远端同步）；SpinalHDL-docker `master` @ `4b90f82`（CI 镜像工具链口径）
- 方法：只读 `git show / git grep`（已提交内容），零构建、零测试执行。所有 file:line 均相对 SpinalHDL dev 分支，除非注明。
- 结论词汇：调用 = 该作业的执行路径上会 fork 该外部工具；间接 = 经 Makefile/子进程/sby 内部调用；休眠 = 定义存在但无触发路径；未确认 = 源码无法判定（多为需运行或需核对镜像 tag 内容）。

## 1. CI 流清单（workflow 为权威）

`.github/workflows/`（dev 分支）共 7 个有效文件 + 1 个废弃文件：

| 文件 | 触发 | 角色 |
|---|---|---|
| run-tests.yml | push/PR→dev、dispatch | 调 sbt-tests.yml（scala 2.12.18, 镜像 v1.4.0）+ scaladoc job |
| run-tests-verilator5.yml | push/PR→dev、dispatch | 调 sbt-tests.yml（**与 run-tests.yml 入参完全相同**，见 §6.3） |
| run-tests-2_13.yml | push/PR→dev、dispatch | 调 sbt-tests.yml（scala 2.13.12, 镜像 v1.4.0） |
| sbt-tests.yml | 仅 workflow_call | 13 个作业（下表主体） |
| mill-tests.yml | 仅 workflow_call | 12 个 mill 作业；**无任何调用方（休眠）** |
| push-docs.yml | push→dev、release | scaladoc→gh-pages，裸 runner 上跑 sbt |
| docker.yml | push tag | 构建/推送 ghcr.io 镜像（FROM docker 仓 master 镜像） |
| scalafmt.yml.deprecated | — | 已废弃（仅引用 actions/sbt） |

sbt-tests.yml 的 13 个作业（全部 `container: ghcr.io/spinalhdl/docker:${{ inputs.docker_image_version }}`）：
compile（:22-37）、idslplugin-test（:41-47）、idslpayload-test（:52-58）、core-test（:63-69）、core-formal（:74-80）、core-psl（:85-91）、sim-test（:96-102）、tester-test（:107-115，票面所称 "tester-core" 实际名）、tester-formal（:120-126）、tester-psl（:131-137）、lib-test（:142-150）、lib-formal（:155-161）、lib-psl（:166-172）。

## 2. 工具 × 作业矩阵

图例：●=直接调用 ◐=仅部分测试类触发（默认注册） ○=间接（经 sby/cocotb Makefile 等） —=不调用

| 工具 | compile | idslplugin-test | idslpayload-test | core-test | core-formal | core-psl | sim-test | tester-test | tester-formal | tester-psl | lib-test | lib-formal | lib-psl | run-tests:scaladoc | push-docs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sbt | ● | ● | ● | ● | ● | ● | ● | ● | ● | ● | ● | ● | ● | ● | ● |
| git(submodule) | ● | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| verilator(SpinalSim) | — | — | — | ◐ | — | — | — | ◐ | — | — | ◐ | — | — | — | — |
| iverilog(SpinalSim) | — | — | — | ◐ | — | — | — | ◐ | — | — | ◐ | — | — | — | — |
| ghdl(SpinalSim VPI) | — | — | — | ◐ | — | — | — | ◐ | — | — | ◐ | — | — | — | — |
| ghdl(直接 -a/-e/-r) | — | — | — | ◐ | — | — | — | — | — | — | ◐ | — | — | — | — |
| ghdl(psL formal 插件) | — | — | — | — | — | ● | — | — | — | ● | — | — | ● | — | — |
| sby(SymbiYosys) | — | — | — | — | ● | ● | — | — | ● | ● | — | ● | ● | — | — |
| yosys(经 sby) | — | — | — | — | ○ | ○ | — | — | ○ | ○ | — | ○ | ○ | — | — |
| yices(默认 SMT solver) | — | — | — | — | ○ | ○ | — | — | ○ | ○ | — | ○ | ○ | — | — |
| z3(1 个测试) | — | — | — | — | ○ | — | — | — | ○ | — | — | — | — | — | — |
| python3+cocotb | — | — | — | ◐ | — | — | — | ◐ | — | — | ◐ | — | — | — | — |
| iverilog(cocotb icarus) | — | — | — | ○ | — | — | — | ○ | — | — | ○ | — | — | — | — |
| ghdl(cocotb vhdl) | — | — | — | ○ | — | — | — | ○ | — | — | ○ | — | — | — | — |

mill-tests.yml（休眠流）：compile 作业 `mill __.compile` + git submodule（mill-tests.yml:26）；各测试作业 `mill <mod>[<v>].test...`（:42,53,64-65,76,87,98,109,120,131,142-143,154,166）。工具面与 sbt 流对称（同样的 SpinalSim/formal/cocotb 测试类集合），故矩阵不再重列。

注：
- sim-test（`sbt sim/test`，sbt-tests.yml:102）：sim/src/test 仅 6 个 `object ... extends App` 手动 playground（sim/src/test/scala/spinal/sim/{Test2,TestGhdl,TestIVerilog,TestVCS,TestVerilator,TestXSim}.scala），无 scalatest suite → 该作业实际不执行任何测试、不调用任何仿真工具。
- core-test/lib-test/tester-test 的 ◐ 项：同一作业内，不同测试类触发不同后端组合（§3）。
- z3 仅一处测试选择（tester/src/test/scala/spinal/tester/code/FormalApi.scala:138，spinal.tester.* 包 → 落在 tester-formal）。

## 3. 逐条证据

### 3.1 sbt / mill / git
- sbt：sbt-tests.yml:30-31（`sbt ++<v> compile`、`sbt Test/compile`）、:47,58,69,80,91,102,115,126,137,150,161,172（各测试作业）；run-tests.yml:35（`sbt unidoc`）；push-docs.yml:26（`sbt clean '++ 2.12.13' unidoc`，裸 ubuntu-22.04 + setup-java temurin 17，push-docs.yml:13-21）。
- sbt 版本：镜像内 sbt-launch 1.11.2（SpinalHDL-docker Dockerfile，run 阶段 curl sbt-launch-1.11.2.jar）。
- mill：mill-tests.yml:26（`mill __.compile`）等；镜像 mill 1.1.0（Dockerfile `ARG MILL_VERSION="1.1.0"`）。
- git submodule：sbt-tests.yml:27-28、mill-tests.yml:23-24 `git submodule update --init --recursive`；.gitmodules 唯一子模块 `tester/src/test/python/cocotblib` = github.com/SpinalHDL/CocotbLib.git。
- compile 作业角色（问题 g）：root 项目 `all` aggregate (sim, idslpayload, idslplugin, core, lib, tester)（build.sbt:74,84），故 `sbt compile`/`sbt Test/compile` 覆盖全部六模块 main+test 源；随后 `actions/cache/save`（sbt-tests.yml:32-37，path `**/`，key `<os>-compiled-<sha>`）；下游作业经 `.github/actions/get-compiled`（actions/cache/restore 同 key，.github/actions/get-compiled/action.yml）取回。角色 = 共享编译扇出。

### 3.2 verilator（问题 a）
- SpinalSim verilator 后端：sim/src/main/scala/spinal/sim/VerilatorBackend.scala:45（`class VerilatorBackend`）、:546（`verilatorBinFilename = "verilator"`）、:709（make 编译 C++ model，`VM_PARALLEL_BUILDS=1`）；入口 SimVerilator sim/src/main/scala/spinal/sim/SimVerilator.scala:7；`SimConfig.withVerilator` core/src/main/scala/spinal/core/sim/SimBootstraps.scala:720。
- 谁在 CI 里跑：SpinalSimFunSuite.test 默认注册三个变体 —— `verilator_<name>`（tester/src/main/scala/spinal/tester/SpinalSimTester.scala:63-68）、`ghdl_<name>`（:69-73，ghdlEnabled 默认 true，:51）、`iverilog_<name>`（:74-78，iverilogEnabled 默认 true，:52）。继承 SpinalSimFunSuite 的测试文件分布：spinal.core 7 个、spinal.lib 7 个、spinal.tester.* 13 个（按文件计）。个别 suite 只跑 verilator：`onlyVerilator()`（SpinalSimTester.scala:54-58）用于 SpinalSimCatTester.scala:8、SpinalSimStreamFifoTester.scala:83、SpinalSimAPlicTester.scala:268。
- 版本约束：**无硬约束**。代码仅解析 `verilator --version`（VerilatorBackend.scala:591-593）用于缓存哈希（:616）与代码生成分支：`genWrapperCpp(verilatorVersionDeci >= 4.034)`（:708）、生成代码内 `#if VERILATOR_VERSION_INTEGER >= 504700`（:113）。没有 minimum-version 报错路径。
- 有效版本来自镜像：SpinalHDL-docker master Dockerfile `ARG VERILATOR_VERSION="v5.036"`（build-verilator 阶段）。CI 消费 tag **v1.4.0**（run-tests*.yml），该 tag 的 Dockerfile 内容未核（见 §7）。
- `VM_DEFAULT_RULES: "0"`（sbt-tests.yml:111,146，env 作用于 tester-test/lib-test 两作业）：仓内源码无消费点（grep 仅命中 workflow），为 Verilator 侧 make 变量（verilator/verilator master `include/verilated.mk.in` 的 `CFG_CXXFLAGS_PCH` 机制），SpinalHDL 提交 dae108c（2025-07-28）加入以关闭预编译头生成。

### 3.3 sby / yosys / solvers（问题 b）
- 形式化统一走 SymbiYosys：core/src/main/scala/spinal/core/formal/SymbiYosysBackend.scala —— `sbyFileName`/`genSby()`（:113-120，生成 `<top>.sby`），执行 `sby`（:177，Windows 为 sby.exe）+ `-f <top>.sby`（:181）。
- solver：`SmtBmc` 默认 `solver = SmtBmcSolver.Yices`（:58）；枚举 SmtBmcSolver（:29-45）= Yices / bitwuzla(注 "is untested") / Boolector(注 untested) / Z3 / mathsat(注 untested) / cvc4 / cvc5(注 untested)；其他引擎 Aiger/Abc（:86-90）。
- 测试侧 solver 选择：默认 yices；Z3 仅 FormalApi.scala:138（`SmtBmc(stdt=true, nopresat=true, solver=SmtBmcSolver.Z3)`）。已提交测试中无 boolector/cvc4/cvc5 选择点。
- yosys 来源：**镜像内**，CI 不自建。SpinalHDL-docker master Dockerfile：`YOSYS_VERSION="yosys-0.41"`、`SYMBIYOSYS_VERSION="yosys-0.41"`（sby 仓库）、what4-solvers `snapshot-20221212`（cvc4/cvc5/z3/yices/yices-smt2）、`BOOLECTOR_VERSION="3.2.2"`（含 lingeling/btor2tools）。历史路径 tools.sh 曾拉 fpga-toolchain nightly-20211006 与自建 verilator/ghdl（tools.sh:14-57），但其引用方 actions/tools 未被任何当前 workflow 引用（§3.8）。
- 触达作业：core-formal（sbt-tests.yml:80 `tester/testOnly spinal.core.* -n spinal.tester.formal`）、tester-formal（:126）、lib-formal（:161）。挂 formal tag 的测试类 = SpinalFormalFunSuite 子类共 16 个：spinal.core/BitVectorTests、spinal.lib/{CounterFormalTester,UtilsChecker}、spinal.tester.code/FormalApi、spinal.tester.scalatest/Formal{Arbiter,Axi4Downsizer,DeMux,DispatcherSequencial,FifoCC,Fifo,Fork,History,Join,Mux,Simple,StreamExtender}Tester。

### 3.4 psl 作业（问题 c）
- 机制：SpinalFormalFunSuite.test 对**测试名含 "ghdl"** 者挂 `spinal.tester.psl` tag 并以 `formalpsl_` 前缀注册（tester/src/main/scala/spinal/lib/formal/SpinalFormalFunSuite.scala:10,23-26）；否则挂 `spinal.tester.formal`（:28）。
- 执行路径：这些测试调用 `runXxxTest(GhdlFormalBackend)`（如 FormalApi.scala:346-351）。FormalConfig 对两个 formal 后端统一构造 `SymbiYosysFormalBackendImpl`，`withGhdl = (backend == GhdlFormalBackend)`（FormalBootstraps.scala:340-355；`withGhdl` setter 在 :143-146 并打印 "experimental" 警告）。
- withGhdl 时：yosys 脚本改用 `ghdl --std=08 --no-assert-cover <src> -e <top>`（SymbiYosysBackend.scala:153-154），sby 命令追加 `--yosys "yosys -m ghdl"`（:178-179）→ 依赖 **ghdl + ghdl-yosys-plugin**（镜像 master 有：`GHDL_VERSION="f5b887f"`、`GHDL_PLUGIN_VERSION="0c4740a"`）。
- 即 psl 作业 = 经 sby/yosys/ghdl 插件跑的 GHDL 形式化测试，**不涉及独立 PSL 编译器**（"psl" 为历史命名）。已知 psl 用例集中在 FormalApi 的 `*.ghdl` 测试（:346,349,388,436 等）；16 个 SpinalFormalFunSuite 子类中其余是否含 .ghdl 命名测试未逐一核（数量未确认）。
- 触达作业：core-psl（:91）、tester-psl（:137）、lib-psl（:172）。

### 3.5 iverilog（问题 d）
- **是，CI 使用**，两条路径：
  1. SpinalSim IVerilog 后端：`SimConfig.withIVerilog`（SimBootstraps.scala:733；`SpinalIVerilogBackend` :306-310），经 SpinalSimFunSuite 的 `iverilog_<name>` 变体在 core-test/tester-test/lib-test 默认执行（SpinalSimTester.scala:52,74-78）；后端实现 sim/src/main/scala/spinal/sim/IVerilogBackend.scala。
  2. cocotb verilog 仿真器：cocotb Makefile.sim 仅在 vhdl 时覆盖 `SIM ?= ghdl`（tester/src/test/python/spinal/common/Makefile.sim），verilog 分支走 cocotb 默认 SIM=icarus（即 iverilog+vvp）。
- 镜像 iverilog 来自 apt（Dockerfile DEPS_RUNTIME 含 `iverilog`；历史 tools.sh 亦 `apt install iverilog`）。
- 注意：iverilog 变体是否在当前 CI 全绿未验证（零构建纪律，§7）。

### 3.6 ghdl（问题 e）
- **是，CI 使用**，三条路径：
  1. SpinalSim Ghdl 后端（VPI）：`SimConfig.withGhdl`（SimBootstraps.scala:729），`ghdl_<name>` 变体默认执行（SpinalSimTester.scala:51,69-73）；实现 sim/src/main/scala/spinal/sim/GhdlBackend.scala。
  2. 直接 CLI：SpinalTesterGhdlBase（tester/src/main/scala/spinal/tester/scalatest/SpinalTesterGhdlBase.scala）逐字调用 `ghdl -a --ieee=synopsys ...`、`ghdl -e ...`、`ghdl -r ... [--vcd]`（checkHDL/simulateHDL）。活动用例：RomTesterGhdlBoot（tester/src/test/scala/spinal/core/RomTester.scala:152 → core-test）、StreamTesterGhdlBoot（spinal/lib/StreamTester.scala:80 → lib-test）、SerdesSerialTesterBoot（spinal/lib/experimental/com/serial/SerdesSerialTester.scala:47 → lib-test）；其余 *GhdlBoot 大多被注释（BundleTester.scala:63、CommonTester.scala:128 等）。
  3. 形式化 psl 路径（§3.4，sby + yosys -m ghdl 插件）。
- 镜像 ghdl 自建于 f5b887f + ghdl-yosys-plugin 0c4740a（master 口径）。

### 3.7 cocotb / python（问题 f）
- **是，CI 使用；两个目录都不是本地残留**：
  - `tester/src/test/python/` = 提交的 cocotb 用例源（每目录一个 Makefile + .py）；另加子模块 `cocotblib`（CocotbLib）。
  - `cocotbWorkspace/` = 运行时生成目录：`workspaceRoot = "./cocotbWorkspace"`（SpinalTesterCocotbBase.scala:15），VHDL/Verilog 顶层即生成于此（:27-28,42-43）；已被 .gitignore 覆盖。
- 触发：继承 SpinalTesterCocotbBase 的**活动**测试类 —— spinal.core 包（AnalogConnectionTester.scala:64、BlackboxTester.scala:40、BundleTester.scala:68、ClockDomainConfigTester.scala:200、CommonTester.scala:134、FixedPointTester.scala:47、InOutTester.scala:96,163,205、InternalClockTester.scala:72、LibTester.scala:25、MsgSeqTester、MultiClockTester.scala:48、OperatorTester.scala:294、PllAAssertSDeassertTester.scala:42、RomTester 等）→ core-test；spinal.lib 包（StreamTester.scala:85、StreamTester2.scala:37、Axi4SharedOnChipRamTester.scala:7、FloatingTester.scala:83、FloatingTester2.scala:99）→ lib-test；spinal.tester.scalatest 包（AhbLite3InterconnectTester.scala:64、AhbLite3OnChipRamTester.scala:18、Apb3I2cSlaveTester.scala:26、Apb3Spi{Master,Slave}CtrlTester、Axi4Interconnect{,2}Tester、Axi4SharedSdramCtrlTester.scala:9、Axi4SlaveFactoryTester.scala:34、AxiLite4SlaveFactoryTester.scala:33 等）→ tester-test。
- 机制：每个 *CocotbBoot 测试先 `genVhdl`/`genVerilog`（纯 SpinalHDL 代码生成），再 `doTest` 执行 `make TOPLEVEL_LANG=vhdl|verilog`（SpinalTesterCocotbBase.scala:56-77），Makefile 链 include `$(cocotb-config --makefiles)/Makefile.sim`（common/Makefile.sim）→ python3 + cocotb（镜像 pip `cocotb==1.8.1 cocotb-test click`）+ iverilog(verilog)/ghdl(vhdl)；通过判据 = 输出含 `FAIL=0 SKIP=0`（:77）。

### 3.8 遗留/未引用资产（裁剪候选）
- `.github/actions/tools/action.yml`（install_tools/install_fpga_toolchain/purge_cocotb）：当前 workflow 无任何引用（grep 仅 get-compiled 被引用）；其固定版本（verilator v4.218、ghdl v1.0.0、fpga-toolchain nightly-20211006，tools.sh）与镜像现实脱节。
- `.github/actions/sbt/action.yml`：仅 scalafmt.yml.deprecated 引用。
- `scala.yml`（仓根）：不在 .github/workflows/ 下，GH Actions 不会加载（死文件；内含 ghdl mcode + verilator 4.040 的旧流程）。
- `.travis.yml`：travis 时代 docker 流程（`./travis.sh -c`），host 作业整段注释（死文件）。
- `sim/yolo/`：手工 playground（TestMem*.v 等），仅被 sim/src/test 的 App 对象引用，非 CI 路径。
- `core/src/test/scala/landa/*`（10 文件）：仅被 compile 作业 Test/compile 编译，无作业执行（无 `sbt core/test`）。

## 4. 镜像内工具清单（SpinalHDL-docker master @ 4b90f82 Dockerfile）

| 工具 | 版本（master 口径） | CI 消费点 |
|---|---|---|
| Verilator | v5.036 | SpinalSim verilator 变体、VM_DEFAULT_RULES |
| yosys | yosys-0.41 | sby 内部 |
| SymbiYosys(sby) | yosys-0.41 tag | formal/psl 作业 |
| what4-solvers | snapshot-20221212（cvc4, cvc5, z3, yices, yices-smt2） | sby SMT BMC（yices 默认, z3 一处） |
| boolector | 3.2.2 + lingeling + btor2tools | 可选 solver（已提交测试未选用） |
| GHDL | f5b887f | ghdl_ 变体、SpinalTesterGhdlBase、psl |
| ghdl-yosys-plugin | 0c4740a | psl（yosys -m ghdl） |
| iverilog | apt(22.04) | iverilog_ 变体、cocotb verilog |
| python3 + pip | 22.04 | cocotb 运行环境 |
| cocotb / cocotb-test / click | 1.8.1 / - / - | *CocotbBoot 测试 |
| mill | 1.1.0 | mill-tests（休眠） |
| sbt | 1.11.2 | 全部 sbt 作业、push-docs |
| openjdk-17 | apt | JVM |
| 其他依赖 | libgnat-10、libtcl8.6、ccache、g++/gcc、libboost1.74-dev | ghdl/iverilog/VPI 构建依赖 |

镜像构成链：SpinalHDL `.github/Dockerfile`（docker.yml 构建，tag 触发）= `FROM ghcr.io/spinalhdl/docker:master`（docker 仓）+ builder 阶段 clone SpinalHDL **master** 并 publishLocal + run 阶段 COPY /opt、/sbt。即 CI 测试镜像 = docker 仓工具链 + SpinalHDL 制品。

## 5. 关键问题速答

- **a** sim 系作业是否经 SpinalSim verilator 后端跑仿真？→ sim-test 作业本身不跑（sim/src/test 无 suite）；verilator 仿真实际发生在 core-test/tester-test/lib-test 的 SpinalSimFunSuite `verilator_` 变体（默认注册）。版本约束：代码无硬约束（仅 ≥4.034 代码生成分支、≥5.047 预处理分支、版本入缓存哈希），有效版本 = 镜像（master 口径 v5.036；v1.4.0 tag 未核）。
- **b** formal 作业调 sby 吗？→ 是（SymbiYosysBackend.scala:177,181）；默认 solver yices（:58），z3 一处（FormalApi.scala:138）；yosys 用镜像内（0.41 + sby 0.41 + what4-solvers + boolector），CI 不自建（自建路径 tools.sh 已无引用方）。
- **c** psl 作业是什么？→ 测试名含 "ghdl" 的 SpinalFormalFunSuite 测试（tag 映射见 SpinalFormalFunSuite.scala:23-26），经 SymbiYosysBackend withGhdl 路径执行 sby + `yosys -m ghdl`（ghdl 插件）；无独立 PSL 工具。
- **d** iverilog 被 CI 使用？→ 是（iverilog_ 变体 + cocotb icarus）。
- **e** ghdl 被 CI 使用？→ 是（ghdl_ 变体、直接 ghdl -a/-e/-r 的 SpinalTesterGhdlBase 用例、psl 插件路径）。
- **f** cocotb 被 CI 使用？→ 是；tester/src/test/python 为提交源码（+cocotblib 子模块），cocotbWorkspace/ 为 CI 运行时生成目录（非本地残留）。
- **g** compile job 角色？→ sbt compile + Test/compile（root aggregate 六模块）+ cache save（key os-compiled-sha），供全部下游作业 get-compiled 复用；兼做 git submodule 初始化（cocotblib）。

## 6. 裁剪建议（供 image-split 决策）

1. **镜像必须保留**：verilator、yosys、sby、what4 solvers（yices 必需；z3 建议保留，1 个测试依赖）、ghdl、ghdl-yosys-plugin、iverilog、python3、cocotb(1.8.1)、sbt、JDK17。这些每一项都有当前 CI 执行路径（§3）。
2. **boolector/cvc4/cvc5/mathsat/bitwuzla**：镜像携带但已提交测试零选用（枚举中标 "untested"）；可从镜像移除以缩体积，保留 yices+z3。若保留 what4-solvers 包则成本很低（同包附带），取舍取决于包粒度。
3. **mill**：镜像内置 mill 1.1.0，但 mill-tests.yml 无任何调用方（休眠）→ 可先保留（成本小）或确认 mill 流去留后裁剪。
4. **workflow 侧清理建议**（SpinalHDL 仓，非镜像）：
   - run-tests-verilator5.yml 与 run-tests.yml 入参完全一致（同为 v1.4.0 镜像）→ 二选一或显式改指不同镜像 tag，否则是纯冗余（约 13 个作业 × 2 的 CI 成本）。
   - sim-test 作业近似空转（无 suite）→ 可删除或把真正想跑的 sim 用例补成 scalatest。
   - 死资产：actions/tools、actions/sbt、tools.sh、scala.yml、.travis.yml（§3.8）。
5. **VM_DEFAULT_RULES=0** 仅作用于 tester-test/lib-test 两作业（sbt-tests.yml:111,146）：若镜像/Verilator 升级改变 PCH 行为，该 env 是行为开关，裁剪镜像时需保留语义理解（这是 verilator make 变量，非 SpinalHDL 代码消费）。

## 7. 未确认项（UNCONFIRMED）

1. **v1.4.0 镜像 tag 的工具版本**：本文镜像清单以 SpinalHDL-docker master@4b90f82 的 Dockerfile 为口径；CI 实际消费 tag v1.4.0，需按该 tag 的 Dockerfile 复核（票 04 范围）。
2. **ghdl_/iverilog_/cocotb 变体在当前 CI 的运行状态**：注册路径已从源码确认，但零构建纪律下未验证其在 dev 上实际通过（若某后端在 v1.4.0 镜像中损坏，对应作业会红，需查 CI 运行记录）。
3. **psl 用例全量**：仅确认 FormalApi 的 *.ghdl 测试；其余 15 个 SpinalFormalFunSuite 子类是否含 .ghdl 命名测试未逐一核。
4. **push-docs 对 runner 预装 sbt 的依赖**：workflow 用裸 ubuntu-22.04 + setup-java，未显式装 sbt（依赖 GH runner 镜像自带），此为 runner 侧事实，超出本仓文件可证范围。

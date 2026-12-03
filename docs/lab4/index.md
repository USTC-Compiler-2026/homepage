# Lab4 中间代码优化

本次实验要求同学们在建木编译器中实现两种中间代码优化。

- Mem2Reg（Memory to Register Promotion）：将可提升的局部变量转换为 SSA 值，消除冗余的 `load` 和 `store` 指令。
- LICM（Loop Invariant Code Motion）：将可以安全提前执行的循环不变量移至循环前置块，减少循环中的重复计算。

## 同步实验仓库

在 Lab3 使用的本地仓库中执行以下命令，获取课程仓库的 `lab4` 分支并创建本地实验分支。

```bash
git fetch upstream
git switch -c lab4 upstream/lab4
```

Lab4 框架已提供前端、Light IR 生成、龙芯后端、`phi` 指令的后端翻译和运行时统计。本次实验需补全 `src/passes/` 下的四个文件，建议按以下顺序完成。

1. `Dominators.cpp`（支配分析）
2. `Mem2Reg.cpp`（内存到寄存器的提升）
3. `LoopDetection.cpp`（循环检测）
4. `LICM.cpp`（循环不变代码外提）

如需添加辅助成员变量或函数，可在 `include/passes/` 对应的头文件中补充。

## 实验内容

### 阶段一 支配分析与 Mem2Reg

1. 阅读 [Dominators](dominator.md)，实现直接支配节点、支配边界以及支配树子节点的计算。
2. 阅读 [Mem2Reg](Mem2Reg.md)，实现沿支配树的变量重命名。用当前 SSA 值替换 `load` 的结果，根据 `store` 更新变量的当前值，并为 `phi` 指令补全各前驱边上的输入。
3. 测试分支汇合和循环回边处的 `phi` 指令，确保数组和全局变量的访存操作得到保留。

### 阶段二 循环检测与 LICM

1. 阅读[循环相关介绍](loop.md)和 [LoopDetection](loop_detect.md)，在框架识别出的回边基础上构建自然循环，并维护循环的嵌套关系。
2. 阅读 [LICM](LICM.md)，识别可以安全外提的整数 `add`、`sub` 和 `mul` 指令，并按依赖顺序移至循环前置块。
3. 新建前置块时，更新分支指令的目标、基本块的前驱和后继关系，以及循环头 `phi` 指令的输入。注意检查循环体执行零次的情况。访存、除法和函数调用的外提为选做内容，须保证优化前后程序的行为一致。

## 本地构建与测试

本次实验可以在 Linux 或 VS Code 的 WSL 环境中完成。构建编译器需要 CMake、支持 C++17 的编译器、Flex 和 Bison。运行测试还需要 Python 3，以及 Lab3 中配置的龙芯交叉 GCC 和 QEMU。工具链安装方法见 [Lab3 后端环境配置](../lab3/environment.md)。如需进行 [CFG 可视化调试](dominator.md#ir-cfg)，还需安装 LLVM 的 `opt` 和 Graphviz。

在仓库根目录执行以下命令。如果工具链安装在其他目录，请将对应的 `bin` 加入 `PATH`。

```bash
export PATH="/opt/cross-tools.gcc_glibc/bin:/opt/qemu/bin:$PATH"
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 4
python3 tests/4-opt/eval_lab4.py raw
```

测试程序默认使用 `build/cminusfc`。`raw` 模式用于检查未开启优化时的编译和运行结果。完成各阶段的代码后，重新构建编译器，再运行相应的测试。

```bash
python3 tests/4-opt/eval_lab4.py mem2reg
python3 tests/4-opt/eval_lab4.py licm
python3 tests/4-opt/eval_lab4.py all --check-optimization --keep build/lab4-results
```

`licm` 模式同时开启 Mem2Reg 和 LICM。测试程序比较标准输出和退出码，并报告以下指标。

- `alloca`：IR 中保留的局部对象分配大小（字节）。
- `cost`：运行时统计的指令加权开销。
- `time`：程序运行时间（微秒）。

`--check-optimization` 检查指定公开测例的优化效果，`--keep` 保留生成的 IR、汇编和程序输出，便于调试。

## 提交方式

完成当前阶段并提交代码后，将 `lab4` 推送到自己 fork 的 GitLab 仓库。

```bash
git push -u origin lab4
```

在希冀实验平台选择 Lab4 对应的提交项，按页面要求填写个人 GitLab 仓库和分支信息。提交项、具体填写格式及截止时间以本次实验发布通知为准。平台操作见[课程平台介绍](../exp_platform_intro/README.md#作业及实验提交)。

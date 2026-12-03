# Mem2Reg

在前面的实验中，局部变量通常由 `alloca` 指令分配空间，通过 `load` 和 `store` 指令进行访问。Mem2Reg（Memory to Register Promotion）通过插入 `phi` 指令和变量重命名，将可提升的局部变量转换为 SSA（Static Single Assignment，静态单赋值）形式的值，消除冗余访存，并为常量传播、死代码消除和循环优化提供基础。

## 算法介绍

### 阅读和学习

请阅读 [Mem2Reg 介绍](./Mem2Reg介绍.pdf)，了解基本原理。下面介绍本实验使用的算法。

### Mem2Reg 工作效果

下图展示了可提升局部变量的优化过程。

![alt text](image-6.png)

执行 `%op1 = load i32, i32* %op0` 时，前一条 `store` 已经将 `0` 写入 `%op0` 指向的内存，因此可以用 `0` 替换 `%op1` 的所有使用。同理，可以用 `1` 替换 `%op2` 的所有使用。


本实验保留以下访存操作。

- 对全局变量的访存。
- 通过指针类型的函数参数访问内存。
- 对 `alloca` 分配的数组的访存，例如下标在运行时才能确定的 `b[c]`。

可提升局部变量的访存在重命名时移除，相应的无用 `alloca` 由后续的 `DeadCode` 清理。

### 单基本块的转换


假设一个基本块中的 `load` 和 `store` 都访问可提升的局部变量。按指令顺序扫描基本块，遇到 `store` 就记录变量的新值，遇到 `load` 就用记录的值替换该指令的结果。下图展示了上例的处理过程。

![alt text](image-9.png)

用 `0` 和 `1` 替换 `%op1` 和 `%op2` 的所有使用后，即可移除原来的 `load` 和 `store` 指令。这一过程称为重命名（rename）。

### 多基本块的转换

![alt text](image-11.png)

在多个基本块之间，变量当前的值可能取决于控制流路径。如上图所示，若从 `B1` 进入 `B3`，`%b = load %a` 读到的值为 `2`，若从 `B2` 进入则为 `1`。此时，可以在 `B3` 中插入 `%a1 = phi i32 [2, %B1], [1, %B2]`，再用 `%a1` 替换 `%b`。`B4` 采用同样的处理方式。

![alt text](image-10.png)

图中的 `phi` 使用简写形式表示前驱块及其对应的值。实际 Light IR 的操作数顺序为 `[值, 前驱块]`。

### 插入 phi 指令

插入 `phi` 是算法的第一步。设基本块 `A` 中有指令 `store %n, %a`。如果在后续被 `A` 支配的基本块中，`%a` 的值没有被修改，就可以用 `%n` 替换这些块中对应的 `load`。

对于 `A` 的支配边界中的基本块 `B`，执行到 `B` 的路径可能经过 `A`，也可能绕过 `A`，此时需要用 `phi` 汇合不同路径上的值。

因此，对每个可提升变量，先找到包含其 `store` 指令的基本块，在这些基本块的支配边界上插入 `phi`。新插入的 `phi` 也是一个定值点，需要继续处理其所在块的支配边界。

![alt text](image-12.png)

重复上述过程，直到不存在需要为该变量插入 `phi` 的新基本块。每个基本块对同一变量最多插入一条 `phi` 指令。

框架已在 `generate_phi()` 中为各个可提升的局部变量插入 `phi`，并建立两张表供 `rename()` 使用。

- `phi_to_alloca_` 记录每条新插入的 `PhiInst*` 对应的局部变量 `AllocaInst*`。
- `bb_to_phi_` 记录各基本块中新插入的 `phi`。这些 `phi` 的输入由 `rename()` 按前驱边补全。

### 执行 rename

变量重命名从函数入口块开始，沿支配树进行深度优先遍历。处理一个基本块时，需要根据当前路径上的定值替换 `load`，并为后继块的 `phi` 补全输入。处理完支配树的一个子树后，还需要恢复进入该子树之前的变量值。

![alt text](image-13.png)

例如，处理 `B1` 时，`store 2, %a` 将 `%a` 的当前值更新为 `2`。如果直接用这个值处理另一条分支上的 `B2`，就会错误地将其中的 `%b = load %a` 替换为 `2`，而该 `load` 实际应读到 `B0` 写入的 `1`。

框架使用 `var_val_stack`（`std::map<AllocaInst *, std::vector<Value *>>`）为每个可提升的局部变量维护一个定值栈。在调用 `rename()` 前，每个栈已压入一个与变量类型匹配的零值。遍历基本块 `bb` 时，栈顶为当前路径上的最新定值。

- 进入基本块 `bb` 时，准备局部列表 `pushed_vars`。每次压入新定值都记录一次对应的变量。
- 处理 `bb_to_phi_` 中属于当前块的 `phi`，通过 `phi_to_alloca_` 找到对应变量并将 `phi` 压入该变量的栈。处理 `store` 时，先检查其目标 `AllocaInst*` 是否存在于 `var_val_stack` 中（借此排除数组等不可提升的 `alloca`），若存在则将存入的值压栈，并标记删除该 `store`。
- 处理 `load` 时，同样检查其来源 `AllocaInst*` 是否在 `var_val_stack` 中；若存在，取栈顶的最新值 `new_val`，调用 `load->replace_all_use_with(new_val)` 替换所有使用，再标记删除该 `load`。
- 遍历当前块的所有**后继基本块**，通过 `bb_to_phi_` 找到这些块中待补全的 `phi`，再用 `phi_to_alloca_` 查出对应的变量 `var`。调用 `phi->add_phi_pair_operand(var_val_stack[var].back(), bb)` 填入 `[值, 前驱块]`。这里的 `bb` 是当前块。
- 递归处理支配树上的所有子节点。
- 退出当前基本块 `bb` 时，遍历 `pushed_vars`，对每个记录的变量执行一次 `pop_back()` 恢复现场，最后删除待删除列表中的 `load` 和 `store` 指令（无用的 `alloca` 留给后续 `DeadCode` 清理，不要在 `rename` 中删除）。

整个 `rename` 函数的流程如下：

```cpp
rename(BasicBlock* bb)
{
    // 1. 从 bb_to_phi_ 取出本块的 phi，通过 phi_to_alloca_ 找到变量，压栈并记录到 pushed_vars

    // 2. 遍历基本块所有指令：
    // - 若为针对可提升局部变量的 store val, a：将 val 压入 var_val_stack[a]，记入 pushed_vars，标记删除该 store
    // - 若为针对可提升局部变量的 b = load a：将 b 的所有使用替换为 var_val_stack[a].back()，标记删除该 load

    // 3. 对后继块在 bb_to_phi_ 中的每条 phi，找到对应变量 a，调用 phi->add_phi_pair_operand(var_val_stack[a].back(), bb)

    // 4. 对支配树上 bb 的所有孩子 bn，递归执行 rename(bn)

    // 5. 恢复现场：对 pushed_vars 中的每个变量 a，执行 var_val_stack[a].pop_back()

    // 6. 删除标记需要删除的 load 和 store 指令
}
```

## 在 CodeGen 中处理 Phi

框架会在实际走到的控制流边上，为后继块的 `phi` 选择对应的输入。若一条边上有多个 `phi` 要赋值，后端先保存所有输入，再写入目标槽位。例如，循环回边上的两个 `phi` 可以交换各自的旧值，顺序写入会覆盖后续赋值使用的输入。

本节的后端翻译由框架提供。可用 `13_phi_parallel_copy` 对照优化前后的输出，并查看循环头的 `phi`。

## 实验任务

### 代码撰写

1. 补全 `src/passes/Mem2Reg.cpp` 文件，使编译器能够正确执行 Mem2Reg

### 本地测试

按 [Lab4 本地构建与测试](index.md#本地构建与测试)构建项目。补全 Mem2Reg 后，在仓库根目录运行以下命令，检查分支汇合和循环回边上的 `phi` 输入。

```bash
python3 tests/4-opt/eval_lab4.py mem2reg --keep build/lab4-results
```

选择一个包含可提升局部变量的用例，对照 `raw` 和 `mem2reg` 模式的 IR。观察原本的 `load`、`store` 如何替换为 SSA 值，并比较分配字节数 `alloca`。后端仍使用栈式分配，`alloca` 统计的是 IR 层保留的局部对象分配字节数。

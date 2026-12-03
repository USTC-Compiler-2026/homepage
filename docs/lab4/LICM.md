# LICM

## 循环不变代码外提介绍

循环不变代码外提（Loop Invariant Code Motion，LICM）将循环中可以安全提前执行的不变计算移至循环之前。以下代码中，`y`、`z`、`k` 的值在循环执行过程中保持不变。

```cpp
int i = 0;
while (i < n) {
    int x1 = y + z;
    int x2 = x1 * k;
    a[i] = i + x2;
    i = i + 1;
}
```

`x1` 和 `x2` 的计算可以移至循环前，其中 `x2` 依赖 `x1`，需要按顺序计算。`i + x2` 的结果随 `i` 变化，仍需在循环中计算。若循环体执行零次，外提后的加法和乘法也会执行一次。

外提时还需考虑指令能否安全地在循环之前执行。例如，循环中的除法可能只在除数非零时执行，提前执行可能导致除零错误。访存及函数调用也可能受执行条件约束。读者可以进一步了解 [Loop Rotate](https://llvm.org/docs/Passes.html#passes-loop-rotate) 对循环结构的调整，本实验的必做内容为 LICM。

## 如何识别循环不变量？

Mem2Reg 得到的 IR 采用静态单赋值形式（SSA）。每个 SSA 值只有一个定义，但循环中的指令可能反复执行，每次得到的值也可能不同。

1. 遍历自然循环，将可安全提前执行的整数 `add`、`sub`、`mul` 作为候选。
2. 如果候选指令的每个操作数满足以下任一条件，就把它加入外提序列：
   - 是常量（`Constant`）、函数形参（`Argument`）或全局变量（`GlobalVariable`）；
   - 是一条定义在循环外的指令，即 `inst->get_parent()` 不在 `loop->get_blocks()` 返回的基本块列表中；
   - 是此前已经被识别出的循环不变量。
3. 反复扫描，直到没有新的循环不变量。以开头的示例为例，识别出 `x1` 后才能进一步识别出 `x2`。按识别顺序外提指令，使每条指令的定义先于使用。

### 选做：访存与调用

分析访存时，可以通过 `FuncInfo::load_ptr` 和 `FuncInfo::store_ptr` 追踪指针来源，并用 `FuncInfo::get_stores` 查询调用可能写入的对象。外提 `load` 还要证明循环中的写操作不会影响读取结果，并且在前置块执行读取是安全的。

分析函数调用时，可以使用 `FuncInfo::is_pure` 判断函数的纯性，并检查实参是否为循环不变量、调用能否安全地提前执行。外提须保持程序的可观察行为，涉及 I/O、写内存等副作用的指令应保留。

## 如何进行外提？

循环前置块（PreHeader）是外提指令的插入位置。它是循环头（Header）唯一的**循环外**前驱，且唯一的后继是循环头。已有基本块满足这两个条件时可以直接复用（此时无需修改 CFG 边和 `phi`）。

![循环前置块在控制流图中的位置](image-19.png)

需要新建前置块时，将所有从循环外进入循环头的边重定向到前置块，并让前置块无条件跳转到循环头。更新相应分支目标及基本块的前驱和后继。循环内部回边仍直接指向循环头。

![重定向循环外入口边](figs/loop_preheader.svg)

## 为 PreHeader 维护 Phi

新建前置块后，需要更新循环头 `phi` 指令中的前驱块及对应的值。

- **只有一个循环外前驱时**，将循环头 `phi` 中对应的前驱块替换为 `preheader`，保留原来的输入值。
- **有多个循环外前驱时**：例如循环头原有 `%a = phi [%b1, block1], [%b2, block2], [%b3, block3], [%b4, latch]`，其中前三条输入来自循环外。可以在前置块中用新的 `phi` 汇合这些输入，再将结果传给循环头：
  - 前置块中加入 `%ap = phi [%b1, block1], [%b2, block2], [%b3, block3]`。
  - 循环头中改为 `%a = phi [%ap, preheader], [%b4, latch]`，循环回边上的输入保留。

将已识别的循环不变量按依赖顺序移到前置块的跳转指令之前。

!!! warning "移动指令时保留指令对象"

    使用 `old_bb->remove_instr(inst)` 将指令从原基本块移出，调用 `inst->set_parent(preheader)` 更新其所属的基本块，再用 `preheader->add_instr_before_terminator(inst)` 将其插入前置块的终止指令之前。注意区分 `remove_instr()` 和 `erase_instr()`，后者会释放指令对象。

## 代码撰写

补全 `src/passes/LICM.cpp`。必做任务包括安全外提整数 `add`、`sub`、`mul`，以及插入前置块时维护 CFG 和循环头的 `phi`。访存、除法和调用的外提为选做。

## 本地测试

按 [Lab4 本地构建与测试](index.md#本地构建与测试)构建项目。在仓库根目录运行以下命令，查看三种模式下的正确性和指令开销。

```bash
python3 tests/4-opt/eval_lab4.py all --check-optimization --keep build/lab4-results
```

比较 `11_opt_effect` 的 `mem2reg` 与 `licm` 结果，检查循环不变量在 IR 中的位置和 `cost` 是否下降。用 `12_guarded_div` 检查受条件保护的除法是否被错误地提前执行。

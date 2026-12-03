# Dominators

支配分析是实现 Mem2Reg 和循环检测的基础。本实验采用 Cooper 等人提出的 [A Simple, Fast Dominance Algorithm](Dom.pdf) 求解支配关系，下面介绍相关概念和算法。

## 算法介绍

### 支配关系

节点 $A$ 支配节点 $B$（或称 $A$ 是 $B$ 的支配节点），是指从入口节点 $Entry$ 到达节点 $B$ 的每条路径都一定会经过 $A$。我们将 $A$ 支配 $B$ 记作 $A\ dom\ B$。

特别地，我们认为 $A$ 支配 $A$ 自身。

![alt text](image-2.png)

### 直接支配节点和支配树

可以证明，如果 $M$ 支配 $B$ 且 $N$ 支配 $B$，那么要么 $M$ 支配 $N$，要么 $N$ 支配 $M$。

由此可以定义直接支配：

> $A$ 直接支配 $B$，当且仅当 $A$ 支配 $B$、$A \ne B$，并且任意支配 $B$ 的非 $B$ 节点都支配 $A$。记作 $A\ idom\ B$。

直观上，$B$ 的直接支配节点就是离 $B$ 最近的支配节点。从 $Entry$ 可达的节点中，只有 $Entry$ 没有直接支配节点。

将每个节点的直接支配节点作为它的父节点（parent），就能得到一棵以 $Entry$ 为根的支配树：

![alt text](image-5.png)

在这棵树上，每个节点支配以它为根的子树中的所有节点，并直接支配它的孩子节点。

### 支配边界

首先定义**严格支配**（Strict Dominance）：若 $A$ 支配 $B$ 且 $A \ne B$，则称 $A$ 严格支配 $B$。

若 $A$ 支配 $B$ 的某个前驱，但不严格支配 $B$（即 $A$ 不支配 $B$，或者 $A = B$），则 $B$ 属于 $A$ 的支配边界（Dominance Frontier）。例如当存在回边指向循环头时，循环头就会出现在自身的支配边界中。

### 朴素支配节点集计算方法

我们需要求解 $n$ 的支配节点集合 $DOM(n)$，也就是从 $entry$ 到 $n$ 一定会经过的所有节点。

对于非入口块 $n$，从入口到 $n$ 的每条路径都会经过它的某个前驱。除 $n$ 自身外，支配 $n$ 的节点必须支配每个从入口可达的前驱。这对应如下的数据流方程：

$$
DOM(n) = \left(\bigcap_{p \in preds(n)}DOM(p) \right) \cup \{n\}
$$

可以通过数据流迭代来求解。迭代开始时，所有非入口节点的支配节点集合都初始化为全集，迭代按逆后序进行以获得更高效率。

该算法的伪代码如下：

![alt text](image-3.png)


### A Simple, Fast Dominance Algorithm

这也是我们实验中采用的方法。

$DOM(n)$ 由支配树上 $n$ 的所有祖先节点以及 $n$ 本身组成。因此，只需求出每个节点的直接支配节点，就可以确定支配关系。

要构建支配树，先求出每个可达的非入口块的直接支配节点。它是该块所有可达前驱在支配树上的最近公共祖先。只有一个可达前驱时，该前驱就是直接支配节点。

框架在 `run()` 中为每个基本块建立 `idom_` 条目，初值为 `nullptr`。`create_idom()` 在迭代前设置 `idom_[entry] = entry`，将入口块标记为支配树的根。迭代时通过 `get_idom(pred) != nullptr` 判断前驱是否已确定直接支配节点。

框架已实现辅助函数 `intersect(b1, b2)`，用于寻找两个节点在支配树上的最近公共祖先（LCA）。下图是按后序编号的伪代码。

![alt text](image-17.png)

!!! note "后序与逆后序编号"

    在后序编号下，严格支配节点的编号大于被支配节点的编号，因此图中的 `intersect` 沿 `idom` 向上移动编号较小的节点。框架使用逆后序编号，所以应移动编号较大的节点。两个节点相遇时得到最近公共祖先。

---

然后按照逆后序（`reverse_post_order`）进行数据流迭代，计算每个可达节点的直接支配节点：

![alt text](image-4.png)

在这个算法的实现中，每次迭代都会将当前节点的 `idom` 更新为所有**已计算出 `idom` 的前驱**在支配树上的最近公共祖先。之所以要跳过尚未计算出 `idom` 的前驱，是为了解决下面这种环状回边情况：

![alt text](image-1.png)

当首次计算 `idom(1)` 时，它的前驱 `2` 还没有被遍历到，因此 `idom(2)` 尚未确定。结合前面朴素数据流方程的思路，未计算过的前驱相当于集合为全集（取交集等于不变），所以在计算时直接跳过尚未确定 `idom` 的前驱即可。

框架中的 `create_reverse_post_order()` 已经从函数入口出发，通过 DFS 为可达块构建逆后序序列。计算直接支配节点和支配边界时，只遍历序列中的基本块，并跳过 `idom` 为 `nullptr` 的前驱。支配分析完成后，不可达块的 `idom` 仍为 `nullptr`。

### 计算支配边界

![alt text](image-7.png)

注意伪代码里 `doms` 指的是上文提到的 `idom`。此外，实现时如果某个前驱 `p` 不可达（`get_idom(p) == nullptr`），需要直接跳过，避免 `runner` 沿空指针回溯。

## 实验任务

### 阅读与学习

- 阅读 PassManager、FuncInfo 和 DeadCode 的实现，了解如何编写 pass

### IR CFG

可以使用 [opt](https://llvm.org/docs/CommandGuide/opt.html) 和 [dot](https://manpages.ubuntu.com/manpages/trusty/man1/dot.1.html) 将 IR 中的控制流图转换为图片，辅助检查支配树的正确性。

这是可选的调试步骤。按 [Lab0 环境配置](../lab0/software.md#llvmclang-安装)安装 LLVM 后，用 `opt --version` 检查命令是否可用。若系统仅安装了带版本号的命令，例如 `opt-18`，下文用对应命令替换 `opt`。图像由 Graphviz 生成，可在 Ubuntu 下安装。

```
$ sudo apt install graphviz
```

以如下 `test.ll` 文件为例：

??? info "test.ll"

    ```c
    define i32 @cmp(i32 %arg0, i32 %arg1) {
    label_entry:
      %op2 = icmp slt i32 %arg0, %arg1
      %op3 = zext i1 %op2 to i32
      %op4 = icmp ne i32 %op3, 0
      br i1 %op4, label %label5, label %label7
    label5:                                                ; preds = %label_entry
      ret i32 1
    label6:
      ret i32 0
    label7:                                                ; preds = %label_entry
      ret i32 0
    }

    define i32 @main() {
    label_entry:
      %op0 = call i32 @cmp(i32 1, i32 2)
      ret i32 %op0
    }
    ```

在 `test.ll` 的同级目录下：

```shell
$ opt -passes=dot-cfg -disable-output test.ll
Writing '.cmp.dot'...
Writing '.main.dot'...
```

可以看到 opt 输出了两个 dot 文件，分别与 ll 中的两个函数对应。然后我们使用 dot 工具将其转化为图片：

```shell
$ dot .main.dot -Tpng > main.png
$ dot .cmp.dot -Tpng > cmp.png
```

比如得到的 `cmp.png` 如下：

![](figs/cmp.png)

???+ info "调试接口"

    `Dominators` 对象创建时已关联一个函数。可以调用 `dump_cfg()` 导出 CFG，在完成支配分析后调用 `dump_dominator_tree()` 导出支配树。接口定义在 `include/passes/Dominators.hpp`。

### 代码撰写

补全 `src/passes/Dominators.cpp` 中的 `create_idom()`、`create_dominance_frontier()` 和 `create_dom_tree_succ()`，分别求出直接支配节点、支配边界和支配树的子节点。

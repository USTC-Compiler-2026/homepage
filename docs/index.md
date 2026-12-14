# <strong>编译原理与技术</strong>

!!! Info "说明"

    本课程主页为 2026 秋季学期李诚老师班《编译原理与技术》课程主页，包含了理论课与实验课的相关信息。

<hr class="hr-my" data-content="(●′∀｀●) 我是分隔线 (●′∀｀●)">

## <strong>课程简介</strong>

本课程是计算机科学与技术专业的核心课，旨在深入探讨程序设计语言的设计和实现技术，涵盖与程序设计语言理论相关的知识，并培养学生将课程中学到的概念和技术应用于软件设计和开发的能力。内容包括编译器构建的基本原理，包括词法分析、语法分析、语义分析、中间代码生成、代码优化和目标代码生成。同时，本课程结合现代编译技术和趋势，使用 LLVM 和龙芯后端，基于自主设计的教学实验框架“建木”，设计现代化的编译器工具。

## <strong>课程信息</strong>

### <strong>上课时间与地点</strong>

    时间：1~15 周，1(6,7) 和 3(3,4)
    地点：高新校区 GT-B112

### <strong>联系方式</strong>

<strong>教师</strong>

- 李诚（<chengli7@ustc.edu.cn>）
- 徐伟（<xuweihf@ustc.edu.cn>）

<strong>助教</strong>

  - 乔昱霖（<qiaoyulin@mail.ustc.edu.cn>）
  - 游兴业（<xingye@mail.ustc.edu.cn>）
  - 王宇航（<wyh2022@mail.ustc.edu.cn>）
  - 孙婧雯（<sunj1ngwen@mail.ustc.edu.cn>）
  - 艾琮焜（<ack@mail.ustc.edu.cn>）
  - 吴卫昊（<wweihao@mail.ustc.edu.cn>）
  - 卿文杰（<qingwenjie@mail.ustc.edu.cn>）
  - 李波（<hfustc_libo@mail.ustc.edu.cn>）

<strong>其它</strong>

- QQ 群：463276055
- 希冀实验平台（作业及实验提交）：<http://cscourse.ustc.edu.cn/>
<!-- - 录课视频（需校内统一身份认证）：<https://v.ustc.edu.cn/1/2024-1/capture-course/011163.02/detail> -->


## <strong>公告</strong>
- 2026-08-30：[课程平台介绍](exp_platform_intro/README.md) 已发布
- 2026-09-20：[Lab0](lab0/index.md)已发布
- 2026-09-21：[第一次作业](hw/011163_26FA_HW1.pdf)已发布
- 2026-09-24：[Lab1](lab1/index.md)已发布
- 2026-09-30：[第二次作业](hw/011163_26FA_HW2.pdf)已发布
- 2026-10-08：[第三次作业](hw/011163_26FA_HW3.pdf)已发布
- 2026-10-21：[Lab2](lab2/index.md)已发布
- 2026-11-05：[第四次作业](hw/011163_26FA_HW4.pdf)已发布
- 2026-11-18：[Lab3](lab3/index.md)已发布
- [Lab4 实验说明](lab4/index.md)

## <strong>教学课件</strong>

|     日期     |                            标题                             |                                                                          课件                                                                          |
|:----------:|:---------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------:|
| 2026-08-31 |                         编译原理和技术导论                         |                                                       [Intro](ppt/Lecture1-Intro.pdf)                                                       |
| 2026-09-02 |                           词法分析                            |                             [Lexical-analysis](ppt/Lecture2-Lexical-analysis.pdf)                             |
| 2026-09-07 |                           词法分析                            |                             [Lexical-analysis](ppt/Lecture2-Lexical-analysis.pdf)                             |
| 2026-09-09 |                           语法分析 - 上下文无关文                            |                             [Parser-part1](ppt/Lecture3-Parser-part1.pdf)                             |
| 2026-09-14 |                           语法分析 - 自顶向下 - 递归下降 & 语法分析 - 自顶向下 - LL(1) 文法                            |                             [Parser-part2](ppt/Lecture4-Parser-part2.pdf)，[Parser-part3](ppt/Lecture5-Parser-part3.pdf)                             |
| 2026-09-16 |                      语法分析 - 自底向上 - 移进规约 & LR 分析器的简单模型                       |                                                    [Parser-part4](ppt/Lecture6-Parser-part4.pdf)，[Parser-part5](ppt/Lecture7-Parser-part5.pdf)                                                  |
| 2026-09-21 |                     语法分析 - 简单的 LR 方法 & 规范的 LR 方法                      |                                                    [Parser-part6](ppt/Lecture8-Parser-part6.pdf)，[Parser-part7](ppt/Lecture9-Parser-part7.pdf)        
| 2026-09-23 |           中间代码表示            |                                 [IR](ppt/Lecture10-IR.pdf)                                 |
| 2026-09-28 |           语法制导翻译 - 语法制导定义 & S/L 属性的定义           |                                 [Translation-part1](ppt/Lecture11-Translation-part1.pdf), [Translation-part2](ppt/Lecture12-Translation-part2.pdf)                                 |
| 2026-10-12 |           语法制导翻译 - 语法制导翻译方案 & L 属性定义的翻译方案           |                                 [Translation-part3](ppt/Lecture13-Translation-part3.pdf), [Translation-part4](ppt/Lecture14-Translation-part4.pdf)                                 |
| 2026-10-14 |           中间代码翻译 - 简单语句 & 控制流与布尔表达式翻译            |              [IR-Translation-part1](ppt/Lecture15-IR%20Translation-part1.pdf), [IR-Translation-part2](ppt/Lecture16-IR%20Translation-part2.pdf)              |
| 2026-10-26 |              中间代码生成 - 标号回填与布尔表达式 & 标号回填与控制流语句             |          [IR-Translation-part3](ppt/Lecture17-IR%20Translation-part3.pdf)，[IR-Translation-part4](ppt/Lecture18-IR%20Translation-part4.pdf)          |
| 2026-10-28 |             中间代码翻译 - 类型表达式及自动构造 & 符号表与声明语句翻译             |          [IR-Translation-part5](ppt/Lecture19-IR%20Translation-part5.pdf)， [IR-Translation-part6](ppt/Lecture20-IR%20Translation-part6.pdf)                              |
| 2026-11-02 |               中间代码翻译 - 数组寻址 & 运行时管理 - 存储组织 & 运行时管理 - 栈式分配               |                  [IR-Translation-part7](ppt/Lecture21-IR%20Translation-part7.pdf), [Runtime-part1](ppt/Lecture22-Runtime-part1.pdf), [Runtime-part2](ppt/Lecture23-Runtime-part2.pdf),                  |
| 2026-11-04 |                   运行时管理 - 非局部名字 & 代码生成 - 简单机器模型 & 机器无关代码优化 - 常见优化方法                    |                          [Runtime-part3](ppt/Lecture24-Runtime-part3.pdf), [CodeGen-part1](ppt/Lecture25-CodeGen-part1.pdf),  [IR Opt-part1](ppt/Lecture26-IR%20Opt-part1.pdf)                         |
| 2026-11-09 |                   机器无关代码优化 - 数据流与到达定值分析 & 机器无关代码优化 - 可用表达式分析 & 活跃变量分析                   |                       [IR Opt-part2](ppt/Lecture27-IR%20Opt-part2.pdf), [IR Opt-part3](ppt/Lecture28-IR%20Opt-part3.pdf), [IR Opt-part4](ppt/Lecture29-IR%20Opt-part4.pdf)                                                   |
| 2026-11-23 | 机器无关代码优化 - 基本块内的优化 & 寄存器分配 & 寄存器分配 - 图着色 | [IR Opt-part5](ppt/Lecture30-IR%20Opt-part5.pdf), [Register](ppt/Lecture31-RegAlloc-part1.pdf), [RegAlloc-part2](ppt/Lecture32-RegAlloc-part2.pdf) |
| 2026-11-25 | 流图中的循环 & 静态类型检查 | [Loop](ppt/Lecture33-Loop.pdf), [Type-Check](ppt/Lecture34-Type-Check.pdf) |
| 2026-11-30 | 机器无关代码优化 - 确定活跃区间 & 数据流优化之 GVN | [LiveInterval](ppt/Lecture35-LiveInterval.pdf), [GVN](ppt/Lecture36-GVN.pdf) |
| 2026-12-09 | 面向目标机器的代码优化 - 指令并行与调度 | [Backend-Opt](ppt/Lecture37-Backend-Opt.pdf) |
<!--
| 2025-11-12 |           机器无关代码优化 - 可用表达式分析 & 活跃变量分析 & 基本块内优化            | [IR Opt-part3](ppt/Lecture28-IR%20Opt-part3.pdf), [IR Opt-part4](ppt/Lecture29-IR%20Opt-part4.pdf), [IR Opt-part5](ppt/Lecture30-IR%20Opt-part5.pdf) |
| 2025-11-17 |                      流图中的循环 & 寄存器分配                       |                               [Loop](ppt/Lecture31-Loop-part1.pdf), [RegAlloc-part1](ppt/Lecture32-RegAlloc-part1.pdf)                               |
| 2024-11-19 |                         一段代码的神奇之旅                         |                                                            [一段代码的神奇之旅](ppt/一段代码的神奇之旅.pdf)                                                            |
| 2025-11-24 |                      龙芯架构介绍 & 龙芯汇编介绍                      |                                                        [LA-part1](ppt/Lecture34-LA-part1.pdf)                                                        |
| 2025-11-26 |                          栈式分配介绍                           |                                                        [LA-part2](ppt/Lecture35-LA-part2.pdf)                                                        |
| 2025-12-01 |                          指令并行与调度                          |                                                     [Backend-Opt](ppt/Lecture37-Backend-Opt.pdf)                                                     |
| 2025-12-08 |                          静态类型检查                           |                                                      [Type-Check](ppt/Lecture38-Type-Check.pdf)                                                      |                                  |
-->

## <strong>参考资料</strong>
- [第一次作业答案](hw/011163_26FA_HW1_ANSWER.pdf)
- [第二次作业答案](hw/011163_26FA_HW2_ANSWER.pdf)
- [第三次作业答案](hw/011163_26FA_HW3_ANSWER.pdf)

### <strong>教材和参考书</strong>

- <div id='textbook'></div>[1] 陈意云、张昱，编译原理（第 3 版），高等教育出版社，2014
- <div id='textbook2'></div>[2] 李诚、徐伟，现代编译器设计与实现（实验讲义版本，高等教育出版社待出版，2024）。[教材资源及实验框架](https://ustc-compiler-principles.github.io/textbook/)
- A. V. Aho, M. S. Lam, R. Sethi, and J. D. Ullman 著，赵建华等译，编译原理，机械工业出版社，2017

### <strong>其他资料</strong>

- Stanford 课程主页：<http://web.stanford.edu/class/cs143/>
- MIT 课程主页：<http://6.035.scripts.mit.edu/fa18/>
- 编译实验讲解与说明：<https://www.bilibili.com/video/BV1D7421N7c4>
 <!--
### <strong>实验概览</strong>
 - [基于面向自主指令集的编译系列实验要点讲解](docs/ppt/0.基于面向自主指令集的编译系列实验要点讲解.pdf)
 - [实验运行环境配置](ppt/1.1实验运行环境配置.pdf)
 - [实验开发环境配置](docs/ppt/1.2实验开发环境配置.pdf)
 - [实验项目调试环境配置](docs/ppt/1.3实验项目调试环境配置.pdf)
 - [实验项目版本管理](docs/ppt/1.4实验项目版本管理(git).pdf)
 - [后端环境安装](docs/ppt/1.5后端环境安装.pdf)
-->
## <strong>如何使用本文档？</strong>

### <strong>关于提示框</strong>

为了便于标识，我们在文档中提供了若干提示框。它们有着不同的形式与作用。例如：

!!! Note "一般的提示框长这样"

    里面是这样的文字。


??? Question "有的提示框默认是折叠的，需要点击才能展开"

    然后看到里面的内容。


???+ Success "有的提示框则是默认展开的"

    如果觉得碍事可以点击折叠。


!!! Example "大家可以在后续的文档中接触到它们。"

### <strong>关于搜索</strong>

你可以在右上角搜索框中输入想要查询的关键词，文档会给出对应的查询结果与跳转链接。

???+ Note "Tips"

    如果在阅读文档时发现有自己不清楚的知识点，可以先用搜索框查询其是否在先前的文档中出现过。

<!-- <hr class="hr-my" data-content="(●′∀｀●) 我是分隔线 (●′∀｀●)">


???+ Bug "评论系统"

    由于主页上的评论系统映射可能出现问题，以防万一，我们在这里进行一些补充。

    除了上面介绍的内容，本学期的实验文档我们还额外添加了评论系统。大家可以在各个界面下方找到类似的评论栏，登录自己的 GitHub 账号即可发表相应的评论。

    <strong>怎么使用？</strong>

    评论系统的输入采用 Markdown 格式。如果你之前没有用过 Markdown，可以简单地将其当做普通文本（txt）格式，直接输入文字并点击评论即可。如果你对 Markdown 语法有所了解，可以使用 **加粗**、 *斜体* 、句内的 `code block` 等特殊格式，以及相应的标题结构。

    除了留下自己的疑问，大家也可以解答其他同学的疑问。这是一个相互交流、相互合作的平台。我们鼓励合理范围内的讨论与思考~

    <strong>其他方式</strong>

    评论系统实际上是抓取了 [这个仓库](https://github.com/USTC-Compiler-2024/Compiler-Comments) 下讨论区的内容，所有的评论也会发布在这里。大家可以访问上面的仓库进行阅读。

    如果你没有或者无法登录 GitHub 账号也没关系。除了文档下方的评论系统，在课程群中大家也可以提出自己的问题，我们将统一进行解答。

    欢迎大家在评论系统里畅所欲言！ -->

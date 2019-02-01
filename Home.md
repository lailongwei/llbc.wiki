欢迎阅读**llbc 用户手册**

## 认识llbc
* [什么是llbc?](什么是llbc？)
* [获取llbc](获取llbc)
* [编译llbc](编译llbc)

## c++库
llbc使用c++语言编写, 所有上层语言都基于c++库, 库实现了llbc库大部分功能。建议要使用上层语言之时，先简单看一下[c++库](https://github.com/lailongwei/llbc/tree/master/llbc)。
c++库分为以下部分：
 
| 模块 | 介绍 |
| :--: | :--- |
| [common](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/common) | 通用模块，包含：`基础类型定义`、`平台定义`、`流支持`、`库本身配置`、`三方库统一`、`库RTTI支持`、`库错误处理系统`、... |
| [core](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/core) | 库核心模块, 包含所有库基础核心模块实现 |
| comm | ccc |

| 左对齐 | 居中  | 右对齐 |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |

> 阅读耗时: 预计5min

## 简述
以下示例展示最简单的llbc demo: `print Hello World`, 更多是让大家知道: 何初始化及清理llbc框架(llbc框架使用前要求初始化, 关闭前要求清理).

源码 - [quick_start - hello_world](https://github.com/lailongwei/llbc/tree/master/quick_start/hello_world)

## 代码及输出
```c++
// 包含llbc框架头文件, 并using
#include <llbc.h>
using namespace llbc;

int main(int argc, char *argv[])
{
    // 初始化llbc框架
    LLBC_Startup();
    // Defer清理llbc框架
    LLBC_Defer(LLBC_Cleanup());


    // Print hello world, 你也可以用std::cout/printf, 用LLBC_PrintLn省去你打\n
    LLBC_PrintLn("Hello World!");

    return 0; 
}
```

输出:

![01-hello_world-output](https://raw.githubusercontent.com/wiki/lailongwei/llbc/static/quick_start/01-hello_world-output.png)

* Print `Hello World!`

## 引入的知识点
* 如何在项目中包含llbc框架?
  * 简单`#include <llbc.h>`并`using namespace llbc`即可在项目中包含llbc框架.

* llbc框架是否需要初始化及清理? 如何初始化及清理?
  * llbc框架要求开发者显式初始化及清理;
  * 通过在`main()`函数第一行调用`LLBC_Startup()`、第二行进行`defer 调用LLBC_Cleanup()`即完成了llbc框架的初始化及清理工作.

* 如何输出`Hello World!`
  * 可通过`LLBC_PrintLn("Hello World!")`完成`Hello World!`的输出.

引入的函数简介:
* `LLBC_Startup()`: 完成框架初始化, 内部将会对框架内部所有模块、组件进行一次性初始化.
* `LLBC_Cleanup()`: 完成框架清理, 在进程退出前, 完成框架内部模块、组件的清理.
* `LLBC_PrintLn()`: 完成print line工作.

欢迎阅读**llbc**使用手册！

# 1. llbc是什么?
**llbc(Low Level Base Component)**: 一套**麻雀虽小，五脏具全**的**跨平台**、**多语言支持**的服务器开发框架。

特点:
* 跨平台: 跨五个平台：`Windows`、`Linux`、`macosx`、`iOS(理论支持，不再跟进编译跟测试)`、`Android(理论支持，不再编译跟测试)`
* 多语言支持：`c++`、`python`、`c#(部分支持)`、`lua(部分支持)`
* 简洁、高效、内聚：麻雀虽小, 但五脏具全, 简洁、高效、内聚


llbc不像[skynet](https://github.com/cloudwu/skynet)、[log4cxx](https://github.com/apache/logging-log4cxx)，在某一个领域提供一套解决方案，也不像[jsoncpp](https://github.com/open-source-parsers/jsoncpp)、[tinyxml](https://github.com/leethomason/tinyxml2)，在某一个特定技术点上，提供一个类工具库让开发者解决点状问题，llbc：
- **提供一套麻雀虽小，但五脏具全的框架**，让开发者以最小成本（学习成本、使用成本、集成成本）就能完成服务器底层搭建、功能开发
- **提供一套`app` -> `service` -> `component`范式**，让服务器功能设计及实现以最优雅的方式落地，且近乎可无限扩展的能力


llbc框架非常贴近工程实践, 使用llbc框架, 可以解决开发服务器的几个实际痛点问题:
* **解决跨平台问题**：llbc框架从设计到实现就是跨平台的，一旦使用，你将拥有完整的跨平台能力（而不是一个个`#ifdef/#endif`这样的离散代码）, 且是三个主流平台
* **多语言支持问题**：llbc库在`c++`、`python`上的支持是完整的，这意味着你可以很容易将通过llbc框架开发的组件在不同语言中共用, 当前`c#`跟`lua`支持较为薄弱，后续会不断加强
* **无数多个三方库包含引入的复杂问题**：一个服务器功能的开发，开发者往往要引入大几十个甚至上百个三方库，这些库的融合、跨平台、互操作性都有各种各样的问题，且都是各自有一套设计，导致开发者需要花无数时间去处理这些问题，连最简单的版本跟进、升级、跨平台支持这些，都是一个大问题，而如果使用llbc框架，可以让你的服务器引入的三方库控制到五个或以下，因为使用llbc后，大部分功能就已经具备，而llbc框架天然又无任何依赖且精简，真正做到了三方库使用层面的简单
* **精简、易于上手及使用**：llbc框架设计非常简洁、统一，每个方面都有足够的设计及实现考量，开发者将非常**愿意**使用llbc，也容易使用llbc，因为非常的简洁跟统一
**多引入c++特性导致的复杂问题**：llbc框架核心库使用c++编写，考虑到c++不断迭代引入的特性非常之多，而大部分其实从工程角度看没太多意义，反倒使工程代码复杂化（看代码不是看逻辑，而是在看语言复杂特性），llbc框架对每一个c++特性都持谨慎态度，以最小化使用c++特性的方式来进行框架的开发及升级，开发者应该会喜欢
* **简洁**：框架的简洁，不单指设计、代码的简洁，在以下几个方面都处处有对简洁的坚持，最终目的还是让**框架更贴近实际、易于使用、无负担**：

llbc为大多数后台开发者供了一整套：平台差异隔离(`core/os`)、聚合支持及一个服务组织范式。
* **平台差异隔离**：通过一套标准化api整体在llbc框架层将三个主流平台API差异隔离，业务一旦使用llbc，几乎不用在处理任何平台差异、编译器差异；
* **聚合支持**: 开发中用到的`高级流对象`、`Timer`、`配置读取`、`对象池`、`日志库`、`事件及事件管理`、`网络`、`多线程及Job模型`、`错误及错误处理`、`...`这些基础支持, llbc框架内部都整体进行了支持，且是一套整合的支持，而不是一个个孤立的支持，且每一个实现都极其高效、简洁；
* **服务组织范式**：通过提供一套`App` -> `Service` -> `Component`服务组织范式，让开发者可以以最大灵活度、最低成本实现、及组织融合业务逻辑的各个部分。

# 2. llbc提供了什么?
1. 跨平台能力: 天然且全面的跨平台能力
2. 高级的流对象：提供`LLBC_Stream`流对象，让工程使用中真正做到完美的序列化、反序列化
3. Timer：定时器支持，且是框架整合的方式统一提供支持
4. 配置&配置读取：`Ini`、`Properties`、`Xml`、`Json`、`...`这些配置格式读写支持，且大部分都为llbc源生实现，统一及高效
5. 平台无关的dll/so支持：提供平台无关的dll操作支持: `LLBC_Library`
6. 时间/时间跨度支持：提供标准的`LLBC_Time`、`LLBC_TimeSpan`来进行时间、时间跨度的抽象及运算
7. 真正的Variant：提供`LLBC_Variant`强大的易变对象，让业务逻辑编写更为简单、直接、快捷
8. 日志&日志库：提供标准化、高性能的日志库，让业务可灵活进行日志器定义、输出格式定义及其它所有复杂的日志操作
9. 对象池：一套极其简洁、灵活、高效的对象池实现
10. 文件/目录操作：提供标准的文件目录操作，且api设计上向`python`靠齐
11. 文字编码转换支持：通过`LLBC_Transcoder`对文字编码转换提供支持
12. 调试、诊断支持：提供`LLBC_Stopwatch`这类调试、诊断支持
13. 事件&事件管理：提供一套完整的事件系统，让业务开发中可直接使用，依托到`LLBC_Variant`，事件管理代码实现极为简洁
14. 网络：跨平台网络框架内置于llbc框架中，已适配`iocp`、`epoll`、`select`模型
15. 多线程&Task：提供一套完整线程管理支持（包括复杂的线程组），同时提供Job封装:`LLBC_Task`
16. **提供一套`App->Service->Component`范式的实现**，让业务直接做到功能解耦及组织
17. 错误&错误处理：真正做到将：操作系统api、c库、gai库、socket库、...等等这些不同api库的状态码进行统一，让业务无需关注这些错误细节
18. 其它支持：MD5、Base64、 ...

# 3. 我能用llbc做什么?
`Talk is cheap. Show me the code. --Linus Torvalds`
让我们直接开门见山，开撸吧。

## 3.1 Quick Demo 1: Hello World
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

代码解释:
* 简单通过`llbc.h`头文件包含就能使用llbc，不需要再有任何其它头文件包含及设置要求
* llbc框架要求开发者在`main()`函数中初始化，同时离开`main()`时清理：
  * `LLBC_Startup()`完成框架初始化
  * `LLBC_Cleanup()`完成框架清理

代码完成的功能：
* 输出了一行`Hello World!`

## 3.2 Quick Demo 2: 流&流操作
```c++
#include <llbc.h>
using namespace llbc;

// 定义将要进行序列化/反序列化的数据结构, 无需要求继承某个基类
struct PlayerData
{
    uint64 playerId;
    std::string playerName;

    int level;
    PlayerSex sex;
    // ... ...

    // 定义序列化方法: Serialize/serialize/ser 都可以, 你开心就好
    void Serialize(LLBC_Stream &stream) const
    {
        stream << playerId
               << playerName
               << level
               << sex
               << ...; 
    }

    // 定义反序列化方法: Deserialize/deserialize/deser 都可以, 你开心就好
    bool Deserialize(LLBC_Stream &stream) const
    {
        stream >> playerId
               >> playerName
               >> level
               >> sex
               >> ...;
        return true;
    }
};

// main函数
int main(int argc, char *argv[])
{
    LLBC_Startup();
    LLBC_Defer(LLBC_Cleanup());


    // 定义一个流对象
    LLBC_Stream stream;

    // 定义将要序列化的数据对象:
    int i32Data;
    uint32 ui32Data;
    double doubleData;
    std::string strData;
    std::vector<std::list<std::map<int, std::string>>> complexData;
    PlayerData playerData;

    // 对数据对象进行必要的赋值
    // ... ...

    // 序列化
    stream << i32Data
           << ui32Data
           << doubleData
           << strData
           << complexData // 重点: 任何可序列化数据类型的无限组合, LLBC_Stream都可完成序列化
           << playerData; // 重点: LLBC_Stream会通过方法探测机制找到PlayerData::Serialize并调用

    // 反序列化
    stream >> i32Data
           >> ui32Data
           >> doubleData
           >> strData
           >> complexData // 重点: 任何可序列化数据类型的无限组合, LLBC_Stream都可完成序列化
           >> playerData; // 重点: LLBC_Stream会通过方法探测机制找到PlayerData::Deserialize并调用

    return 0;
}
```

代码解释:
* 通过定义`PlayerData`完成自定义数据结构定义, 以进行序列化、反序列化测试
* 在`PlayerData`中定义序列化、反序列化函数, 函数名可选，开发者根据喜好实现一个即可
* 在`main()`中进行简单数据类型到复杂数据类型的序列化、反序列化，其中突出展示了复杂数据类型及自定义数据类型的操作

代码完成的功能：
* 完成了简单数据类型、复杂的stl容器组合类型、自定义数据类型的序列化、反序列化

<待补充>
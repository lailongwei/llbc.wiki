
这里将以最简单、直接方式展示llbc框架中的核心、高频功能。

`Talk is cheap. Show me the code. --Linus Torvalds`

让我们直接开门见山，开撸吧。

# 1. Hello World
以下示例展示最简单的llbc demo: `print Hello World`, 更多是告知大家如何初始化及清理llbc框架(llbc框架使用前要求初始化, 关闭前要求清理)。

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
* 简单通过`llbc.h`头文件包含就能使用llbc，不需要再包含其它头文件及设置参数
* llbc框架要求开发者：在`main()`函数中初始化，同时离开`main()`时清理：
  * `LLBC_Startup()`完成框架初始化
  * `LLBC_Cleanup()`完成框架清理

代码完成的功能：
* 输出了一行`Hello World!`

# 2. 流&流操作 - LLBC_Stream
在llbc中，流&流操作通过`LLBC_Stream`完成，`LLBC_Stream`非常强大且简单易用，以下示例以最首要方式展示如何用`LLBC_Stream`进行流操作.

```c++
#include <llbc.h>
using namespace llbc;

// 定义将要进行序列化/反序列化的数据结构, 无需继承某个基类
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

    // 定义将要序列化的数据对象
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
           >> complexData // 重点: 任何可序列化数据类型的无限组合, LLBC_Stream都可完成反序列化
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


# 3 App及Timer - LLBC_App & LLBC_Timer
所有项目在写代码时，都会遇到第一个问题: **我要如何设计并定义我的`App`/`Server`对象，以整体管理服务器进程**, llbc提供了强大且简洁的App对象: `LLBC_App`， 开发者只需要继承它并实现`OnStart`、`OnStop`方法即可获得所有App管理相关的功能支持, 包括:
* 信号及信号处理, 如关服相关信号
* App配置管理及强大的Reload支持(直接完成App->Service->Compoenent)联动
* Crash捕获及处理, llbc App内置了强大的Crash捕获及处理
* 其它所有App相关的工作

我们所需要做的就只有：继承`LLBC_App`并实现相关事件接口即可。

以下代码展示了`LLBC_App`及`LLBC_Timer`功能：
```c++
#include <llbc.h>
using namespace llbc;

// 定义一个服务器对象, 继承LLBC_App即可, 它将托管你的主线程
// App对象将进行:
// - 信号处理工作: 如reload/stop信号处理
// - crash处理工作: crash捕获及处理, 包括框架及业务的安全退出支持
// - app级别配置读取工作: 框架强大的地方, 服务器/app 配置将被llbc框架加载并可直接使用
// - 其它所有app层相关的工作, 你甚至可以扩展它
class MyServer : public LLBC_App
{
public:
    int OnStart(int argc, char *argv[], bool &finished) override
    {
        // 定义timetout handler: 定时打印日志
        _timer.SetTimeoutHandler([&](LLBC_Timer *timer) {
            // 任何时候, 都可通过LLBC_App::ThisApp()获取到进程唯一的App对象
            LLBC_PrintLn("%s: Timer timeout, app ptr:%p",
                         LLBC_Time::Now().ToString().c_str(), LLBC_App::ThisApp<MyServer>());
        });

        // Schedule timer: 第一次1秒超时, 后面5秒超时(第二个参数不填写将使用第一个超时参数)
        _timer.Schedule(LLBC_TimeSpan::oneSec, LLBC_TimeSpan::oneSec * 5);

        // Log: app start
        LLBC_PrintLn("App start...");

        // 告诉app: 启动成功
        return LLBC_OK;
    }

    void OnStop(bool &finished) override
    {
        // Log: app stop
        LLBC_PrintLn("App stop...");

        // Cancel timer
        _timer.Cancel();
    }

private:
    // 定义一个timer
    LLBC_Timer _timer;
};

int main(int argc, char *argv[])
{
    // 定义MyServer实例并启动即可, LLBC_Startup/LLBC_Cleanup不需要再显式调用, LLBC_App将为你处理一切
    // 通过Ctrl+C可结束进程
    return MyServer().Start(argc, argv); 
}

// 程序输出:
// App start...
// 2024-11-27 21:45:15.987908: Timer timeout
// 2024-11-27 21:45:16.988402: Timer timeout
// 2024-11-27 21:45:21.990206: Timer timeout
// App stop...
```

代码解释:
* 通过定义`MyServer`类完成进程顶层类: App类 的定义，继承LLBC_App
* 通过重写`OnStart()`方法来实现服务器启动时要做的代码的编写，在示例代码中启动了一个5秒一次的timer
* 通过重写`OnStop()`方法来实现服务器关闭时要做的代码的编写
* 在`main()`函数中，不再需要`LLBC_Startup()/LLBC_Cleanup()`调用，简单定义一个`MyServer`对象并启动即可

代码完成的功能:
* 完成了App类对主线程的完整托管及Timer功能的实现

# 4. 时间&时间跨度 - LLBC_Time & LLBC_TimeSpan
服务器功能开发中，不可避免的跟时间打交道，借鉴c#的一些api设计, llbc提供了两个核心时间相关类，让开发者摆脱时间计划复杂问题的困扰：
* `LLBC_Time`: 时间对象，描述一个绝对时间
* `LLBC_TimeSpan`: 描述一个时间跨度对象, 如: 当前时间离下一次重置时间间隔是多少?

## 4.1 LLBC_Time
LLBC_Time为世间时间的一个表示, 通过LLBC_Time对象, 可以对世界时间进行各种访问及复杂的计算.
 Note: `LLBC_Time`为`immutable`对象, 一旦创建, 不可修改，这也意味着，你不需要对你的变量加`const`修饰。

### 4.1.1 获取当前时间、时间戳
如果需要获取当前时间戳而不是时间对象(有些需求需要满足性能需求, 毕竟创建`LLBC_Time`有额外性能开销), 有以下方式获取:
* 获取秒为单位的`timestamp`:
  - [建议]`time_t LLBC_Time::NowTimestampInSecs()`: 通过`LLBC_Time`的静态方法获得
  - [不建议]`time_t time(nullptr)`: 使用操作系统api`time()`获得
* 获取毫秒为单位的`timestamp`:
  - [建议]`sint64 LLBC_Time::NowTimestampInMillis()`: 通过`LLBC_Time`的静态方法获得
  - [不建议]`sint64 LLBC_GetMilliSeconds()`: 通过llbc的os抽象层函数直接获得, 不建议, 未来可能不再对外暴露
  - [更不建议]`gettimeofday()`: 通过操作系统api获得, 不建议, 需要进行复杂的换算才能得到milli-seconds
* 获取微妙为单位的`timestamp`:
  - [建议]`sint64 LLBC_Time::NowTimestampInMicros()`: 通过`LLBC_Time`的静态方法获得
  - [不建议]`sint64 LLBC_GetMicroSeconds()`: 通过llbc的os抽象层函数直接获得, 不建议, 未来可能不再对外暴露
  - [更不建议]`gettimeofday()`: 通过操作系统api获得, 不建议, 需要进行复杂的换算才能得到micro-seconds

在大部分情况下，并不需要极致的性能，为确保可读性及代码简洁，建议：**大部分情况下，都使用`LLBC_Time`对象来操作时间！**, 以下是用`LLBC_Time`获取当前时间及各单位粒度时间戳的示例代码:
```c++
// 获取当前时间
LLBC_Time now = LLBC_Time::Now();

// 得到各粒度的时间戳:
std::cout <<"now: " <<now.ToString() <<std::endl;
std::cout <<"now timestamp(in seconds): " <<now.GetTimestampInSecs() <<std::endl;
std::cout <<"now timestamp(in milli-seconds): " <<now.GetTimestampInMillis() <<std::endl;
std::cout <<"now timestamp(in micro-seconds): " <<now.GetTimestampInMicros() <<std::endl;
```

### 4.1.2 以各种方式构建你的时间对象
`LLBC_Time`除了通过`Now()`构建一个当前时间对象外，还支持其它各种格式的时间对象构建，这里构建方法均为`static`：
* 从各不同精度的`timestamp`构建`LLBC_Time`:
  - `static LLBC_Time LLBC_Time::FromSeconds(time_t)`: 通过seconds精度的`timestamp`构建`LLBC_Time`
  - `static LLBC_Time LLBC_Time::FromMillis(sint64)`: 通过milli-seconds精度的`timestamp`构建`LLBC_Time`
  - `static LLBC_Time LLBC_Time::FromMicros(sint64)`: 通过micro-seconds精度的`timestamp`构建`LLBC_Time`
* 从`struct timespec`构建`LLBC_Time`:
  - `static LLBC_Time LLBC_Time::FromTimeSpec(const timespec &)`
  - *Tips: `struct timespec`为second + nano_second组成的时间戳数据结构*
* 从`struct timeval`构建`LLBC_Time`:
  - `static LLBC_Time LLBC_Time::FromTimeVal(const timeval &)`
  - *Tips: `struct timeval`为second + micro_second缓存的时间戳数据结构*
* 从时间字符串构建`LLBC_Time`(如*2024-12-10 10:00:00*):
  - `static LLBC_Time LLBC_Time::FromTimeStr(timeStr)`
  - *Tips: 时间字符串解析性能在llbc上作了极致优化, 可放心使用, 包括参数适配及解析实现*
* 从`struct tm`构建`LLBC_Time`:
  - `static LLBC_Time LLBC_Time::FromTimeStruct(const tm &)`
* 从时间各部分分量构建`LLBC_Time`:
  - `static LLBC_Time LLBC_Time::FromTimeParts(int year, int month, int day, ...)`: 你可以通过各部分分量直接构建时间，会比通过`struct tm`结构构建来得简单

通过以上近乎所有方式都支持的一系列构建函数`FromXXX()`，你可以很轻松构建出一个时间对象，而不必再每次遇到时间对象构建、转换时，都要查阅一堆文档及思考，特别在编写跨平台代码时。

## 4.3 综合示例
以下代码展示了`LLBC_Time`、`LLBC_TimeSpan`其中一部分功能:
```c++
#include <llbc.h>
using namespace llbc;

int main(int argc, char *argv[])
{
    // 初始化llbc
    LLBC_Startup();
    LLBC_Defer(LLBC_Cleanup());

    // 示例1: 获取当前时间(时间对象的时间精度:us)
    LLBC_Time now = LLBC_Time::Now();
    std::cout <<"Now: " <<now.ToString() <<std::endl;

    // 示例2: 从字符串时间转换回时间对象
    LLBC_Time timeFromStr = LLBC_Time::FromTimeStr("2024-10-01 10:01:00");
    std::cout <<"Construct from time str:" <<timeFromStr.ToString() <<std::endl;

    // 示例3: 从各部分时间分量转换回时间对象
    LLBC_Time timeFromParts = LLBC_Time::FromTimeParts(2024, 10, 1, 10, 1, 0);
    std::cout <<"Construct from time parts:" <<timeFromParts.ToString() <<std::endl;

    // 示例4: 得到5天后的时间
    LLBC_Time fiveDaysLaterTime = LLBC_Time::Now() + LLBC_TimeSpan::oneDay * 5;
    std::cout <<"Five days later time:" <<fiveDaysLaterTime <<std::endl;

    // 示例5: 得到离最近的8:00:00的时间间隔
    // - 如当前天内时间在9:00:00, 将返回23 hours
    // - 如当前天内时间在7:00:00, 将返回 1 hours
    // Note: GetIntervalToTimeOfXXX()可获得指定周期内时刻的间隔
    LLBC_TimeSpan spanTime = LLBC_Time::Now().GetIntervalToTimeOfDay(LLBC_TimeSpan::oneHour * 8);
    std::cout <<"Interval to time of day[8:00:00]:" <<spanTime.ToString() <<std::endl;

    // 示例6: 得到两个时间点是否跨越了天内8点
    // Note: IsCrossedXXX()可确认两个时刻间是否跨越了周期内的某个时间点
    LLBC_Time time1 = LLBC_Time::FromTimeStr("2024-10-01 7:00:00");
    LLBC_Time time2 = LLBC_Time::FromTimeStr("2024-10-01 9:00:00");
    std::cout <<"IsCrossed time of day[8:00:00]:" <<LLBC_Time::IsCrossedDay(time1, time2, LLBC_TimeSpan::oneHour * 8);

    // 示例7: 计算两个时间的偏差
    spanTime = time2 - time1;
    std::cout <<"time2 - time1:" <<spanTime.ToString() <<std::endl;

    // 示例8: 得到下周的今天
    LLBC_Time nextWeekNow = LLBC_Time::Now() + LLBC_TimeSpan::oneWeek;
    std::cout <<"Next week now:" <<nextWeekNow.ToString() <<std::endl;

    return 0;   
}
```

以上代码输出(参考):
```
Now: 2024-12-10 22:14:57.943330
Construct from time str:2024-10-01 10:01:00.000000
Construct from time parts:2024-10-01 10:01:00.000000
Five days later time:2024-12-15 22:14:57.943330
Interval to time of day[8:00:00]:09:45:02.056670
IsCrossed time of day[8:00:00]:1
time2 - time1:02:00:00.000000
Next week now:2024-12-17 22:14:57.943330
```

<待补充>
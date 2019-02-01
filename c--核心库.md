## 简介

llbc使用c++语言编写, 所有上层语言都基于c++核心库, 库实现了llbc库大部分功能。建议要使用上层语言之时，先简单看一下[c++核心库](https://github.com/lailongwei/llbc/tree/master/llbc)。

llbc核心库希望大家以一种Application<-Service(s)<-Facades(s)方式去设计编写自己的服务器（应用程序）。
* Application：应用程序对象，一个进程只有一个，管理所有Service(s)。
* Service(s)：服务对象，一个服务实现一个功能逻辑，属于Application。
* Facade(s)：门面对象，一个服务中的功能具体拆分为一个个Facade实现，各门面通过服务交互，属于Service。

## 库各模块介绍
c++库分为以下部分：

| 模块 | 介绍 |
| :--: | :--- |
| [common](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/common) | 通用模块，包含：`基础类型定义`、`平台定义`、`流支持`、`库本身配置`、`三方库统一`、`库RTTI支持`、`库错误处理系统`、... |
| [core](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/core) | 核心模块, 包含所有库基础核心模块实现，如：`多线程`、`日志系统`、`时间处理`、`定时器`、`事件`、... |
| [objbase](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/objbase) | 一套基于object-c的面向对象抽象框架，支持releasepool, releasepool stack及c++对象gc |
| [comm](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/comm) | 通信模块，包含一套完整的基于Service/Facade的框架实现，完成对common模块及core模块的抽象整合 |
| [application](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/application) | 应用程序模块，将一个使用llbc框架编写的程序抽象为一个LLBC_Application对象，同时也是对common、core、objbase及comm模块的抽象整合 |
| [testcase](https://github.com/lailongwei/llbc/tree/master/llbc/include/llbc/testcase) | 一个简易的测试框架实现 |

## 示例程序：

### Hello World示例：

```c++
#include "llbc.h"
using namespace llbc;

int main(int argc, char *argv[])
{
    LLBC_Startup(); // 启动llbc框架

    LLBC_PrintLine("Hello World!"); // 打印Hello world

    LLBC_Cleanup(); // 销毁llbc框架

    return 0;
}
```

### Service示例：
```c++
#include "llbc.h"
using namespace llbc;

int main(int argc, char *argv[])
{
    LLBC_Startup(); // 启动llbc框架

    LLBC_IService *svc = LLBC_IService::Create(LLBC_IService::Normal, "testSvc"); // 创建一个Service
    int sessionId = service->Listen("127.0.0.1", 10086); // 在本机10086端口监听
    
    service->Start(); // 启动Service

    LLBC_PrintLine("Press any key to exit...");
    getchar();

    delete service; // 删除Service

    LLBC_Cleanup(); // 销毁llbc框架

    return 0;
}
```



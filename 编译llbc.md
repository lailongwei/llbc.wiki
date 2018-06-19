得益于[premake](https://github.com/premake/premake-core)工具，llbc的跨平台编译及同平台不同工具链版本的编译变得非常简单，在此强烈推荐使用[premake](https://github.com/premake/premake-core)工具去构建你的项目编译工具链，会比cmake之类的工具更简单，更易学习上手使用。

llbc当前主要支持的平台为`windows`，`linux`，`macosx`。

## 初始化仓库
在编译前，先将llbc clone到本地，请在shell(非windows平台)中或者Git Bash(windows平台)中执行下面的bash代码：
```bash
# clone仓库到本地
git clone https://github.com/lailongwei/llbc.git
# 初始化submodules
cd llbc && git submodule update --init --recursive
```

## 项目简述
**llbc：** c++核心库所有库都依赖此库。  
**testsuite：** 核心库测试套件。  
**pyllbc：** python语言包装库，当前支持2.7.xx版本python。  
**lullbc_luaexec：** lua解释器。  
**lullbc_lualib：** lua动态库项目。  
**lullbc：** lua语言包装库，对应的lua版本为5.3.4，如果需要调整lua版本，请检出对应版本的lua submodule。  
**csllbc_native：** c#语言包装库对应的c++接口库。  
**csllbc：** c#语言包装库。  
**csllbc_testsuite：** c#语言包装库对应的测试套件。  

## Windows
1. 生成sln文件：进入库目录，并双击`WinPreBuild.bat`，会显示如下选择界面，提示你选择一个合适的visual studio版本，生成对应的sln文件：
![vs版本选择](https://github.com/lailongwei/llbc/blob/master/static/wiki_res/img/windows_prebuild_screenshot.png)  
2. 输入一个你本机已经安装的vs版本并Enter，这里我们输入`vs2013`，在输入并且<Enter>后，脚本会自动打开windows文件系统浏览器：  
3. 选择llbc_vs2013.sln双击打开  
![sln及projects目录截图](https://github.com/lailongwei/llbc/blob/master/static/wiki_res/img/llbc_win_build_dir_screenshot.png)  
4. 选择你要的语言对应的库编译，或者所有projects一起编译：  
![projects列表](https://github.com/lailongwei/llbc/blob/master/static/wiki_res/img/llbc_win_vs_projectlist_screenshot.png)  
5. 在output/vs2013/release32中提取编译出来的lib文件  


### Tips: 
**32位、64位及debug，release说明：**  
> llbc支持32位及64位的版本编译，同时也支持debug/release版本的编译，默认生成的项目配置为release 32配置，即编译出来的libs为32位的release版本，如果需要修改请在配置管理器里面修改即可（vs有一个问题是选择了解决方案配置后，还需要选择对应的解决方案平台，请确保你的解决方案配置选择跟平台是对应的）  
![配置管理器](https://github.com/lailongwei/llbc/blob/master/static/wiki_res/img/llbc_win_configuration_choice_screenshot.png)

### !!!windows问题集!!!：
**python包装库在使用时，提示无法import**：  
这个问题原因是llbc在链接是是动态链接msvc库的，所以会出现此问题，可以将`msvcr1x0.dll`及`msvcp1x0.dll`copy到你的python根目录即可，这里需要注意你的python是32位还是64位，不要copy错msvc库，使用objdump工具可以查看dll是32位还是64位。如果你嫌麻烦，可以安装对应版本的vs运行时库。
 ![llbc在python中提示导入错误](https://github.com/lailongwei/llbc/blob/master/static/wiki_res/img/pyllbc_import_problem_screenshot.png)

**llbc相关project编译时提示所有包含头文件无法找到**：  
这个问题是你的解决方案选择跟平台不对应，如选择了`debug32`但平台选择的却是`x64`，这个配置根本没有任何实际的配置存在，所以纠正平台选择或者解决方案选择就行。

## Linux/Mac
linux/mac编译比较简单，在clone了llbc项目及init了submodules后，直接make你要的语言库即可，如我要c++核心库：`make core_lib`，下面贴出对应语言对应的make arguments:  
> core_lib：c++核心库  
> py_wrap：python包装库  
> cs_wrap：c#包装库  
> lu_wrap：lua包装库  
> test：编译核心库测试套件testsuite  
> ...：更多指令说明请直接`make help`  

在编译出来后，同样在output/gmake/release64中提取lib文件即可，或者你也可以`make install`完成安装（请先看`make help`帮助）。

### Tips: 
**32位、64位及debug，release说明：**  
在mac及linux下默认的编译设置为release64，即release 64位版本，如果要指定编译设定，请在make的时候，传config参数，如我要编译一个llbc c++核心库的debug64版本，使用`make config=debug64 core_lib`即可编译，以下为config可以的值：  
> `config=debug64`：debug 64位版本库  
> `config=release64`：release 64位版本库  
> `config=debug32`：debug 32位版本库  
> `config=release32`：release 32位版本库  
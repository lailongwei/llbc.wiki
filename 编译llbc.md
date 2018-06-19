得益于[premake](https://github.com/premake/premake-core)工具，llbc的跨平台编译及同平台不同工具链版本的编译变得非常简单，在此强烈推荐使用[premake](https://github.com/premake/premake-core)工具去构建你的项目编译工具链，会比cmake之类的工具更简单，更易学习上手使用。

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

## Windows平台
Windows平台编译非常简单，生成对应版本的visual studio项目sln文件，然后打开选择项目及编译平台编译即可，步骤如下：
1. 双击`WinPreBuild.bat`，输入`vs2005`、`vs2008`、...`vs2015`，然后Enter，脚本工具将会生成对应版本sln文件，并打开解决方案目录；
2. 找到`llbc_vsxxxx.sln`，双击打开，选择你要编译的项目，右击属性(Properties)-》配置管理器(Configuration Manager)-》选择配置(debug32/release32/debug64/release64)-》选择平台(x86/x64)-》确定；
3. 编译项目，并从output/vsxxxx/中提取最终动态库或者可执行程序。
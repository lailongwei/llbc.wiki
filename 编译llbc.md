得益于[premake](https://github.com/premake/premake-core)工具，llbc的跨平台编译及同平台不同工具链版本的编译变得非常简单，在此强烈推荐使用[premake](https://github.com/premake/premake-core)工具去构建你的项目编译工具链，会比cmake之类的工具更简单，更易学习上手使用。

## 初始化仓库
在编译前，先将llbc clone到本地，请在shell(非windows平台)中或者Git Bash(windows平台)中执行下面的bash代码：
```bash
# clone仓库到本地
git clone https://github.com/lailongwei/llbc.git
# 初始化submodules
cd llbc && git submodule update --init --recursive
```

## Windows平台

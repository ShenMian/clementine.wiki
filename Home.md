# 主页

一个简单的游戏引擎实现.

## 特点
- 简单: 代码量少, 复杂度低, 有利于直接阅读源码.
- 多平台: 支持 Windows 和 Linux (macOS 的 Apple Clang 暂不支持所所使用的 C++20 标准内容).

## 文档
- [API 参考](https://shenmian.github.io/Clementine/): 由 Doxygen 生成的 API 参考手册, 可用于快速查询各类的用法. 该文档目前仅提供中文版.

## 编译

### CMake
1. (可选) 运行 `./Scripts/cmake_install_deps` 安装所依赖的第三方.
2. 运行 `./Scripts/cmake_build` 构建项目.

### Premake
1. 运行 `./Scripts/gen_[action]` 来生成指定构建系统的文件. 其中 `action` 可能的[值](https://github.com/premake/premake-core/wiki/Using-Premake#using-premake-to-generate-project-files).
2. 根据选择的构建系统进行构建.

## 联系
- [Telegram 群组](https://t.me/clementine_chat)
- [Github Discussions](https://github.com/ShenMian/Clementine/discussions)

## 翻译
翻译工作将在 [Crowdin](https://crowdin.com/project/clementine) 上进行.  
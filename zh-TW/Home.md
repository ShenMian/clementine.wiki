一個簡單的遊戲引擎實現.

## 特點
- 簡單: 代碼量少, 復雜度低, 有利於直接閱讀源碼.
- 多平臺: 支持 Windows 和 Linux (macOS 的 Apple Clang 暫不支持所所使用的 C++20 標準內容).

## 文檔
- [API 參考](https://shenmian.github.io/Clementine/): 由 Doxygen 生成的 API 參考手冊, 可用於快速查詢各類的用法. 該文檔目前僅提供中文版.

## 編譯

### CMake
1. (可選) 運行 `./Scripts/cmake_install_deps` 安裝所依賴的第三方.
2. 運行 `./Scripts/cmake_build` 構建項目.

### Premake
1. 運行 `./Scripts/gen_[action]` 來生成指定構建系統的文件. 其中 `action` 可能的[值](https://github.com/premake/premake-core/wiki/Using-Premake#using-premake-to-generate-project-files).
2. 根據選擇的構建系統進行構建.

## 聯系
- [Telegram 群組](https://t.me/clementine_chat)
- [Github Discussions](https://github.com/ShenMian/Clementine/discussions)

## 翻譯
翻譯工作將在 [Crowdin](https://crowdin.com/project/clementine) 上進行.  
# 翻译 · Doubao Translate

一个 Windows 桌面截图翻译小工具：**拖框截屏 → 本地 OCR → 整句翻译 → 玻璃卡片上下对照**。常驻一个托盘图标，两个全局热键，没有窗口、没有广告、没有账号。

**制作人：豆包（使用豆包做的）。** 这个程序的每一行代码、安装包、图标，都是豆包 AI 助手按需求逐条实现并实测出来的，没有套壳任何现成翻译软件。

## 下载（GitHub Releases）

| 版本 | 文件 | 大小 | 下载 |
| --- | --- | --- | --- |
| **v1.0.1**（当前 · 安装程序新增桌面快捷方式选项） | 安装程序 `translate-setup-1.0.1.exe` | 48.6 MB | https://github.com/jiuweisangshen/Doubao-Translate/releases/latest/download/translate-setup-1.0.1.exe |
| | 绿色单文件 `translate-1.0.1.exe` | 38.9 MB | https://github.com/jiuweisangshen/Doubao-Translate/releases/latest/download/translate-1.0.1.exe |
| v1.0.0（历史） | `translate-setup-1.0.0.exe` / `translate-1.0.0.exe` | 48.6 / 38.9 MB | https://github.com/jiuweisangshen/Doubao-Translate/releases/tag/v1.0.0 |

> SHA-256（v1.0.1，与附件完全一致）
> 安装程序 `8410611BC4715804AA84D4C2AA3D67CDDBABBFB48506BE8C60484A738A7EACF9`（51,004,833 字节）
> 单文件 `78E2A9EFC6F19649E2F480B7C2BFD75BC6643EC27658A2FF2361A894ED48D959`（40,837,157 字节）

---

## 一、先说"这个问题"：为什么很多截图翻译翻得不像话

这个程序的起点是两个具体的抱怨，作者的原话是：

> "我要翻译的内容，翻译以后有的时候还不完整"
> "不要做得跟谷歌翻译一样…… 就是叫什么'雷石东翻译法'"

### 1. "雷石东翻译法"是什么

Minecraft 早年社区有一批用机翻刷出来的中文词条，其中 `Redstone Repeater`（红石中继器）被**逐词直译**成 **"雷石东直放站"**——`Redstone` 音译成"雷石东"、`Repeater` 译成"直放站"，合起来谁也看不懂。这个词后来就成了**逐词硬译**的代名词。

逐词硬译的典型症状：

- 一句完整的话被切成词，每个词各译各的，语序和语气全丢；
- 专有名词、型号、代码标识符被硬翻（`Redstone Repeater` → `雷石东直放站`、`Apple ID` → `苹果编号`）；
- 断行被当成句末，一句话被拆成两句，译文前后不接；
- 人称、时态、被动语态在拼接处直接消失。

### 2. 这个程序怎么避开逐词硬译

它**不做词表替换**，做的是整句神经翻译：

| 做法 | 说明 |
| --- | --- |
| 版面合并成段 | OCR 只给出"行 + 坐标"。按坐标把相邻行拼回段落（水平重叠超过较短线长的 35%、行距在 0.85 倍行高内即视为同一段），中文接缝不加空格、西文加空格，再整段送译 |
| 整段一次提交 | 一次请求把所有段落一起交给引擎（段落用换行分隔），引擎能看到完整句子上下文，而不是每行当独立句子硬译 |
| 行数校验 + 退化补译 | 返回行数对不上就退化为逐段单发，缺哪段补哪段，不会"少翻一段就当完成" |
| 多引擎交叉识别 | 同一块区域同时喂给本机所有可用 OCR 引擎（默认中文、英文两个），按字符类型打分取最可信的那份，减少掉字与中英混识 |
| 专有名词不乱翻 | 自定义（OpenAI 兼容）通道在系统提示里明确要求：人名、产品名、单位、代码标识符原样保留，整句意译；Bing / MyMemory 通道靠接口自身的整句神经模型，程序不做词表替换 |
| 译后校验与回退 | 空译文、接口异常判失败，按 Bing → MyMemory → 自定义依次回退重试；只有拿到非空结果才上卡片 |

所以出来的句子是通顺的中文，不会出现"雷石东"这类硬拼出来的词。

### 3. 另一个抱怨：为什么"翻译不完整"

三个真实来源，都已定位并修掉或明确标注：

1. **OCR 语言包限制（硬限制，已标注）**：截图识别用 Windows 自带 OCR，能识别哪些语言取决于本机装了哪些 OCR 语言包。默认中文版 Windows 通常只有 `en-US` 与 `zh-Hans-CN`，即**截图翻译"源语言"实际只有中英文**；日、韩、俄、法、德、西、葡、意需到 `设置 → 时间和语言 → 语言和区域 → 语言选项 → 可选语言功能` 里装对应"光学字符识别"包。卡片会直接写明本机缺少该语言识别包。
2. **小字掉字（识别质量）**：细体、低对比度、倾斜、被压缩过的字会掉字；把原页面放大 20%–50% 再框，准确率明显提高。
3. **卡片把译文截断（曾经的 bug，已修）**：早期卡片高度"跟着截图尺寸走"，截图只一小块，卡片就给译文留同样一小块高度，长译文被裁且无滚动条，看着像"没翻完"。现规则：卡片高度 = 原文高度 + 译文实测高度，超长时截到舒适高度并带滚轮翻页与"已到第几段"提示，且始终 clamp 在屏内。

> 补充：**文本互译窗口不受 OCR 语言包限制**，它走在线接口（Bing `auto-detect`），日、韩、俄、法、德、西、葡、意都能翻；能**识别**多少种取决于本机 OCR 包，能**翻译**多少种取决于接口。程序自己的粗略语种判断只区分中/英/日/韩/俄（按假名、谚文、西里尔字母、汉字比例），法德西葡意先按"英文"处理，再交接口自动检测兜底，卡片顶部标签显示接口返回的真实语种。

---

## 二、功能

- **截图翻译（Ctrl + Alt + T）**：屏幕定格，拖框，松手即译。卡片上半是"原文"（框住那块屏幕原样显示），下半是"译文"，**上下对照**，不是右上角切原文/译文。Enter 整屏、Esc 取消。
- **文本互译（Ctrl + Alt + F）**：打字或粘贴，停手 0.6 秒自动翻，Ctrl+Enter 立即翻。**中 → 英、英 → 中**，以及日、韩、俄、法、德、西、葡、意。
- **开机自启**：默认开启，托盘右键可勾选/取消，只写一行 `HKCU\...\Run`，不需管理员权限。
- **截图绝不落盘**：抓屏 → 识别 → 翻译 → 显示全在内存完成，**不写任何图片文件**，不留历史，卡片关掉即消失。只有识别出的**文字**会发到翻译接口，图像本身不离开本机。
- **完全不占 C 盘**：安装程序自动挑 D/E/F/G 里剩余空间最大的盘；临时目录重定向到安装目录下 `.tmp`；源码版连 `TEMP` 都改到程序目录。
- **低占用**：无本地模型、无后台索引、无自动更新。空闲约 75–80 MB，翻译瞬间 130–150 MB。
- **玻璃卡片 UI**：磨砂悬浮卡片、可拖动、复制按钮、Esc 关闭，125%/150% 缩放下不会跑出屏幕。

## 三、安装（安装包版）

1. 下载 `translate-setup-1.0.1.exe`，双击运行（免管理员权限，全部写入 HKCU）。首次运行可能被 SmartScreen 拦一下：点"更多信息 → 仍要运行"。
2. 默认安装位置：D/E/F/G 中剩余空间 > 1 GB 的盘下建 `翻译` 文件夹；都不满足才退到 `%LOCALAPPDATA%\翻译`。可手动改目录。
3. 四个勾选项：**开始菜单快捷方式** / **桌面快捷方式** / **开机自启** / **装完立即运行**（默认全勾）。
4. 卸载：开始菜单「翻译」右键卸载，或 `设置 → 应用 → 已安装的应用 → 翻译 → 卸载`（UninstallString 为 `"<安装目录>\翻译.exe" --uninstall`），或直接 `翻译.exe --uninstall`（加 `--silent` 无提示）。会清自启项、开始菜单与桌面快捷方式、"应用和功能"条目，先关掉还开着的实例，再延时把整个安装目录删干净。

不想安装也行：直接跑 `translate-1.0.1.exe`（绿色单文件），配置与临时文件落在 exe 同目录，同样不碰 C 盘。

命令行（便于自动化测试）：

```bat
翻译安装程序.exe --silent --dir="F:\翻译" [--no-shortcut] [--no-desktop] [--no-autostart] [--launch]
翻译安装程序.exe --uninstall
翻译.exe --uninstall [--silent]
```

## 四、从源码跑

```powershell
pip install PySide6 requests pillow winrt-runtime winrt-Windows.Media.Ocr winrt-Windows.Graphics.Imaging ^
            winrt-Windows.Storage.Streams winrt-Windows.Globalization winrt-Windows.Foundation
& ".\runtime\Scripts\pythonw.exe" ".\翻译.pyw"
```

程序会：把 `TEMP/TMP` 重定向到程序目录下 `.tmp`；声明 per-monitor DPI 感知（`SetProcessDpiAwarenessContext(-4)`）；单实例运行，第二次双击直接触发一次截图翻译。

## 五、目录结构

```
翻译/
├─ 翻译.pyw               入口：DPI 声明、TEMP 重定向、单实例、--uninstall 拦截
├─ 启动翻译.vbs          无窗口启动（源码版）
├─ 使用说明.txt          给用户的说明书
├─ app/
│  ├─ config.py         配置读写、程序目录（frozen/源码两种路径）
│  ├─ win32util.py      全局热键、开机自启、窗口置顶等 Win32 封装
│  ├─ ocr.py            Windows.Media.Ocr 识别、多引擎交叉、语言包探测
│  ├─ translator.py     整句翻译、段落合并、多通道回退、OpenAI 兼容自定义接口
│  ├─ theme.py          玻璃卡片配色与样式
│  ├─ ui_overlay.py     截图遮罩（框选/整屏/取消）
│  ├─ ui_result.py      结果卡片（上下对照、clamp 到屏幕、滚轮翻页）
│  ├─ ui_text.py        文本互译窗口
│  ├─ main.py           托盘、菜单、热键分发、GC 回收
│  └─ uninstall.py      卸载（注册表 + 快捷方式 + 延时可重试删目录）
└─ installer.py         安装程序源码（tkinter GUI + --silent / --uninstall）
```

> 注意：目前仓库只有文档与发行版二进制，应用源码尚未全部入库；结构如上，源码可直接联系作者或按第六节重新打包。

## 六、自己打包

```powershell
pip install pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name 翻译 ^
  --icon icon.ico --collect-submodules winrt --exclude tkinter --exclude unittest ^
  翻译.pyw
```

安装包是"PyInstaller 单文件安装器 + 内嵌 payload.zip"的做法：`installer.py` 用 tkinter 画界面、用 PowerShell COM 建开始菜单与桌面快捷方式、写 `HKCU` 自启项与卸载键；`make_payload.py` 把 `翻译.exe` 与说明书打成 `payload.zip` 塞进安装器。

## 七、已知限制

- 截图识别语种 = 本机已装的 OCR 语言包（默认只中文、英文）；没装的语言会在卡片上明确提示。
- 在线翻译依赖网络；Bing 免 Key 接口偶尔限流，程序会自动重试并回退 MyMemory。
- 只做 Windows 10/11（依赖 `winrt` 与 Win32 热键、DPI API）。
- 安装包未做代码签名，首次运行可能触发 SmartScreen"更多信息 → 仍要运行"。

## 八、许可

MIT License，见 [LICENSE](LICENSE)。

---

**制作人：豆包（使用豆包做的）**
本项目的设计、编码、打包、安装测试与文档，均由豆包 AI 助手完成。

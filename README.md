# MaiX Thesis

面向南京工业大学研究生的本地论文编辑器。支持 Word 导入、文献与图表管理、实时预览、全文规范检查，以及 Word 和 PDF 导出。请按学院要求复核最终稿。本工具为非官方项目。

**[下载 Windows 64 位安装版](https://github.com/MaiXiang0929/NTU-Thesis-Releases/releases/latest/download/MaiX-Thesis-Setup.exe)**　·　[下载免安装便携版](https://github.com/MaiXiang0929/NTU-Thesis-Releases/releases/latest/download/NTU-Thesis-Windows-Portable.zip)

## 开始写作

1. 运行 `MaiX-Thesis-Setup.exe`，选择安装位置。默认安装到当前用户目录，可选择创建桌面快捷方式。基础功能无需联网安装。使用便携版时，请先全部解压到可写的短路径。
2. 打开 **MaiX Thesis** 或双击“启动论文编辑器.exe”。浏览器未自动打开时，请访问 http://127.0.0.1:8726/ 。写作时保持启动窗口开启。
3. 在“工具 → 运行环境检查”确认宋体、黑体、楷体和 Times New Roman 可用。安装版和便携版均内置 Python、精简版 TeX Live 和 Pandoc，支持离线转换 Word 可编辑公式。

## 截图识别（可选）

安装时勾选“本地公式截图识别”，或关闭编辑器后运行“安装截图识别.exe”。首次安装从 PyPI 和官方模型站点下载组件，额外占用约 1.5 GB。使用本机 CPU 运行 PP-FormulaNet，不上传截图。请人工核对识别结果。跳过或下载失败不影响写作和 Word 公式转换。

## 数据与卸载

每个安装目录对应一篇论文。关闭编辑器后，复制整个安装目录中的 `output` 文件夹即可备份当前稿、图片、原稿和历史记录。分享软件请转发下载链接。

从 Windows 的“已安装的应用”卸载时会删除程序、可选组件、更新缓存和论文历史版本，保留 `output` 中的当前稿、Word、PDF、图片及导入原稿。卸载前请另存需要的历史记录。

启动时会向 GitHub 查询版本，确认下载后才获取更新。自动更新包和 `.sig` 签名供更新器使用，首次安装只需下载上方任一版本。

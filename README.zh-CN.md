# wcwidth 中文使用指南

[英文说明](docs/intro.rst) · [上游项目](https://github.com/jquast/wcwidth) · [许可证](LICENSE)

`len("中文AB")` 返回 4，但“中文AB”在终端里占 6 列。`wcwidth` 能按显示列数测量、对齐和裁剪文本，也能按字素簇遍历字符串。字素簇是用户看作一个字符的一组码点，例如字母 `e` 和它上面的重音符号。

## 直接运行这个分支

准备 Git 和 Python 3.9 或更高版本。以下 PowerShell 命令会克隆本仓库的 `master` 分支，直接运行纯 Python 代码，无需安装包或编译 C 扩展。请在尚无 `中文 宽度` 子目录的位置执行。

```powershell
git clone --depth 1 --branch master "https://github.com/mi123567da/wcwidth.git" "中文 宽度"
Set-Location -LiteralPath ".\中文 宽度"
python -X utf8 -c "import wcwidth; print(wcwidth.__file__); print(wcwidth.width('中文AB'))"
```

第一行输出的路径应指向刚克隆的 `中文 宽度\wcwidth\__init__.py`，第二行应为 `6`。在 macOS 或 Linux 的常用 shell 中，用 `cd "中文 宽度"` 进入目录，再用 `python3` 运行示例。

`pip install wcwidth` 安装的是 PyPI 上的上游发行包。本分支沿用了上游版本号，仅凭版本号无法确认是否运行了这里的代码。

## 对齐一列文本，再删除最后一个字素簇

将下面的代码以 UTF-8 保存为仓库根目录下的 `demo.py`，与 `pyproject.toml` 放在一起。

```python
from wcwidth import grapheme_boundary_before, iter_graphemes_reverse, ljust, width

text = "中文Ae\u0301"  # e 后面是组合重音符 U+0301
print(len(text), width(text))
print(ljust(text, 8, ".") + "|")
print(" / ".join(iter_graphemes_reverse(text)))

start = grapheme_boundary_before(text, len(text))
print(start, text[:start])
```

在同一目录运行脚本。

```powershell
python -X utf8 demo.py
```

应看到以下四行输出。

```text
5 6
中文Aé..|
é / A / 文 / 中
3 中文A
```

- 两个汉字各占 2 列，`A` 和带重音的 `e` 各占 1 列。`ljust` 补两个点，竖线前正好有 8 列。
- 反向遍历时，`e` 和重音符一起返回。`grapheme_boundary_before` 给出的 `3` 是最后一个字素簇在 Python 字符串中的起始索引，可以直接用于切片。用 `text[:-1]` 只会删掉重音符，留下 `e`。

## 这个分支优化了什么

从一长串连续的汉字末尾逐个查找字素簇时，旧实现可能反复扫描前面的文本。[这次优化](https://github.com/mi123567da/wcwidth/commit/ed702f3090b07f664f0c7e0fa4b2dbef592f225c) 让 Python 和 C 实现在能够确定边界时提前停止回扫。编辑器从行尾逐字删除时，可以通过 `grapheme_boundary_before()` 找到删除位置，也可以用 `iter_graphemes_reverse()` 从右向左遍历各个字素簇。普通的 `width()` 测量逻辑保持不变。

## 常见问题

- **导入失败或找不到函数怎么办？** 检查上面打印的导入路径，确认 `demo.py` 放在仓库根目录，且没有把脚本命名为 `wcwidth.py`。直接运行源码时，`wcwidth.HAS_C_EXTENSION` 为 `False` 是正常的。
- **中文乱码或重音显示异常怎么办？** 确认脚本和终端都使用 UTF-8，并选用支持中文和组合符号的字体。`-X utf8` 只控制 Python 的 UTF-8 模式。
- **为什么有些符号在终端里多占一列？** `width("①")` 默认返回 `1`。如果终端把东亚歧义宽度字符显示为双宽，使用 `width("①", ambiguous_width=2)`，结果为 `2`。对齐时也要给 `ljust` 传入同一设置。
- **为什么用 `wcswidth()` 测量彩色文本得到 `-1`？** ANSI 颜色序列含有控制字符。改用 `width("\x1b[31m中文\x1b[0m")`，结果为 `4`。

## 附录 安装 Python

*本附录涵盖*

+   哪些版本的 Python 可用，以及应该使用哪个

+   在你的电脑上安装 Python

Python 是一种相当便携的软件，可以在大多数系统上从源代码编译。幸运的是，Python 也可能已经为你的系统预编译。本附录将帮助你设置 Python，以便你可以从命令行运行本书中的任何代码。

| |
| --- |

##### 小贴士

如果你已经在你的电脑上安装了 Python 3 的某个版本，那么你很幸运。这里没有太多需要做的事情。请随意继续阅读，并跟随本书中的代码进行操作。

| |
| --- |
| |

##### 注意

如果你安装了 Python 3 的某个版本，你几乎肯定需要在运行代码时使用 `python3` 命令。`python` 在许多操作系统中被保留用于不同的 Python 安装（见 章节 A.2）。

| |
| --- |

## A.1 我应该使用哪个版本的 Python？

Python 2.7 的第一个版本于 2010 年发布，在撰写本文时，macOS 随带 Python 2.7.10，这比最新的 Python 2.7 版本落后几个版本。Python 2.7 将从 2020 年 1 月 1 日起不再官方支持。

如果你已经熟悉 Python 2 并且担心升级到 Python 3，知道你将需要做的大多数代码更改都很小。当你开始新的项目时，我建议你使用 Python 3。这将使你能够编写可以持续更长时间的代码。

| |
| --- |

##### 小贴士

有工具可以帮助你进行 Python 2 到 Python 3 的升级。Python 提供了 `__future__` 模块，它允许你使用已经回滚到 Python 2 的新 Python 3 功能。这样，当你升级时，你的语法已经正确，你只需移除 *`future`* 导入即可。Six 包（两乘以三，明白了吗？）([`six.readthedocs.io/`](https://six.readthedocs.io/)) 也帮助在这两个版本之间过渡。

| |
| --- |

## A.2 “系统”Python

在许多操作系统中，Python 可能已经安装，因为系统需要它来完成一些自己的任务。这个 Python 安装通常被称为“系统”Python。例如，在 macOS 上，Python 2.7 已经安装并可供使用。

当你需要安装包时，使用系统 Python 会变得复杂，因为它们都将安装在这个全局 Python 版本下。如果你安装了一个覆盖操作系统所需内容的包，或者你有多个项目需要不同版本的包，可能会开始出现一些问题。我强烈建议避免使用系统 Python。

## A.3 安装其他版本的 Python

如果你之前没有安装过自己的 Python 版本，有几个选项可供选择。每个选项在功能上应该是等效的，所以你选择哪个应该取决于哪个最适合你的工作流程或对你来说最有意义。

唯一重要的是确保您有一个相对较新的 Python 版本。我推荐 Python 3.6+，因为它与大多数库有很好的兼容性，但截至本文撰写时，Python 3.8 已经可用。如果您没有特定的要求，目标安装最新版本。

#### A.3.1 下载官方 Python

您可以直接从 Python 的官方网站([www.python.org/downloads](http://www.python.org/downloads))下载 Python。网站应该能够检测到您的操作系统类型，并显示一个大的“下载 Python”按钮，如图 A.1 所示。如果它无法检测到您的操作系统，或者检测错误，下面有各种操作系统的直接链接。

这个下载应该像您在系统上安装的大多数其他应用程序一样工作。在 macOS 上，打开下载的文件将带您通过安装向导，如图 A.2 所示。figure A.2。在向导中选择哪些选项取决于您，但通常默认选项是合理的。

##### 图 A.1。大黄色按钮会带您获得最新的 Python，您可以在其下方的链接中找到旧版本或其他操作系统的版本。

![图片](img/f0243-01_alt.jpg)

##### 图 A.2。我通常只是随意点击继续。

![图片](img/f0243-02_alt.jpg)

#### A.3.2 使用 Anaconda 下载

如果你身处科学计算社区，你可能对 Anaconda([www.anaconda.com](http://www.anaconda.com))很熟悉。Anaconda 是一个包含 Python 在内的工具套件。截至本文撰写时，Anaconda 可以使用 Python 2 或 Python 3 进行安装。检查您拥有哪个版本，并确保您已经安装了 Python 3 版本。

使用 Anaconda 的`conda`命令，你可以通过`conda install python=3.7.3`这样的命令安装大多数版本的 Python，例如。请阅读官方文档以了解您系统的安装过程。

## A.4 验证安装

一旦您完成了安装过程，打开一个终端（macOS 上的终端应用程序）。从任何地方，尝试运行`python`命令（或`python3`，可能）。如果 Python 安装成功，您应该会看到一个 Python REPL 提示符，其中应该有`Python 3`字样：

```
$ python3
Python 3.7.3 (default, Jun 17 2019, 14:09:05)
[Clang 10.0.1 (clang-1001.0.46.4)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

尝试输入您喜欢的代码片段，看看会发生什么：

```
>>> print('Hello, world!')
Hello, world!
```

现在您已经准备好统治世界了！

![图片](img/f0253-01_alt.jpg)

![图片](img/f0001-01.jpg)

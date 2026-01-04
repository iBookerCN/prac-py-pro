## 第二部分\. 设计基础

有效的软件的基础是有意的设计，在设计软件的过程中，你会发现一些相同的概念会反复出现。本书的第二部分将为你准备大型软件项目的复杂性，通过涵盖软件设计的这些基本原理。你将学习如何组织代码，使其更高效，并测试其是否按预期工作。

阅读本书的其余部分时，你将不时地看到这些概念被明确地重申。看看你是否也能将这些新学到的知识与你自己的这些概念联系起来。软件设计基础知识的频繁重复将帮助你将它们融入日常工作中，在那里它们将最为有效。

## 第二章\. 关注点分离

*本章涵盖*

+   使用 Python 的特性进行代码组织和分离

+   选择何时以及如何将代码分离成独立的片段

+   分离代码的粒度级别

清晰代码的基石是将各种行为划分为小而可管理的部分。清晰的代码要求你在任何给定时间记住的知识更少，这使得代码更容易推理。具有明确意图的简短代码段是朝着这个方向迈出的重要一步，但代码片段不应沿任意边界分割。通过*关注点*进行分离是一种有效的方法。

| |
| --- |

##### 定义

*关注点*是软件处理的一个独特的行为或知识片段。关注点的粒度可以从计算平方根的方法到电子商务系统中支付管理。

|  |
| --- |

在本章中，我将讨论 Python 内置的工具，用于分离代码中的关注点，以及决定何时以及如何使用它们的哲学。

|  |
| --- |

##### 注意

如果你还没有设置，你需要在你的计算机上设置 Python，以便跟随本书中的代码。安装和最佳实践都在附录中介绍，所以在你继续之前，你应该去那里设置好。当你准备好了，我就会在这里。记住，你可以在 GitHub 上找到本书示例和练习的完整源代码（[`github.com/daneah/practices-of-the-python-pro`](https://github.com/daneah/practices-of-the-python-pro)）。

|  |
| --- |

### 2.1\. 命名空间

与许多编程语言一样，Python 通过*命名空间*的概念来隔离代码。当程序运行时，它会跟踪所有已知的命名空间以及这些命名空间中可用的信息。

命名空间在几个方面都有帮助：

+   随着软件的增长，多个概念将需要类似或相同的名称。命名空间有助于最小化冲突，使名称指向的概念保持清晰。

+   随着软件的增长，了解代码库中已经存在的代码变得越来越困难。命名空间帮助你做出关于代码可能存在的明智猜测。

+   当向大型代码库添加新代码时，现有的命名空间可以指导新代码应该放在哪里。如果没有明显的选择，可能需要一个新命名空间。

命名空间非常重要，实际上，它们被包含在“Python 之禅”的最后一条语句中（如果你不熟悉“Python 之禅”，可以尝试启动 Python 解释器并输入`import this`）。

> *命名空间是一个绝妙的想法——让我们多做些这样的工作！*
> 
> *《Python 之禅》*

你在 Python 中使用过的所有变量、函数和类的名称都是某个命名空间中的名称。名称，如`x`、`total`或`EssentialBusinessDomainObject`，是对某物的引用。当你的 Python 代码说`x = 3`时，意味着“将值 3 赋给名称`x`”，然后你可以在代码中引用`x`。在 Python 中，“变量”是一个指向值的名称，尽管名称可以指向函数、类等。

#### 2.1.1\. 命名空间和导入语句

当你第一次打开 Python 解释器时，*内置* 命名空间被所有内置到 Python 中的内容填充。这个命名空间包含内置函数，如`print()`和`open()`。这些内置函数没有前缀，你不需要做任何特别的事情就可以使用它们。Python 使它们在代码的任何地方都可用。这就是为什么著名的简单`print('Hello world!')`在 Python 中“Just Works™”。 

与某些语言不同，你不会在 Python 代码中 *显式地* 创建命名空间，但你的代码结构将影响创建哪些命名空间以及它们如何交互。例如，创建 Python *模块* 会自动为该模块创建一个额外的命名空间。在最简单的情况下，Python 模块是一个包含一些代码的.py 文件。例如，名为`sales_tax.py`的文件是“销售税模块”：

```
# sales_tax.py

def add_sales_tax(total, tax_rate):
    return total * tax_rate
```

每个模块都有一个 *全局* 命名空间，模块中的代码可以自由访问。不在任何东西内部嵌套的函数、类和变量都在模块的全局命名空间中：

```
# sales_tax.py

TAX_RATES_BY_STATE = {                        *1*
    'MI': 1.06,
    # ...
}

def add_sales_tax(total, state):
    return total * TAX_RATES_BY_STATE[state]  *2*
```

+   ***1* `TAX_RATES_BY_STATE` 在模块的全局命名空间中。**

+   ***2* 模块中的代码可以使用 `TAX_RATES_BY_STATE` 而无需任何麻烦。**

模块中的函数和类也有一个 *局部* 命名空间，只有它们可以访问：

```
# sales_tax.py

TAX_RATES_BY_STATE = {
    'MI': 1.06,
    ...
}

def add_sales_tax(total, state):
    tax_rate = TAX_RATES_BY_STATE[state]  *1*
    return total * tax_rate               *2*
```

+   ***1* `tax_rate` 只在 `add_sales_tax()` 的局部作用域中。**

+   ***2* `add_sales_tax()` 中的代码可以使用 `tax_rate` 而无需任何麻烦。**

想要从另一个模块使用变量、函数或类的模块必须将其 *导入* 到其全局命名空间中。导入是将名称从其他地方拉入所需命名空间的一种方式。

```
# receipt.py

from sales_tax import add_sales_tax                     *1*

def print_receipt():
    total = ...
    state = ...
    print(f'TOTAL: {total}')
    print(f'AFTER TAX: {add_sales_tax(total, state)}')  *2*
```

+   ***1* `add_sales_tax` 函数被添加到收据的全局命名空间中。**

+   ***2* `add_sales_tax` 仍然知道它自己的命名空间中的 `TAX_RATES_BY_STATE` 和 `tax_rate`。**

因此，在 Python 中引用变量、函数或类时，以下条件之一必须成立：

+   名称在 Python 内置命名空间中。

+   名称是当前模块的全局命名空间。

+   名称在当前代码行的局部命名空间中。

冲突名称的优先级顺序是相反的：局部名称会覆盖全局名称，全局名称会覆盖内置名称。你可以通过记住这一点，因为通常与当前代码最具体的定义是会被使用的。这可以在图 2.1 中看到。

##### 图 2.1\. 命名空间的特定性

![图片](img/f0045-01_alt.jpg)

你可能曾在 Python 的冒险中遇到过`NameError: name 'my_var' is not defined`错误。这意味着`my_var`名称在代码所知的任何命名空间中都没有找到。这通常意味着你从未为`my_var`分配值，或者你在其他地方分配了它，需要导入它。

模块是开始分割代码的绝佳方式。如果你有一个包含许多无关函数的长脚本.py 文件，考虑将这些函数拆分到模块中。

#### 2.1.2\. 导入的多种面貌

Python 中导入的语法一开始看起来很简单，但有一些不同的方法来实现，每种方法都会在命名空间中引入的信息上产生细微的差异。之前，你从 sales_tax 模块将`add_sales_tax()`函数导入到 receipt 模块中：

```
# receipt.py

from sales_tax import add_sales_tax
```

这将`add_sales_tax()`函数添加到 receipt 模块的全局命名空间中。这很好，但假设你向 sales_tax 模块添加了十个更多函数，并想在 receipt 中使用它们。如果你继续走这条路，你最终会得到类似这样的结果：

```
# receipt.py

from sales_tax import add_sales_tax, add_state_tax, add_city_tax,
 add_local_millage_tax, ...
```

有一种替代语法对此进行了一些改进：

```
# receipt.py

from sales_tax import (
    add_sales_tax,
    add_state_tax,
    add_city_tax,
    add_local_millage_tax,
    ...
)
```

仍然不是很好。当你需要从另一个模块获取大量功能时，你可以完整地导入该模块：

```
# receipt.py

import sales_tax
```

这将整个 sales_tax 模块添加到当前命名空间中，其函数可以通过`sales_tax.`前缀来引用：

```
# receipt.py

import sales_tax

def print_receipt():
    total = ...
    locale = ...
    ...
    print(f'AFTER MILLAGE: {sales_tax.add_local_millage_tax(total, locale)}')
```

这的好处是避免了长的`import`语句，并且，正如你将在下一节中看到的，前缀有助于避免命名空间冲突。

|  |
| --- |

##### 警告

Python 允许你使用简写`from themodule import *`从模块中导入所有名称。这很有诱惑力，但请**不要**这样做！这些通配符导入可能导致名称冲突，并使问题难以调试，因为你无法看到正在导入的具体名称。坚持使用显式导入！

|  |
| --- |

#### 2.1.3\. 命名空间防止冲突

如果你想在 Python 程序中获取当前时间，你可以通过从 time 模块导入`time()`函数来实现：

```
from time import time
print(time())
```

你应该看到如下输出：

```
1546021709.3412101
```

`time()`返回当前的 Unix 时间.^([1]) datetime 模块也包含一个名为`time`的东西，但它做的是不同的事情：

> ¹
> 
> 请参阅维基百科文章以了解 Unix 时间的解释：[`en.wikipedia.org/wiki/Unix_time`](https://en.wikipedia.org/wiki/Unix_time)。

```
from datetime import time
print(time())
```

这次你应该看到这个输出：

```
00:00:00
```

这个 `time` 实际上是一个类，调用它返回一个默认为午夜（0 小时，0 分钟等）的 `datetime.time` 实例。当你同时导入它们时会发生什么？

```
from time import time
from datetime import time
print(time())                   *1*
```

+   ***1* 这是哪个时间？**

在存在歧义的情况下，Python 使用它所知道的最新定义。如果你从一个地方导入 `time`，然后从另一个地方导入另一个 `time`，它只会知道后者。如果你不使用命名空间，将很难确定代码中引用的是哪个 `time()`，你可能会不小心使用错误的版本。这是一个强有力的理由，应该整体导入模块；它迫使你使用模块前缀来命名，这样就可以清楚地知道名称的来源。

```
import time
import datetime
now = time.time()            *1*
midnight = datetime.time()   *2*
```

+   ***1* 很明显，这个时间指的是什么。**

+   ***2* 这次时间被唯一地引用了。**

有时，即使使用你迄今为止看到的工具，名称冲突也难以避免。如果你创建了一个与 Python 内置模块或第三方库同名的模块，并且你需要在同一个模块中使用它们两个，你需要更多的力量。幸运的是，这只需要一个 Python 关键字。当你导入时，可以使用 `as` 关键字将一个名称别名为另一个名称：

```
import datetime
from mycoollibrary import datetime as cooldatetime
```

现在如预期的那样，`datetime` 可用，第三方 `datetime` 可用为 `cooldatetime`。

除非你有充分的理由要覆盖 Python 的内置功能，否则最好不要使用与内置相同的名称，除非你打算替换它们。但如果你不知道整个标准库（我肯定不知道！），有时仍然可能会意外发生。你可以在导入其他模块时将你的模块别名到一个新名称，但我建议重命名模块并更新代码中对其的所有引用，以确保你的导入与模块的文件名保持一致。

|  |
| --- |

##### 注意

大多数集成开发环境（IDE）会在你覆盖 Python 内置函数名称时给你一个警告，这样你就不太可能意外地走得太远。

|  |
| --- |

使用这些导入实践，你应该能够无问题地导入你需要的一切。记住，模块名称前缀（如 `time.` 和 `datetime.`）在长期来看是有帮助的，因为命名空间冲突确实会发生。当你遇到冲突时，深呼吸，自信地重新编写你的导入语句或创建一个别名，然后继续前进！

### 2.2. Python 中的分离层次

区分不同关注点的一种方法是通过遵循 Unix 哲学中的“做好一件事”原则。^([2]) 当你的代码中的某个特定函数或类关注单一行为时，你可以独立于使用它的代码来改进它。相比之下，如果行为在代码中重复并混合在一起，那么在不考虑——在最坏的情况下，破坏——其他几个行为的情况下更新特定行为可能会很困难。例如，网站上的许多函数可能依赖于当前认证用户的信息。如果它们都检查认证并自行获取有关该用户的信息，那么在认证细节更改时，它们都需要更新。这是一项大量工作，如果遗漏了一个函数，它可能会开始执行意外的操作或完全停止工作。

> ²
> 
> 请参阅维基百科上关于 Unix 哲学的文章：[`en.wikipedia.org/wiki/Unix_philosophy`](https://en.wikipedia.org/wiki/Unix_philosophy)。

就像在 Python 中命名空间有粒度层次一样，对关注点分离的更广泛方法也是如此。关于如何使这个层次深或浅，没有固定的规则；有时调用一个函数，该函数又调用另一个函数，这是有意义的。记住，分离关注点的目标是把类似的活动放在一起，并将不同的活动隔离开来。

下一节将介绍 Python 程序用来组织和保持关注点分离的结构性工具。如果你对函数和类感到满意，可以跳到第 2.2.3 节。

#### 2.2.1. 函数

如果你不太熟悉*函数*，回想一下数学课。数学函数是公式，用非 Python 语法表示，如`f(x) = x² + 3`，它将输入映射到输出。输入`x = 5`返回`f(5) = 5² + 3 = 25 + 3 = 28`。在软件中，函数扮演着同样的角色。给定一组输入变量，函数执行一些计算或转换并返回一个结果。

这种关于函数的思考方式自然地引出了软件中的函数通常应该是短小的观点。如果一个函数变得太长或做了太多的事情，那么它可能很难被描述，因此也很难被命名。`f(x) = x² + 3`是关于`x`的二次函数，而`f(x) = x⁵ + 17x⁹ - 2x + 7`则更难命名。在软件中，混合过多的概念会导致难以命名的模糊代码块。

当尝试将代码拆分时，小型函数是首先要考虑的工具之一。一个函数封装了几行代码，并为它们提供了一个清晰的名称，以便以后参考。创建一个函数不仅使正在发生的事情更清晰，而且可以根据需要重用代码。Python 本身就是这样做的：如果你使用`open()`读取文件或`len()`获取列表长度，你就已经使用了 Python 认为足够重要而封装并命名的功能。

将问题分解成小而可管理的部分的过程称为*分解*。想象一下蘑菇分解倒下的树木。它将复杂的分子木材转化为更基本的材料，如氮气和二氧化碳。然后这些物质被重新循环回生态系统。你的代码可以被分解成函数，这些函数可以重新循环回你的软件生态系统，如图 2.2 所示。

##### 图 2.2\. 分解的价值

![](img/f0050-01_alt.jpg)

假设你正在创建一个三傻大闹的粉丝网站（一个美国喜剧团体^([3])）。为了构建主页，你需要介绍三傻：拉里、库利和莫伊。给定名单和节目标题，代码应该生成字符串 `'The Three Stooges: Larry, Curly, and Moe'`。一个初始实现可能如下所示：

> ³
> 
> [`en.wikipedia.org/wiki/The_Three_Stooges`](https://en.wikipedia.org/wiki/The_Three_Stooges)

```
names = ['Larry', 'Curly', 'Moe']
message = 'The Three Stooges: '
for index, name in enumerate(names):
    if index > 0:
        message += ', '
    if index == len(names) - 1:
        message += 'and '
    message += name
print(message)
```

在进行了一些研究后，你意识到三傻的原阵容是不同的，你想要为每个阵容创建一个准确的页面。你的最初冲动是添加代码来为原始阵容做同样的工作：

```
names = ['Moe', 'Larry', 'Shemp']
message = 'The Three Stooges: '
for index, name in enumerate(names):
    if index > 0:
        message += ', '
    if index == len(names) - 1:
        message += 'and '
    message += name
print(message)

names = ['Larry', 'Curly', 'Moe']
message = 'The Three Stooges: '
for index, name in enumerate(names):
    if index > 0:
        message += ', '
    if index == len(names) - 1:
        message += 'and '
    message += name
print(message)
```

这方法可行，但原始代码一开始就不太清晰，现在有两个版本了！将介绍逻辑提取到函数中可以减少重复，并为代码赋予一个名称来明确其功能：

```
def introduce_stooges(names):                 *1*
    message = 'The Three Stooges: '
    for index, name in enumerate(names):
        if index > 0:
            message += ', '
        if index == len(names) - 1:
            message += 'and '
        message += name
    print(message)

introduce_stooges(['Moe', 'Larry', 'Shemp'])  *2*
introduce_stooges(['Larry', 'Curly', 'Moe'])
```

+   ***1* 提取的函数接受角色名称作为参数。**

+   ***2* 可以使用相同的函数处理多组名称。**

现在行为有一个清晰的名字，如果你想要花时间使代码更加清晰，你可以专注于`introduce_stooges`函数体本身。只要函数继续接受一个名单并继续打印你想要的介绍，你就可以确信你的代码仍然有效.^([4])

> ⁴
> 
> 对于提取函数（以及其他有价值的练习）的详细讨论，我强烈推荐马丁·福勒和肯特·贝克合著的《重构》（第二版，Addison-Wesley Professional，2018），[`martinfowler.com/books/refactoring.html`](https://martinfowler.com/books/refactoring.html)。

对于你的三傻大闹粉丝页面感到满意，你决定扩展到其他著名团体。当你开始处理《忍者神龟》时，^([5]), 你注意到一个问题：`introduce_stooges`函数只介绍三傻（正如你可能猜到的）。实际上，这个函数有两个关注点：

> ⁵
> 
> [`mng.bz/RPan`](http://mng.bz/RPan)

+   了解三傻大闹的电影介绍

+   引入一个角色名单作为三傻

如何超越这个？你可以泛化函数，并通过提取组标题（“The Three Stooges”，“Teenage Mutant Ninja Turtles”等等）作为函数的另一个参数来分离第一个关注点。

```
def introduce(title, names):                                  *1*
    message = f'{title}: '
    for index, name in enumerate(names):
        if index > 0:
            message += ', '
        if index == len(names) - 1:
            message += 'and '
        message += name
    print(message)

introduce('The Three Stooges', ['Moe', 'Larry', 'Shemp'])     *2*
introduce('The Three Stooges', ['Larry', 'Curly', 'Moe'])

introduce( 'Teenage Mutant Ninja Turtles',                    *3*
    ['Donatello', 'Raphael', 'Michelangelo', 'Leonardo']
)

introduce('The Chipmunks', ['Alvin', 'Simon', 'Theodore'])    *3*
```

+   ***1* 从函数名中删除了“stooges”，并将标题作为参数传递。**

+   **2** 当函数被调用时，会传递组标题。

+   **3** 可以用一个函数介绍不同的组。

该函数现在满足你粉丝网站的需求：它只知道组有一个标题和几个命名的成员，并使用这些信息来进行介绍。随着你网站的扩展，它可以轻松地接受新的组。如果在某个时候你需要改变介绍组的方式，你会知道去查看`introduce()`函数。

将代码分解成函数后，你可能会得到比原始代码更长的代码。但如果你仔细地根据关注点分解代码，明确地命名正在发生的事情，你应该会看到代码可读性的提升。整体代码长度并不那么重要；真正重要的是单个函数和方法的长短。

因此，对`introduce`函数还有一些工作要做。它的任务是使用组标题和名字形成介绍字符串。它不必知道如何使用逗号和牛津逗号等将名字列表连接起来。我们可以将这部分提取出来，作为一个单独的函数。

```
def join_names(names):                        *1*
    name_string = ''

    for index, name in enumerate(names):
        if index > 0:
            name_string += ', '
        if index == len(names) - 1:
            name_string += 'and '
        name_string += name
    return name_string

def introduce(title, names):                  *2*
    print(f'{title}: {join_names(names)}')
```

+   **1** 这个函数只处理名字的连接方式。

+   **2** 这个函数现在只知道介绍是标题后跟连接的名字。

这对于一些人来说可能看起来有些过度——`introduce`函数不再做太多。这种分解的价值在于，将每个关注点分离到函数中，当你试图修复错误、添加功能或测试代码时，会带来回报。如果你注意到名字连接的方式有错误，在`join_names`中找到需要更改的行比在所有内容都是单个`introduce`函数时更容易。

通常情况下，将关注点分离到不同的函数中可以允许进行更**精确**的修改；也就是说，你可以更精确地进行修改，同时对周围代码的影响最小。在整个项目过程中，这可以为你节省大量的时间。

我提到过，设计、重构，现在分解和关注点分离都是你应该融入健康迭代开发过程中的实践。这可能会开始感觉像是在旋转盘子而不是在发布代码，但随着你进入更大的软件项目，你会发现你经常使用这些实践。许多项目的长期性和成功受到代码质量的影响，而代码质量又反过来受到创建它的细心程度的影响。尝试将这些方法作为调味料撒入你的开发过程中，最初，你会发现它们最终成为主要的成分。

##### 尝试一下

现在你已经有一些提取函数的经验了，看看 列表 2.1 中隐藏的函数，这是一个（可能很糟糕的）剪刀石头布的实现。我建议你在工作时经常运行代码，以确保行为保持一致。我在 列表 2.2 中提取了一组示例函数。作为一个提示，我将原始代码分解成了六个函数。你的结果可能会有所不同，但记住你是在追求只有一个关注点的函数。

##### 列表 2.1\. 糟糕的过程式代码

```
import random

options = ['rock', 'paper', 'scissors']
print('(1) Rock\n(2) Paper\n(3) Scissors')
human_choice = options[int(input('Enter the number of your choice: ')) - 1]
print(f'You chose {human_choice}')
computer_choice = random.choice(options)
print(f'The computer chose {computer_choice}')
if human_choice == 'rock':
    if computer_choice == 'paper':
        print('Sorry, paper beat rock')
    elif computer_choice == 'scissors':
        print('Yes, rock beat scissors!')
    else:
        print('Draw!')
elif human_choice == 'paper':
    if computer_choice == 'scissors':
        print('Sorry, scissors beat paper')
    elif computer_choice == 'rock':
        print('Yes, paper beat rock!')
    else:
        print('Draw!')
elif human_choice == 'scissors':
    if computer_choice == 'rock':
        print('Sorry, rock beat scissors')
    elif computer_choice == 'paper':
        print('Yes, scissors beat paper!')
    else:
        print('Draw!')
```

##### 列表 2.2\. 提取函数的代码

```
import random

OPTIONS = ['rock', 'paper', 'scissors']

def get_computer_choice():
    return random.choice(OPTIONS)

def get_human_choice():
    choice_number = int(input('Enter the number of your choice: '))
    return OPTIONS[choice_number - 1]

def print_options():
    print('\n'.join(f'({i}) {option.title()}' for i,
 option in enumerate(OPTIONS)))

def print_choices(human_choice, computer_choice):
    print(f'You chose {human_choice}')
    print(f'The computer chose {computer_choice}')

def print_win_lose(human_choice, computer_choice, human_beats,
 human_loses_to):
    if computer_choice == human_loses_to:
        print(f'Sorry, {computer_choice} beats {human_choice}')
    elif computer_choice == human_beats:
        print(f'Yes, {human_choice} beats {computer_choice}!')

def print_result(human_choice, computer_choice):
    if human_choice == computer_choice:
        print('Draw!')
    if human_choice == 'rock':
        print_win_lose('rock', computer_choice, 'scissors', 'paper')
    elif human_choice == 'paper':
        print_win_lose('paper', computer_choice, 'rock', 'scissors')
    elif human_choice == 'scissors':
        print_win_lose('scissors', computer_choice, 'paper', 'rock')

print_options()
human_choice = get_human_choice()
computer_choice = get_computer_choice()
print_choices(human_choice, computer_choice)
print_result(human_choice, computer_choice)
```

#### 2.2.2\. 类

代码由随着时间的推移积累的行为和数据组成。你已经看到了如何将行为提取到接受输入数据并返回结果的函数中。随着时间的推移，你可能会开始注意到几个函数经常协同工作。如果你经常将一个函数的结果传递给另一个函数，或者如果你的几个函数需要相同的数据输入，那么可能有一个*类*正等待从你的代码中提取出来。

类是密切相关行为和数据的模板。你可以使用类来创建*对象*，即类的实例，这些实例具有在类中定义的数据和行为。数据成为对象的*状态*；在 Python 中，数据组成对象的*属性*，因为数据被*赋予*给特定的对象。行为成为*方法*，这些是特殊的函数，它们接收对象实例作为额外的参数（Python 开发者普遍将其命名为 `self`）。这允许方法访问或更改实例的状态。一起，属性和方法是类的*成员*。

许多语言中的类包含一个*构造函数*，这是一个用于创建类实例的特殊方法。在 Python 中，`__init__` 方法（初始化器）更常用。当调用 `__init__` 时，类实例已经构建完成，该方法设置实例的初始状态。`__init__` 至少接受一个参数，大多数 Python 开发者将其称为 `self`，它是已创建实例的引用。该方法通常接受额外的任意参数，用于设置初始状态。在 Python 中创建类实例的语法与使用函数非常相似：你使用类名而不是函数名，参数是传递给 `__init__` 的参数（不包括 `self`）。

再看看你从“剪刀石头布”（列表 2.3）中分解出来的函数。你注意到什么了？所有行为和数据都是基于三种选择以及每个玩家选择的是哪一个。一些函数使用了相同的数据；这些事物看起来密切相关。也许一个用于玩这个游戏的类正等待诞生。

##### 列表 2.3\. 重新审视剪刀石头布代码

```
import random

OPTIONS = ['rock', 'paper', 'scissors']

def get_computer_choice():                               *1*
    return random.choice(OPTIONS)

def get_human_choice():
    choice_number = int(input('Enter the number of your choice: '))
    return OPTIONS[choice_number - 1]

def print_options():
    print('\n'.join(f'({i}) {option.title()}' for i,
 option in enumerate(OPTIONS)))

def print_choices(human_choice, computer_choice):        *2*
    print(f'You chose {human_choice}')
    print(f'The computer chose {computer_choice}')

def print_win_lose(human_choice, computer_choice, human_beats,
 human_loses_to):
    if computer_choice == human_loses_to:
        print(f'Sorry, {computer_choice} beats {human_choice}')
    elif computer_choice == human_beats:
        print(f'Yes, {human_choice} beats {computer_choice}!')

def print_result(human_choice, computer_choice):         *3*
    if human_choice == computer_choice:
        print('Draw!')

    if human_choice == 'rock':
        print_win_lose('rock', computer_choice, 'scissors', 'paper')
    elif human_choice == 'paper':
        print_win_lose('paper', computer_choice, 'rock', 'scissors')
    elif human_choice == 'scissors':
        print_win_lose('scissors', computer_choice, 'paper', 'rock')
```

+   ***1* 函数使用 OPTIONS 来确定玩家的选择。**

+   ***2* 几个函数使用人类和计算机的选择进行模拟。**

+   ***3* 人类和计算机的选择经常被传递。**

由于收集和打印模拟不同部分的关注点已经很好地分离到函数中，您现在可以自由地考虑更高层次关注点的分离。通过使用如图 2.3 所示的类，可以将石头、剪刀、布从您的代码的其他部分（也许您正在制作一个完整的游艺厅！）中分离出来。注意新的`simulate()`方法，它将包含调用所有其他方法的代码。

##### 图 2.3\. 将相关行为和数据封装在类中

![](img/f0057-01_alt.jpg)

您可以从创建类定义并将函数移动到其中作为方法开始，如下所示列表所示。请记住，方法将`self`作为其第一个参数。

##### 列表 2.4\. 将函数移动到类中作为方法

```
import random

OPTIONS = ['rock', 'paper', 'scissors']

class RockPaperScissorsSimulator:
    def get_computer_choice(self):                               *1*
        return random.choice(OPTIONS)

    def get_human_choice(self):
        choice_number = int(input('Enter the number of your choice: '))
        return OPTIONS[choice_number - 1]

    def print_options(self):
        print('\n'.join(f'({i}) {option.title()}' for i,
 option in enumerate(OPTIONS)))

    def print_choices(self, human_choice, computer_choice):      *2*
        print(f'You chose {human_choice}')
        print(f'The computer chose {computer_choice}')

    def print_win_lose(self, human_choice, computer_choice,
 human_beats, human_loses_to):
        if computer_choice == human_loses_to:
            print(f'Sorry, {computer_choice} beats {human_choice}')
        elif computer_choice == human_beats:
            print(f'Yes, {human_choice} beats {computer_choice}!')

    def print_result(self, human_choice, computer_choice):
        if human_choice == computer_choice:
            print('Draw!')

       if human_choice == 'rock':
           self.print_win_lose('rock', computer_choice, 'scissors', 'paper')
        elif human_choice == 'paper':
           self.print_win_lose('paper', computer_choice, 'rock', 'scissors')
        elif human_choice == 'scissors':
           self.print_win_lose('scissors', computer_choice, 'paper', 'rock')
```

+   ***1* 方法需要一个“self”参数。**

+   ***2* 使用现有参数的方法仍然需要“self”。**

一旦移动了函数，您可以为它们创建一个新的`simulate`方法来调用它们。在类中，您需要编写`self.some_method()`来表示您想要在类上调用`some_method`方法（而不是命名空间中的其他函数）。请注意，尽管`some_method`在其定义中需要一个`self`参数，但在调用它时您不需要传递它。Python 会自动将`self`传递给方法。`simulate`调用函数以使模拟运行：

```
...

    def simulate(self):
        self.print_options()
        human_choice = self.get_human_choice()
        computer_choice = self.get_computer_choice()
        self.print_choices(human_choice, computer_choice)
        self.print_result(human_choice, computer_choice)
```

你可能已经注意到，尽管现在所有内容都包含在一个类中，但数据仍然被传递到各个地方。但现在，由于内容被封装，更容易做一些额外的更改。您可以创建一个初始化器来设置类所需的属性，即`human_choice`和`computer_choice`，默认值为`None`：

```
...

    def __init__(self):
        self.computer_choice = None
        self.human_choice = None
```

现在方法可以使用`self`参数而不是传递它们来访问这些属性。因此，您可以更新方法体以使用`self.human_choice`代替`human_choice`，并完全删除`human_choice`参数。`computer_choice`也得到同样的处理。

代码简化到以下列表中所示的内容。

##### 列表 2.5\. 使用`self`访问属性

```
import random

OPTIONS = ['rock', 'paper', 'scissors']

class RockPaperScissorsSimulator:
    def __init__(self):
        self.computer_choice = None
        self.human_choice = None

    def get_computer_choice(self):                                 *1*
        self.computer_choice = random.choice(OPTIONS)

    def get_human_choice(self):
        choice_number = int(input('Enter the number of your choice: '))
        self.human_choice = OPTIONS[choice_number - 1]

    def print_options(self):
        print('\n'.join(f'({i}) {option.title()}' for i,
 option in enumerate(OPTIONS)))

    def print_choices(self):                                       *2*
        print(f'You chose {self.human_choice}')                    *3*
        print(f'The computer chose {self.computer_choice}')

    def print_win_lose(self, human_beats, human_loses_to):
        if self.computer_choice == human_loses_to:
            print(f'Sorry, {self.computer_choice} beats {self.human_choice}')
        elif self.computer_choice == human_beats:
            print(f'Yes, {self.human_choice} beats {self.computer_choice}!')

    def print_result(self):
        if self.human_choice == self.computer_choice:
            print('Draw!')

        if self.human_choice == 'rock':
            self.print_win_lose('scissors', 'paper')
        elif self.human_choice == 'paper':
            self.print_win_lose('rock', 'scissors')
        elif self.human_choice == 'scissors':
            self.print_win_lose('paper', 'rock')

    def simulate(self):
        self.print_options()
        self.get_human_choice()
        self.get_computer_choice()
        self.print_choices()
        self.print_result()
```

+   ***1* 方法可以在 self 上设置属性。**

+   ***2* 方法不需要将属性作为参数。**

+   ***3* 方法可以读取 self 中的属性。**

在整个类中对属性引用添加`self.`需要一些工作，但其中大部分被简化了。特别是，方法需要的参数更少，`simulate`方法所做的只是将其他方法粘合在一起。另一个很好的结果是，模拟石头、剪刀、布游戏的代码现在看起来像这样：

```
RPS = RockPaperScissorsSimulator()
RPS.simulate()
```

很简洁，对吧？你首先将大量代码分解成函数以分离一些关注点。然后，你将它们分组到一个类中以分离更高层次的关注点。现在，通过简短的表达式就可以调用所有幕后工作。这要归功于仔细选择和分组相关的数据和行为。

当一个类的方法和属性紧密相关时，我们称它具有高**凝聚性**。一个类如果其内容作为一个整体有意义，则被认为是凝聚的。我们希望我们的类具有高凝聚性，因为如果类中的所有内容都紧密相关，我们的关注点很可能被很好地分离。具有太多关注点的类具有低凝聚性，因为这些关注点会模糊类的意图。通常，我只有在这种凝聚性对我来说已经很清晰的情况下才会创建一个类；一些代码已经通过其包含的数据和行为表现出相关性。

当一个类依赖于另一个类时，我们称这两个类是**耦合的**。如果一个类依赖于另一个类的许多细节，以至于改变一个需要改变另一个，那么这两个类就是**紧密耦合的**。紧密耦合是昂贵的，因为它可能导致花费更多时间来管理变化的涟漪效应。**松耦合**是我们希望达到的状态。你将在第十章中学习更多实现松耦合的策略。

一组高度凝聚的类与一组清晰的函数具有相同的作用。它明确了意图，帮助我们导航现有代码，并指导我们添加新代码。所有这些都有助于我们更快地实现我们想要的特性，而不是让我们花费时间在软件的洞穴中探险。

#### 2.2.3. 模块

你已经学习了在 Python 中创建模块的基本知识：一个包含有效 Python 代码的`.py`文件已经是一个模块了！我提到了何时创建模块的问题，但现在让我们回到那个问题上来。

你可能一开始就知道大部分代码都生活在一个巨大的过程块中，即`script.py`。如果你像我一样注意力集中时间短，你可能已经从其中提取了许多函数和类。欢迎回来。

尽管你的代码现在已经被很好地分离成具有良好命名的函数、类和方法，但它们仍然都生活在`script.py`文件中。最终，单文件提供的最小结构将不足以以合理的方式容纳所有代码。你将无法记得你正在寻找的函数是在第 5 行还是第 205 行。将它们分解成易于记忆的行为类别是前进的道路。

你所提出的担忧将很好地映射到你应该创建的模块。在猜测这些类别应该是什么时，要保守地投入精力。它们在开始时就会频繁变化，因为你的系统心理模型会随着发展和改进而变化。但花点时间勾勒出你认为需要什么，并保持开放的心态，即不同的结构可能在以后会更有意义。最清晰的代码是你没有写的代码：每一行都增加了额外的认知负担。在没有任何代码之后，最好的事情就是*组织良好的代码*。

模块在其代码周围创建额外的结构，宣称，“这里的代码都是关于统计学的！”如果你需要做统计工作，你知道要`import statistics`并使用那里提供的内容。如果你需要的东西还没有，至少你有一个很好的想法知道把它放在哪里。你能对 500 行的`script.py`文件说同样的话吗？也许可以，但不会太久。

#### 2.2.4\. 包

我一直在赞扬模块的使用，因为它们能够整洁地分割代码。我们还需要其他什么吗？

记住，关注点的分离是一个层次结构，并且名称冲突仍然可能发生。假设你的粉丝网站已经变得流行，现在你需要一个数据库和一个搜索页面来跟踪所有内容。你已经编写了`record.py`，这是一个用于创建数据库记录的模块，以及`query.py`，这是一个用于查询数据库的模块：

![图片](img/f0038-01.jpg)

现在你需要编写一个用于创建搜索查询的模块。你叫它什么？`search_query.py`可能是一个不错的名字，但这样就有必要将`query.py`重命名为`database_query.py`以提高清晰度：

![图片](img/f0038-02.jpg)

当两个模块在名称或概念上发生冲突时，你就已经超出了你现有的结构。*包*通过将模块分成相关组来添加更多的结构。在 Python 中，包不过是一个包含模块（.py 文件）和特殊文件的目录，该文件告诉 Python 将该目录视为包（`__init__.py`）。这个文件通常是空的，但它可以用于更复杂的导入管理。就像`sales_tax.py`文件成为“销售税模块”一样，`ecommerce/`目录成为“电子商务包”。

|  |
| --- |

##### 警告

“包”这个术语也指可以从 Python 包索引（PyPI）安装的第三方 Python 库。我将尽我所能在本书中澄清需要的地方，但请注意，有些资源不会做出区分。

|  |
| --- |

对于数据库和搜索模块，一个数据库包和一个搜索包会很有意义。然后模块的`database_`和`search_`前缀将是多余的，可以删除。

你可以将你的代码层次结构扩展到包中，这最终创建了一个良好的结构，你可以阅读和导航。每个包解决一个高级关注领域，包中的每个模块管理一个较小的关注领域。在每个模块内部，类、方法和函数进一步阐明应用程序的不同部分。

![](img/f0039-01.jpg)

在你之前会写 `import query` 来使用数据库查询 *模块* 的情况下，你现在需要从数据库 *包* 中导入它。你可以写 `import database.query`，这将要求你在模块名称前加上 `database.query.` 前缀，或者你可以写 `from database import query`。如果你只在特定模块中使用数据库代码，后者可能就足够了。但如果你需要在模块中使用新的搜索查询代码 *和* 数据库代码，你必须消除歧义，并且保持前缀有助于这一点：

```
import database.query
import search.query
```

你也可以使用 `from` 语法并为每个模块指定别名：

```
from database import query as db_query
from search import query as search_query
```

别名可能过于冗长，如果命名不当，有时甚至可能让人困惑。请谨慎使用，以避免命名冲突。

你可以在创建初始包的过程类似的方式中嵌套包。创建一个包含 `__init__.py` 文件的目录，并将模块或包放在里面：

![](img/f0040-01.jpg)

在这个例子中，所有数学代码都在 math 包中，每个数学子领域都有自己的子包，其中包含模块。如果你想查看计算积分的代码，你可以猜测它位于 math/calculus/integral.py。包的这一特性——能够导航到代码可能存在的位置——随着项目规模的扩大变得非常有价值。

导入积分模块的方式与之前相同，但需要额外的前缀来访问感兴趣的模块：

```
from math.calculus import integral
import math.calculus.integral
```

注意，`from math import calculus.integral` 不会工作；你只能使用 `import ...` 或 `from ... import ...` 来导入完整的点分路径。

### 摘要

+   关注点的分离是可理解代码的关键；许多设计概念直接源于这一原则。

+   函数从过程代码中提取命名概念。清晰性和分离是提取的主要目标；重用是次要的好处。

+   类将紧密相关的行为和数据组合成一个对象。

+   模块将相关的类、函数和数据分组，同时保持独立关注点的分离。明确从其他模块导入代码可以使使用情况更加清晰。

+   包有助于创建模块层次结构，这有助于命名和代码发现。

## 第三章\. 抽象和封装

*本章涵盖*

+   理解抽象在大系统中的价值

+   将相关代码封装到类中

+   在 Python 中使用封装、继承和组合

+   识别 Python 中的编程风格

你已经看到，将你的代码组织成函数、类和模块是一种很好的方法来分离*关注点*，但你也可以使用这些技术来分离代码中的*复杂性*。因为很难始终记住软件的所有细节，在本章中，你将学习使用抽象和封装来创建代码的粒度级别，这样你就可以只在需要时关注细节。

### 3.1\. 什么是抽象？

当你听到“抽象”这个词时，你想到的是什么？通常是一幅杰克逊·波洛克的作品或一个考尔德的雕塑会浮现在我的脑海中。抽象艺术的特点是摆脱具体形式，通常只暗示一个特定主题。因此，“抽象”就是将具体事物剥离其具体性的过程。在软件中谈论抽象时，这正是正确的！

#### 3.1.1\. “黑盒”

随着你开发软件，其中的一些部分将代表完整的概念。例如，一旦你完成了一个特定函数的开发，它就可以反复用于其预期目的，而不需要你过多地思考它是如何工作的。在这个时候，该函数已经成为了一个*黑盒*。黑盒是一种“只需工作”的计算或行为——每次需要它时不需要打开和检查（见 figure 3.1）。

##### 图 3.1\. 将工作软件视为黑盒

![](img/f0065-01_alt.jpg)

假设你正在构建一个自然语言处理系统，该系统可以确定产品评论是正面、负面还是中性的。这样的系统在过程中有许多步骤，如图 3.2（figure 3.2）所示：

1.  将评论拆分成句子。

1.  将每个句子拆分成单词或短语，通常称为*标记*。

1.  将单词变体简化为其根词，称为*词元化*。

1.  确定句子的语法结构。

1.  通过与手动标记的训练数据进行比较来计算内容的极性。

1.  计算极性的整体强度。

1.  为产品评论选择最终的正面、负面或中性判断。

##### 图 3.2\. 确定产品评论是正面、负面还是中性的

![](img/f0066-01_alt.jpg)

情感分析工作流程中的每一步都由许多行代码组成。通过将这些代码卷入“拆分成句子”和“确定语法结构”等概念，整个工作流程比试图一次性理解所有代码更容易理解。如果有人想了解工作流程中特定步骤的详细信息，他们可以选择深入了解。这种将实现抽象化的想法对于人类理解是有用的，但它也可以在代码中形式化，以产生更稳定的结果。

在 第二章 中，你学习了如何识别代码的关注点并将它们提取到函数中。将行为抽象成函数允许你自由地更改该函数计算结果的方式，只要输入和返回数据类型保持不变。这意味着如果你发现了一个错误或更快速、更准确执行计算的方法，你可以替换该行为，而无需其他代码因此需要更改。这在你迭代软件时提供了灵活性。

#### 3.1.2\. 抽象就像洋葱

你在 图 3.2 中看到，工作流程中的每一步通常代表一些低级代码。然而，其中一些步骤，比如确定句子的语法结构，相当复杂。这样的复杂代码通常会从 *抽象层* 中受益；低级实用工具支持小的行为，而这些行为反过来又支持更复杂的行为。正因为如此，在大系统中编写和阅读代码常常像剥洋葱一样，一层层揭示出下面更小、更紧密的代码片段 (图 3.3)。

##### 图 3.3\. 抽象在复杂性的层次上工作。

![](img/f0066-02_alt.jpg)

重复使用的小而专注的行为位于底层，需要很少改变。随着你向外扩展，大概念、业务逻辑和复杂的移动部件会出现；由于需求的变化，它们更频繁地改变，但它们仍然使用较小的行为。

当你刚开始时，通常会写一个长程序，通过一系列步骤完成任务。这在进行原型设计时效果不错，但当有人需要阅读所有 100 行代码以确定他们需要在哪里进行更改或修复错误时，它就暴露了其维护性差的缺点。通过语言特性引入抽象可以使定位相关代码更容易。在 Python 中，函数、类和模块等特性有助于抽象行为。让我们看看使用 Python 中的函数如何帮助处理情感分析工作流程的前两个步骤。

当你在 列表 3.1 中处理代码时，你可能会注意到它做了两次类似的工作——将字符串分割成句子和每个句子中的单个单词的工作相当相似。每个步骤执行相同的操作，但输入不同。这通常是一个将行为分解为其自身函数的机会。

##### 列表 3.1\. 将段落分割成句子和标记的程序

```
import re

product_review = '''This is a fine milk, but the product
line appears to be limited in available colors. I
could only find white.'''                                    *1*

sentence_pattern = re.compile(r'(.*?\.)(\s|$)', re.DOTALL)   *2*
matches = sentence_pattern.findall(product_review)           *3*
sentences = [match[0] for match in matches]                  *4*

word_pattern = re.compile(r"([\w\-']+)([\s,.])?")            *5*
for sentence in sentences:
    matches = word_pattern.findall(sentence)
    words = [match[0] for match in matches]                  *6*
    print(words)
```

+   ***1* 产品评论作为字符串**

+   ***2* 匹配以句号结尾的完整句子**

+   ***3* 在评论中找到所有句子**

+   ***4* findall 返回 (句子，空白) 对的列表**

+   ***5* 匹配单个单词**

+   ***6* 对于每个句子，获取所有单词**

你可以看到，找到`句子`和`单词`的工作是相似的，匹配的模式是其区分特征。还有一些后勤工作也需要处理，比如处理`findall`的输出，这些都会使代码变得杂乱。乍一看，这段代码的意图可能并不明显。

|  |
| --- |

##### 注意

在现实的自然语言处理中，分割句子和单词是困难的，实际上非常困难，以至于解析它们的软件通常使用*概率模型*来确定结果。概率模型使用大量的输入测试数据来确定特定结果的可能正确性。结果可能并不总是相同的！自然语言是复杂的，当我们试图让计算机理解它们时，这一点就显现出来了。

|  |
| --- |

抽象如何帮助提高句子解析？借助 Python 函数的一点点帮助，你可以简化这一点。在下面的列表中，模式匹配被抽象成`get_matches_for_pattern`函数。

##### 列表 3.2\. 重构句子解析

```
import re

def get_matches_for_pattern(pattern, string):              *1*
    matches = pattern.findall(string)
    return [match[0] for match in matches]

product_review = '...'

sentence_pattern = re.compile(r'(.*?\.)(\s|$)', re.DOTALL)
sentences = get_matches_for_pattern(                       *2*
    sentence_pattern,
    product_review,
)

word_pattern = re.compile(r"([\w\-']+)([\s,.])?")
for sentence in sentences:
    words = get_matches_for_pattern(                       *3*
        word_pattern,
        sentence
    )
    print(words)
```

+   ***1* 一个用于模式匹配的新函数**

+   ***2* 现在你可以让函数去做这项艰苦的工作。**

+   ***3* 你可以在需要时重用这个函数。**

在更新的解析代码中，更清楚地表明了审查被分解成几个部分。通过命名良好的变量和清晰简洁的`for`循环，这个过程的两阶段结构也变得清晰。后来查看这段代码的人将能够阅读主要代码，只有在好奇或想要更改它时才会深入研究`get_matches_for_pattern`的工作。抽象引入了清晰性和代码重用。

#### 3.1.3\. 抽象是一种简化器

我想强调的是，抽象有助于使代码更容易理解；它通过将某些功能的复杂性隐藏起来直到你想要了解更多来实现这一点。这是一种在编写技术文档以及设计用于与代码库交互的接口时使用的技巧。

理解代码就像理解一本书中的一段文字。一段文字有许多句子，这些句子就像代码的行。在任何给定的句子中，你可能会遇到一个你不熟悉的单词。在软件中，这可能是执行新或不同操作的一行代码。当你在这类书籍中找到这些单词时，你可能会在字典中查找它们。在处理长时间程序时，唯一的等效方法是勤奋地注释代码。

解决这个问题的一种方法是将相关的代码片段抽象成函数，这些函数清楚地说明了它们的功能。你在列表 3.1 和 3.2 中看到了这一点。函数`get_matches_for_pattern`从字符串中获取给定模式的匹配项。然而，在更新之前，这段代码的意图并不那么清晰。

|  |
| --- |

##### 小贴士

在 Python 中，你可以使用*文档字符串*为模块、类、方法或函数添加额外的上下文。文档字符串是这些结构开头附近的一些特殊行，可以告诉读者（以及一些自动化软件）代码的行为。你可以在维基百科上了解更多关于文档字符串的信息（[`en.wikipedia.org/wiki/Docstring`](https://en.wikipedia.org/wiki/Docstring)）。

| |
| --- |

抽象减少了*认知负荷*，即你的大脑思考或记住某件事所需的努力，这样你就可以花时间确保你的软件做它需要做的事情！

#### 3.1.4\. 分解实现抽象

正如我在第二章中提到的，分解是将某物分解为其组成部分的过程。在软件中，这意味着做你之前看到的那种事情：将执行单一功能的代码部分分离成函数。实际上，这也与第一章中关于设计和工作流程的讨论有关。这里的共同主题是，用小部分协同工作的软件通常比用一大块写出的软件更容易维护。你已经看到这可以有助于减少认知负荷并使代码更容易理解。图 3.4 展示了如何将一个庞大的系统分解成可实现的任务。

##### 图 3.4\. 将分解成细粒度组件有助于理解。

![](img/f0069-01_alt.jpg)

看看这些块是如何从左到右变得越来越小的吗？试图一次性用一块大东西（如左侧所示）来构建一些东西就像把你的整个房子装进一个货柜里。像右侧那样构建东西就像把你的房子的每个房间组织成你可以携带的小盒子。分解帮助你以小步骤处理大概念。

### 3.2\. 封装

*封装*是面向对象编程的基础。它将分解推进了一步：而分解将相关的代码组合成函数，封装将相关的函数和数据组合成更大的结构。这个结构充当对外界的屏障（或胶囊）。Python 中有哪些结构可用？

#### 3.2.1\. Python 中的封装结构

通常，Python 中的封装是用类来完成的。在类中，函数变成*方法*；方法类似于函数，但它们包含在类中，并且通常接收一个输入，这个输入要么是类的实例，要么是类本身。

在 Python 中，*模块*也是一种封装形式。模块甚至比类更高层次；它们将多个相关的类和函数组合在一起。例如，处理 HTTP 交互的模块可以包含用于请求和响应的类，以及用于解析 URL 的实用函数。你遇到的绝大多数*.py 文件都可以被认为是模块。

Python 中可用的最大封装是*包*。包将相关的模块封装到目录结构中。包通常在 Python 包索引（PyPI）上分发，供他人安装和重用。

看一下图 3.5，注意购物车片段被分解成不同的活动。它们也是独立的；它们在执行任务时互不依赖。活动之间的任何合作都是在更高的购物车级别上协调的。购物车本身在电子商务应用内部是独立的；它所需的信息将被传递给它。你可以将封装的代码想象成一个有城堡墙围绕的地方，其中函数和方法是进入或离开的吊桥。

##### 图 3.5\. 通过将系统分解成小部分，你可以将行为和数据封装成独立的片段。封装鼓励你减少任何给定代码部分的职责，帮助你避免复杂的依赖。

![图片](img/f0070-01.jpg)

你认为这些片段中的哪一个会是

+   方法？

+   类？

+   模块？

+   包？

三个最小的片段——计算税费、计算运费和减去折扣——很可能是代表购物车的类中的方法。电子商务系统似乎有足够的功能可以成为一个包，因为购物车只是该系统的一部分。包内的不同模块可以根据它们之间的相关性紧密程度而出现。但它们如果各自被城堡墙包围，它们是如何一起工作的呢？

#### 3.2.2\. Python 中的隐私期望

许多语言通过引入*隐私*的概念来形式化封装的“城堡墙”方面。类可以有*私有*的方法和数据，这些方法和数据只能由类的实例访问。这与*公共*的方法和数据形成对比，公共方法和数据通常被称为类的*接口*，因为这是其他类与之交互的方式。

Python 没有真正的私有方法或数据支持。相反，它遵循一个信任开发者会做正确事情的理念。尽管如此，在这个领域，一个常见的约定确实有所帮助。旨在类内部使用但不在类外部使用的方法和变量通常以下划线开头。这为未来的开发者提供了一个提示，即特定的方法或变量不是作为类公共接口的一部分。第三方包通常在其文档中明确指出，这些方法可能会随着版本的更新而改变，不应被明确依赖。

在 第二章 中，你学习了类之间的耦合，以及松耦合是期望的状态。一个特定的类从另一个类依赖的方法和数据越多，它们之间的耦合就越大。当一个类依赖于另一个类的 *内部* 时，这种情况会加剧，因为这意味着大多数类不能在孤立的情况下进行改进，否则有破坏其他代码的风险。

抽象和封装通过将相关的功能组合在一起并隐藏对其他人无关的部分来共同工作。这有时被称为“信息隐藏”，它允许类的内部（或系统总体）快速变化，而无需其他代码以相同的速度变化。

### 3.3\. 尝试一下

我想让你现在练习一下封装。假设你正在编写代码来问候新顾客进入在线商店。问候语能让顾客感到受欢迎，并给他们留下继续停留的动机。编写一个包含单个类 `Greeter` 的问候模块，该类有三个方法：

1.  `_day(self)`—返回当前日期（例如，星期日）

1.  `_part_of_day(self)`—如果当前小时在中午 12 点之前，则返回“morning”，如果当前小时是中午 12 点或之后但不到下午 5 点，则返回“afternoon”，从下午 5 点开始返回“evening”

1.  `greet(self, store)`—给定商店名称 `store` 和前两个方法的输出，打印一个类似以下格式的消息

```
     Hi, welcome to <store>!
     How’s your <day> <part of day> going?
     Here’s a coupon for 20% off!
```

`_day` 和 `_part_of_day` 方法可以表示为私有（以一个下划线开头命名），因为 `Greeter` 类唯一需要公开的功能是 `greet`。这有助于封装 `Greeter` 类的内部结构，使其唯一公开的关注点是执行问候本身。

| |
| --- |

##### 小贴士

你可以使用 `datetime.datetime.now()` 获取当前的日期时间对象，使用 `.hour` 属性获取一天中的时间，使用 `.strftime('%A')` 获取当前星期。

| |
| --- |

结果如何？你的解决方案应该类似于以下示例。

##### 列表 3.3\. 为在线商店生成问候信息的模块

```
from datetime import datetime

class Greeter:
    def __init__(self, name):
        self.name = name

    def _day(self):                            *1*
        return datetime.now().strftime('%A')

    def _part_of_day(self):                    *2*
        current_hour = datetime.now().hour

        if current_hour < 12:
            part_of_day = 'morning'
        elif 12 <= current_hour < 17:
            part_of_day = 'afternoon'
        else:
            part_of_day = 'evening'

        return part_of_day

    def greet(self, store):                    *3*
        print(f'Hi, my name is {self.name}, and welcome to {store}!')
        print(f'How\'s your {self._day()} {self._part_of_day()} going?')
        print('Here\'s a coupon for 20% off!')

    ...
```

+   ***1* 格式化日期时间以获取当前星期名称**

+   ***2* 根据当前小时确定一天中的时段**

+   ***3* 使用所有计算出的位打印问候语**

`Greeter` 打印所需的问候信息，所以一切都很顺利，对吧？不过，如果你仔细观察，会发现 `Greeter` 知道如何做得太多。`Greeter` 应该只负责问候人们；它不应该负责确定星期几以及现在是白天哪个时段！封装并不理想。你该怎么办呢？

#### 3.3.1\. 重构

封装和抽象通常是迭代过程。随着你编写更多的代码，之前有意义的结构可能会显得笨拙或强制。我向你保证，这是完全自然的。如果你觉得代码在跟你作对，这可能意味着是时候进行*重构*了。重构代码意味着更新其结构，使其更有效地满足你的需求。当你重构时，你通常会需要改变你表示行为和概念的方式。移动数据和实现是改进代码的必要部分。这有点像每隔几年就重新布置客厅，以适应你当前的心情。

现在重构你的`Greeter`代码，将获取关于日期和时间的函数从`Greeter`类中移出，并在模块内创建它们作为独立的函数。

当这些函数作为方法时，它们从未使用过`self`参数，所以它们看起来几乎一样，只是没有这个参数：

```
def day():
    return datetime.now().strftime('%A')

def part_of_day():
    current_hour = datetime.now().hour

    if current_hour < 12:
        part_of_day = 'morning'
    elif 12 <= current_hour < 17:
        part_of_day = 'afternoon'
    else:
        part_of_day = 'evening'

    return part_of_day
```

然后`Greeter`类可以通过直接引用这些函数来调用它们，而不是使用`self.`前缀：

```
class Greeter:
    ...

    def greet(self, store):

        print(f'Hi, my name is {self.name}, and welcome to {store}!')
        print(f'How\'s your {day()} {part_of_day()} going?')
        print('Here\'s a coupon for 20% off!')
```

现在的`Greeter`类只知道它需要制作问候语所需的信息，无需担心获取这些信息的细节。另外，如果需要的话，`day`和`part_of_day`函数也可以在其他地方使用，而无需引用`Greeter`类。这真是一举两得！

最终，你可能会开发更多与日期时间相关的功能，这时将所有这些功能重构到它们自己的模块或类中可能是有意义的。我通常等到几个函数或类呈现清晰的关联关系时才这样做，但有些开发者喜欢从一开始就严格保持事物分离。

### 3.4. 编程风格也是一种抽象

在过去的几年中，许多编程风格（或*范式*）已经变得流行，通常是从特定的商业领域或用户群体中产生的。Python 支持几种风格，它们以自己的方式是抽象的。记住，抽象是将概念存储起来以便容易消化的行为。每种编程风格以不同的方式存储信息和行为。没有一种风格是“正确”的，但有些在解决特定问题时比其他风格更好。

#### 3.4.1. 过程式编程

我在本章和前几章中讨论并展示了一些*过程式编程*的例子。过程式软件更喜欢使用*过程调用*来操作，我们倾向于称之为“函数”。这些函数没有被封装到类中，因此它们通常只依赖于它们的输入，偶尔也依赖于一些全局状态。

```
NAMES = ['Abby', 'Dave', 'Keira']

def print_greetings():                       *1*
    greeting_pattern = 'Say hi to {name}!'
    nice_person_pattern = '{name} is a nice person!'
    for name in NAMES:
        print(greeting_pattern.format(name=name))
        print(nice_person_pattern.format(name=name))
```

+   ***1* 仅依赖于名称的独立函数**

如果你相当新于编程，这种风格可能会让你感到熟悉，因为它是一个常见的起点。从一个长过程到调用几个函数的过程感觉更自然，因此这是一个很好的教学方法。过程式编程的优点与在 3.1.4 节 中讨论的优点有很大重叠，因为过程式编程非常重视函数。

#### 3.4.2\. 函数式编程

函数式编程 *听起来* 会和过程式编程一样——*函数* 就在名字中！但尽管函数式编程确实非常依赖函数作为抽象的形式，但思维模型却相当不同。

函数式语言要求你将程序视为函数的组合。例如，`for` 循环被操作列表的函数所取代。在 Python 中，你可能会写成以下这样：

```
numbers = [1, 2, 3, 4, 5]
for i in numbers:
    print(i * i)
```

在函数式语言中，你可能写成这样：

```
print(map((i) => i * i, [1, 2, 3, 4, 5]))
```

在函数式编程中，函数有时接受其他函数作为参数或作为结果返回。这在前面的代码片段中可以看到；`map` 接受一个接受一个参数并将其自身相乘的匿名函数。

Python 有许多函数式编程工具；其中许多可以通过内置关键字使用，其他则来自内置模块，如 functools 和 itertools。尽管 Python *支持* 函数式编程，但这并不是首选的方法。函数式语言的一些常见特性，如 `reduce` 函数，已经被移动到 functools。

许多人认为，使用命令式 Python 方式执行这些操作更清晰。使用函数式 Python 功能的样子如下：

```
from functools import reduce

squares = map(lambda x: x * x, [1, 2, 3, 4, 5])
should = reduce(lambda x, y: x and y, [True, True, False])
evens = filter(lambda x: x % 2 == 0, [1, 2, 3, 4, 5])
```

在 Python 中，首选的做法如下：

```
squares = [x * x for x in [1, 2, 3, 4, 5]]
should = all([True, True, False])
evens = [x for x in [1, 2, 3, 4, 5] if x % 2 == 0]
```

尝试每种方法，并在之后打印变量。你会发现它们产生相同的结果；这取决于你使用哪种你认为是最容易理解的风格。

我喜欢的 Python 函数式特性之一是 `functools.partial`。这个函数允许你从一个现有的函数中创建一个新的函数，并设置一些原始函数的参数。这有时比编写一个调用原始函数的新函数更清晰，尤其是在通用函数表现得像具有特定名称的函数的情况下。在将数字提高到幂的情况下，`x` 的平方通常称为 `x` 的 *平方*，而 `x` 的立方通常称为 `x` 的 *立方*。你可以在 Python 中使用 `partial` 辅助函数看到这是如何工作的：

```
from functools import partial

def pow(x, power=1):
    return x ** power

square = partial(pow, power=2)  *1*
cube = partial(pow, power=3)    *2*
```

+   ***1* 一个新的函数，square，其行为类似于 pow(x, power=2)**

+   ***2* 一个新的函数，cube，其行为类似于 pow(x, power=3)**

使用熟悉的名字来表示行为对于那些稍后阅读你的代码的人来说非常有帮助。

函数式编程如果使用得当，与过程式编程相比可以提供许多性能优势，使其在数学和数据模拟等计算密集型领域非常有用。

#### 3.4.3\. 声明式编程

*声明式编程*关注于声明任务的参数，而不指定如何完成它。完成任务的具体细节大部分或全部从开发者那里抽象出来。当你需要重复执行一个高度参数化的任务，而参数只有细微变化时，这很有用。通常这种编程风格是通过*领域特定语言*（DSLs）实现的。DSLs 是针对特定任务集高度专业化的语言（或类似语言的标记）。HTML 就是一个这样的例子；开发者可以描述他们想要创建的页面结构，而不必说明浏览器应该如何将`<table>`转换为屏幕上的行和字符。另一方面，Python 是一种*通用语言*，可用于许多目的，并需要开发者的指导。

当你的软件允许用户执行高度重复的任务时，例如将代码翻译到另一个系统（SQL、HTML 等）或创建多个类似对象以供重复使用时，可以考虑探索声明式编程。

Python 中声明式编程的一个广泛应用的例子是 plotly 包。Plotly 允许你通过描述你想要的图表类型来创建图表。来自 plotly 文档（[`plot.ly/python/`](https://plot.ly/python/)）的一个例子如下：

```
import plotly.graph_objects as go

trace1 = go.Scatter(                            *1*
    x=[1, 2, 3],                                *2*
    y=[4, 5, 6],                                *3*
    marker={'color': 'red', 'symbol': 104},     *4*
    mode='markers+lines',                       *5*
    text=['one', 'two', 'three'],               *6*
    name='1st Trace',
)
```

+   ***1* 声明构建散点图的意图**

+   ***2* 声明 x 轴数据的形状**

+   ***3* 声明 y 轴数据的形状；易于与 x 轴比较**

+   ***4* 声明线条标记的外观**

+   ***5* 声明在图中将使用标记和线条**

+   ***6* 声明每个标记的工具提示文本**

这设置了图表的数据以及视觉特性。每个期望的结果都是*声明*的，而不是通过程序性添加。

为了比较，想象一个程序性的方法。你不会向单个函数或类提供多个配置数据片段，而是将每个配置步骤作为更长过程的一个独立行来执行：

```
trace1 = go.Scatter()
trace1.set_x_data([1, 2, 3])         *1*
trace1.set_y_data([4, 5, 6])
trace1.set_marker_config({'color': 'red', 'symbol': 104, 'size': '10'})
trace1.set_mode('markers+lines')
...
```

+   ***1* 每条信息都通过方法显式设置。**

当用户需要执行大量配置时，声明式风格可以提供一个更简洁的接口。

### 3.5\. 类型、继承和多态

当我这里提到*类型*时，我不是指键盘上的输入。一种语言的类型，或类型系统，是它选择如何管理变量数据类型的方式。有些语言在编译时检查数据类型。有些在运行时检查。有些语言将`x = 3`的数据类型推断为整数，而有些则要求显式地声明`int x = 3`。

Python 是一种*动态类型*语言，这意味着它在运行时确定其数据类型。它还使用一种称为*鸭子类型*的系统，其名称来源于习语，“如果它像鸭子走路，如果它像鸭子嘎嘎叫，那么它一定是一只鸭子。”与许多语言会在程序引用类实例上的未知方法时无法编译不同，Python 会在执行期间始终尝试调用该方法，如果实例的类上不存在该方法，则会引发一个`AttributeError`。通过这种机制，Python 可以实现一定程度的多态性，这是一种编程语言特性，其中不同类型的对象通过一致的方法名提供专门的行为。

在面向对象编程的兴起时期，有一个竞赛是尝试将完整的系统建模为继承类层的级联。`ConsolePrinter`继承自`Printer`，`Printer`继承自`Buffer`，`Buffer`继承自`BytesHandler`，依此类推。其中一些层次结构是有意义的，但许多导致了难以更新的刚性代码。试图进行一个更改可能会导致整个树形结构从上到下或从下到上产生巨大的连锁反应。

现在，偏好已经转向将行为*组合*到对象中。*组合*是分解的逆过程；将功能片段组合在一起以实现一个完整的概念。图 3.6 对比了更严格的继承结构与由许多特性组成的对象结构。狗是一种四足动物，是一种哺乳动物，也是一种犬科动物。使用继承，你会被迫从这些类别中创建一个层次结构。所有犬科动物都是哺乳动物，这似乎是合理的，但并非所有哺乳动物都是四足动物。组合使你摆脱了层次结构的限制，同时仍然提供了两个事物之间相关性的概念。

##### 图 3.6\. 继承与组合

![](img/f0078-01_alt.jpg)

组合通常是通过一种称为*接口*的语言特性来完成的。接口是对特定类必须实现的方法和数据的形式定义。一个类可以实现多个接口，以表明它具有这些接口行为的并集。

Python 缺少接口。哦，不！如何避免深层继承层次结构？幸运的是，Python 通过鸭子类型系统和*多重继承*实现了这一点。与许多静态类型语言只允许一个类从另一个类继承不同，Python 可以支持从任意数量的类继承。可以使用这种机制构建类似于接口的东西，在 Python 中通常被称为*mixin*。

假设你想创建一个可以说话和打滚的狗的模型。你知道你最终会想要为其他也能做特技的动物建模，所以为了将这些行为变成类似接口的东西，你可以用 `Mixin` 后缀来明确你的意图。有了这些行为混入，你将能够创建一个 `Dog` 类，它可以 `speak` 和 `roll_over`，如下所示，同时有自由让未来的动物使用相同的方法 `speak` 或 `roll_over`。

##### 列表 3.4\. 多重继承提供类似接口的行为

```
class SpeakMixin:                            *1*
    def speak(self):
        name = self.__class__.__name__.lower()
        print(f'The {name} says, "Hello!"')

class RollOverMixin:                         *2*
    def roll_over(self):
        print('Did a barrel roll!')

class Dog(SpeakMixin, RollOverMixin):        *3*
    pass
```

+   ***1* 说话行为被封装在 SpeakMixin 中以展示其可组合性。**

+   ***2* RollOverMixin 中的打滚行为也是可组合的。**

+   ***3* 你的狗可以说话，打滚，以及你教给它的任何其他东西。**

现在 `Dog` 已经从一些混入中继承，你可以检查你的狗是否知道一些特技：

```
dog = Dog()
dog.speak()
dog.roll_over()
```

你应该看到以下输出：

```
The dog says, "Hello!"
Did a barrel roll!
```

狗知道英语的事实令人怀疑，但除此之外，一切正常。我们将在第七章 chapters 7 和第八章 8 中更深入地探讨继承和一些相关概念，所以请耐心等待！

### 3.6\. 识别错误抽象

将抽象应用于新代码和识别现有代码中的抽象不工作几乎同样有用。这可能是因为新代码已经证明该抽象不适合所有用例，或者你可能看到一种用不同范式使代码更清晰的方法。无论哪种情况，花时间关心代码是一项他人会感激的任务，即使他们没有明确意识到这一点。

#### 3.6.1\. 方块插在圆孔里

正如我所说的，抽象应该被利用来确保事情更清晰、更容易。如果一个抽象让你不得不弯腰驼背才能让某件事工作，考虑更新它以消除摩擦或完全用新方法替换它。我试图用现有的东西使新代码工作，结果发现改变环境比适应它更容易。这里的权衡是时间和精力，包括重写代码和确保它仍然工作。然而，你前期投入的时间可能会在长远上节省大家的时间。

如果第三方包的接口导致摩擦，而你又没有时间或精力去更新他们的代码，你总是可以考虑为你的代码创建一个围绕该接口的抽象。这在软件中通常被称为*适配器*，我把它比作在另一个国家使用机场旅行插头。你当然不能改变法国的电源插座（至少会有人生气），而且你也没有为你的设备准备法国插头。所以即使旅行插头要价 48 欧元和你的第一个孩子，但它比为三四个不同的设备寻找和购买法国电源供应要便宜得多。在软件中，你可以创建自己的适配器类，它具有程序期望的接口，每个方法中的代码都会在幕后调用不兼容的第三方对象。

#### 3.6.2. 聪明反被聪明误

我一直在谈论编写流畅的代码，但过于聪明的解决方案也可能很痛苦。如果这样的解决方案提供了太多的魔法而不是足够的粒度，你可能会发现其他开发者会创建自己的解决方案来完成工作，从而抵消了你提供单一工作实现的努力。健壮的软件必须权衡用例的频率和影响，以确定哪些需要适应；常见用例应该尽可能平滑，而罕见用例如果需要，可以是笨拙的或明确不支持。你的解决方案应该“足够聪明”，这是一个公认很难达到的目标。

话虽如此，如果某件事感觉不自然或笨拙，给它一些时间。如果过了一段时间后它仍然感觉不自然或笨拙，问问别人他们是否同意。如果他们说不同意，但*仍然*感觉不自然或笨拙，那么它可能确实是不自然或笨拙的。用抽象让世界变得更好一点吧！

### 摘要

+   抽象是推迟代码必要理解的一种工具。

+   抽象有多种形式：分解、封装、编程风格以及继承与组合。

+   每种抽象方法都有用，但上下文和使用范围是重要的考虑因素。

+   重构是一个迭代过程；曾经有效的抽象可能需要稍后重新审视。

## 第四章. 为高性能设计

*本章涵盖*

+   理解时间和空间复杂度

+   测量你代码的复杂性

+   在 Python 中选择不同活动的数据类型

一旦你编写了工作的代码，通常还需要做额外的工作。你需要你的代码不仅完成它的任务，而且要快速完成。你的代码的*性能*是指它如何有效地利用资源，如内存和时间。在可接受水平上运行的软件，意味着它有效地利用资源，并在期望的时间内响应任务，被称为*性能良好*。

软件性能每天都会影响现实世界的人们，无论他们是在尝试将最新的自拍照上传到 Instagram，还是在进行实时市场分析以挑选股票。软件应该有多高性能通常取决于用户的感知。如果某件事*感觉*是瞬间的，它可能已经足够快了。

软件性能也会影响最终结果。如果你的软件需要你在磁盘或数据库中存储某些东西，最小化所需的存储量可以为你节省金钱。如果软件运行得更快，那么能够提供盈利决策信息的软件可以为你赚取更多金钱。性能对现实世界有实际影响。

|  |
| --- |

**人类感知**

人类通常将超过 100 毫秒的变化感知为瞬间的。如果他们点击一个按钮，屏幕在 50 毫秒内做出响应，他们会感到满意。当响应速度超过 100 毫秒时，人们开始注意到延迟。

对于下载大文件等长时间运行的活动，延迟有时是无法避免的。在这些情况下，准确的进度更新很重要，因为它们改变了*感知*进度，使其感觉更快。

|  |
| --- |

### 4.1. 跨越时空

如果你阅读有关高性能软件的内容，你可能会遇到*时间复杂度*和*空间复杂度*这样的短语。这些术语听起来像是直接来自量子力学或天体物理学，但它们在软件领域也有其位置。

时间复杂度和空间复杂度是衡量你的软件随着输入增长所需的更多执行时间、内存或磁盘存储的量。你的软件消耗时间或空间越快，其复杂度就越高。

复杂度并不是要成为一个*精确*的定量测量；相反，它帮助你定性理解你的软件在最坏情况下将有多快和多大规模。在本节中，我将帮助你建立对复杂度测量的直觉，以便你可以在工作中提高性能。然而，确定软件复杂度有一个正式的过程，我稍后会提到。

#### 4.1.1. 复杂度有点复杂

我不会在这方面拐弯抹角：测量复杂度可能很困难，有时也令人困惑。在学校时，这对我来说并没有太多意义——我现在所知道的一切都是通过反复的实际应用学到的。准备好自己也要这样做。

复杂度的确定是通过一种称为*渐近分析*的过程来进行的，它涉及观察代码并确定其最坏情况性能的界限。

|  |
| --- |

##### 注意

请记住，复杂度测量是用来对比完成特定任务的不同方法的；它们对于比较无关的任务并不那么有用。例如，比较两个排序数字列表的算法是有用的，但你不能将列表排序算法与搜索树进行比较。确保你比较的是苹果对苹果。

|  |
| --- |

在渐近分析中使用的符号一开始可能看起来很神秘，但它有一个简单的英文翻译。你通常会看到用*大 O 符号*表示的复杂度，这表示正在分析的代码的最坏情况性能。大 O 符号看起来像*O(n*²*)*——通常读作“n 的平方阶”——其中*n*是输入数量，*n*²是复杂度。这是“代码运行所需的时间与输入数量的平方成正比”的简写，如图 4.1 所示。*O(n*²*)*比写出来要快得多。我将在本章的其余部分更多地使用大 O 符号。

##### 图 4.1\. *O*(*n*²)是大 O 符号的简写，表示*y*与*x*²的关系。

![](img/f0083-01.jpg)

#### 4.1.2\. 时间复杂度

*时间复杂度*是衡量你的代码相对于其输入执行任务速度的度量。随着输入数量的增加，时间复杂度告诉你代码将以多快的速度变慢。这可以帮助你推理随着输入规模的增加，任务应该花费多长时间。

##### 线性

线性复杂度是代码中出现最频繁的复杂度之一。这种复杂度之所以被称为线性，是因为将输入数量与时间的关系绘制成图会产生一条直线。如果你回想一下数学中直线的方程，*y* = *mx* + *b*，你可以将*x*视为输入数量，将*y*视为程序执行所需的时间。无论输入如何，你的程序可能都有一些开销（方程中的*b*，或截距），并且每个额外的输入都会增加一些执行时间（*m*，或斜率）。这如图 4.2 所示。

##### 图 4.2\. 可视化线性复杂度的任务

![](img/f0083-02.jpg)

线性复杂度在软件中很常见，因为许多操作需要对列表中的每个项目执行一些任务：打印姓名列表、求整数列表的和等等。随着列表的增长，计算机需要花费的时间也会成比例增长。求 1000 个整数的和大约需要的时间是求 2000 个整数和所需时间的一半。对于某些数量的项目，*n*，这些活动与*n*线性，或者在大的 O 符号中，*O*(*n*)。

你可以通过寻找`for`循环来在 Python 中找到可能是*O*(*n*)的代码。对列表、集合或其他序列的单个循环很可能是线性的：

```
names = ['Aliya', 'Beth', 'David', 'Kareem']
for name in names:
    print(name)
```

即使你在循环内部执行多个步骤，这也依然成立：

```
names = ['Aliya', 'Beth', 'David', 'Kareem']
for name in names:
    greeting = 'Hi, my name is'
    print(f'{greeting} {name}')
```

即使你在同一个列表上循环固定次数，这依然成立：

```
names = ['Aliya', 'Beth', 'David', 'Kareem']
for name in names:
    print(f'This is {name}!')

message = 'Let\'s welcome '
for name in names:
    message += f'{name} '
print(message)
```

尽管你在姓名列表上循环了两次，但再次从直线的方程的角度来考虑。第一个循环每个项目需要一些时间，*f*，第二个循环每个项目需要一些时间，*g*。直线方程可能类似于*y* = *fx* + *gx* + *b*，这相当于*y* = (*f* + *g*)*x* + *b*。即使它是一条更陡的线，它仍然是一条线。

这就是渐近分析中“渐近”部分的作用。尽管特定的活动可能是*陡峭的线性*，但如果输入足够多，其他更复杂的操作仍然可以超过它，如图 4.3 所示。图 4.3。

##### 图 4.3\. 大规模的高阶复杂度

![](img/f0084-01_alt.jpg)

##### 与平方成正比

另一种时间复杂度是与输入的平方成正比（*O*(*n*²)）。这种情况出现在，对于列表中的每个项目，你需要查看列表中的其他每个项目时。随着输入的增加，你的代码必须遍历额外的项目，但它还需要在每次迭代中遍历这些额外的项目。执行时间的增加是成倍的。

你可以通过 Python 代码中嵌套循环的存在来发现这一点。以下代码检查列表中是否有任何重复项：

```
def has_duplicates(sequence):
    for index1, item1 in enumerate(sequence):        *1*
        for index2, item2 in enumerate(sequence):    *2*
            if item1 == item2 and index1 != index2:  *3*
                return True
    return False
```

+   ***1* 外循环遍历序列中的每个元素。**

+   ***2* 内循环再次遍历每个元素，对于外循环中的每个元素。**

+   ***3* 检查两个元素是否具有相同的值，但不是序列中的相同特定元素**

*O*(*n*²)是此代码的*最坏情况*，因为即使只有最后的项目是重复的，或者没有重复项存在，代码仍然必须遍历所有输入才能完成。如果前两个项目是重复的，代码将会快得多，因为它可以立即停止，但检查最坏情况对于更好地了解代码的能力是有用的。大 O 符号总是测量代码的最坏情况复杂度，出于这个原因。

| |
| --- |

**附加符号**

有时，计算不仅是最坏情况，还有平均情况和最好情况是有用的。大θ（大Ω）符号用于最好情况分析，而大θ（大Θ）符号用于表示上界和下界具有指定的复杂度。通常这些可以帮助你从多个选择中选出最适合你想要完成的事情的方法。许多算法的复杂度可以通过在线搜索找到，例如搜索“quicksort 的复杂度”。你还可以在 Python 文档中找到一些常见操作的时空复杂度（[`wiki.python.org/moin/TimeComplexity`](https://wiki.python.org/moin/TimeComplexity)）。

| |
| --- |

##### 常数时间

理想复杂度是常数时间（*O*(1)），它不依赖于输入的大小。没有什么比常数时间更好，因为这要求软件随着输入的增长而*加速*！Python 中的一些数据类型实现了常数时间，我将在稍后详细介绍。

一些通常会是线性（或更差）的问题，在前期计算后可以变成常数。这个初始计算本身可能不是常数，但如果它允许许多后续步骤变成常数，那么这可以是一个很好的权衡。

#### 4.1.3\. 空间复杂度

就像时间复杂度一样，*空间复杂度*是衡量你的代码随着输入增长如何使用磁盘空间或内存的度量。然而，空间复杂度很容易被忽视，因为它并不总是直接观察到的。有时，不高效的磁盘空间使用只有在收到提示说你的电脑上没有剩余磁盘空间时才会显现出来。在编写代码时考虑空间是一个好习惯，这样你就不会耗尽资源。

|  |
| --- |

**垃圾清理工**

另一个使空间复杂度在 Python 中更困难的事情是，你通常不自己管理内存。在某些语言中，你必须显式地分配和释放内存，这迫使你管理代码如何使用资源。Python 使用自动*垃圾*回收，这释放了运行程序不再使用的对象占用的内存。

|  |
| --- |

##### 内存

程序使用过多内存的常见方式是在不需要的情况下将大型数据文件完全读入内存。假设你有一个包含每个活着的人及其最喜欢的颜色的文本文件。你想要知道喜欢每种颜色的人数。你可能会考虑将整个文件作为一个行列表读取并操作该列表：

```
color_counts = {}

with open('all-favorite-colors.txt') as favorite_colors_file:
    favorite_colors = favorite_colors_file.read().splitlines()   *1*

for color in favorite_colors:
    if color in color_counts:
        color_counts[color] += 1
    else:
        color_counts[color] = 1
```

+   ***1* 将整个文件读入行列表**

地球上有很多人。即使文件只包含一列最喜欢的颜色，并且每一行使用 1 字节的数据，该文件的大小也仍然是超过 7 GB。你可能机器上有这么多内存，但任务并不要求你一次性获取所有行信息。

在 Python 中，你可以通过`for`循环逐行读取文件，并且每次循环迭代中，下一行将*替换*内存中的当前行。尝试更新代码，每次只从文件中读取一行，并在获取所需内容后返回。

```
color_counts = {}

with open('all-favorite-colors.txt') as favorite_colors_file:
    for color in favorite_colors_file:                       *1*
        color = color.strip()                                *2*

        if color in color_counts:
            color_counts[color] += 1
        else:
            color_counts[color] = 1
```

+   ***1* 一次只读取一行**

+   ***2* 从每行中移除尾随换行符**

通过逐行读取并在获取所需内容后丢弃它们，你的内存使用量将仅达到文件中最长行的高度。这要好得多！空间复杂度从*O*(*n*)降低到*O*(1)。

##### 磁盘空间

我过去在长期运行的应用程序中遇到过磁盘空间问题。这些问题有时很难发现，因为它们并不总是立即引起问题。可能需要几周或几个月，你才会耗尽磁盘空间，这可能是由于你的程序每次写入少量数据，或者简单地因为你有大量的存储空间。

许多大型网络应用程序会发出它们的日志，以便进行调试或分析。如果你在代码中引入了一个在生产环境中每分钟被调用 1,000 次的日志语句，这可能会迅速消耗磁盘空间。你可能想删除该行，将其移动到调用频率较低的地方，或者改进存储日志的策略。

寻找将方法从高阶复杂性转换为低阶复杂性的机会，几乎总是比试图从特定的代码行中挤出性能提升要有效得多。使用复杂性分析来了解这些机会在您的软件中的位置。继续阅读，了解您如何使用 Python 内置的一些功能来利用这些机会。

### 4.2\. 性能和数据类型

虽然您的代码应该考虑到时间和空间复杂度，但它最终将建立在 Python 现有的数据类型之上。以下几节涵盖了多个用例，以及最适合它们的数据类型。

#### 4.2.1\. 常数时间的数据类型

记住，理想性能是常数时间，不会随着输入数量的增加而增加。Python 的`dict`（字典）和`set`（集合）类型在添加、删除和访问项时表现出这种行为。它们在底层相当相似，主要区别在于*字典将键映射到值*，而*集合表示一组唯一的、单独的项*。遍历这两种数据类型中的项仍然是*O*(*n*)时间，因为它取决于对象中包含的项的数量。但是，获取特定项或检查特定项是否存在，无论项的总数是多少，都是快速的。

假设您现在对获取所有最喜欢的颜色的唯一集合感兴趣，以便检查是否有颜色没有被表示，而不是计数世界上最喜欢的颜色。您仍然可以像以前一样逐行读取文件，但您如何表示数据并检查特定颜色呢？

尝试表示数据并检查特定颜色。然后回到这里，将您的作品与以下列表进行比较，看看您做得如何。

##### 列表 4.1\. 使用 Python 的功能来最小化空间

```
all_colors = set()

with open('all-favorite-colors.txt') as favorite_colors_file:
    for line in favorite_colors_file:                        *1*
        all_colors.add(line.strip())                         *2*

print('Amber Waves of Grain' in all_colors)                  *3*
```

+   **1** 遍历文件仍然是 O(n)时间。

+   **2** 向集合中添加元素的时间复杂度为 O(1)，但空间复杂度为 O(n)。

+   **3** 集合的成员资格是一个 O(1)问题。

通过使用集合来保存文件中遇到的独特颜色列表，您可以在循环之后以常数时间（*O*(1)）检查集合中的特定颜色。

#### 4.2.2\. 线性时间的数据类型

Python 中的`list`数据类型主要表现出*O*(*n*)操作；在列表中确定成员资格或在列表的任意位置添加新项对于元素较多的列表来说较慢。从列表的*末尾*添加或删除元素需要*O*(1)时间。当存储的项无法唯一标识时，列表很有用。

`tuple`类型在性能上与`list`类似，关键区别在于元组创建后不能被更改。

#### 4.2.3\. 数据类型操作的空间复杂度

现在你已经熟悉了 Python 一些内置数据结构的时间复杂度，我将教你一些使用它们的技巧。我们之前看到的数据类型都是 *可迭代的*——支持对其内容进行迭代的对象（例如在 `for` 循环中）。对一组元素进行迭代的时间复杂度几乎总是 *O*(*n*)；如果有更多元素，遍历每个元素需要更多时间。但空间复杂度如何呢？

对于我们之前看到的数据类型，它们的全部内容都存储在内存中。如果一个列表有 10 个元素，它比只有一个元素的列表在内存中占用大约 10 倍的空间，如图 4.4 所示。这意味着它们的 *空间* 复杂度也是 *O*(*n*)。这可能会带来问题，就像将 76 亿条记录读入内存一样有问题。如果我们不需要一次性获取所有这些数据，我们可能能够找到一种更有效的方法。

##### 图 4.4\. 列表内存占用

![图片](img/f0089-01_alt.jpg)

进入 *生成器*。生成器是 Python 中的构造，一次产生一个值，直到下一个值被请求时才会暂停（图 4.5）。这很像你之前按行读取文件的方法。通过逐个产生值，生成器避免了将所有产生的值一次性存储在内存中。

##### 图 4.5\. 使用生成器节省空间

![图片](img/f0089-02_alt.jpg)

如果你之前在 Python 中使用过 `range` 函数，那么你已经使用过生成器了。`range` 接受指定你想要的范围边界的参数。如果 `range` 在内存中存储了范围的所有数字，那么像 `range(100_000_000)` 这样的代码很快就会耗尽你的可用内存。相反，`range` 只存储范围的 *bounds* 并逐个产生值。但这是如何实现的呢？

为了高效地使用空间，生成器使用了 Python 的 `yield` 关键字。在产生一个值之后，它们将执行权交回调用代码。所以 `yield` 产生一个值，然后交回执行权。

`yield` 与 Python 的 `return` 语句非常相似，但不同之处在于你可以在 `yield` 一个值之后执行操作。这可以用来为下一个你想要产生的值做准备。下面的列表展示了 `range` 在底层是如何工作的。注意 `yield` 关键字的使用以及 `yield` 之后 `current` 值的递增。

##### 列表 4.2\. 使用 `yield` 暂停并准备

```
def range(*args):
    if len(args) == 1:     *1*
        start = 0
        stop = args[0]
    else:
        start = args[0]
        stop = args[1]

    current = start

    while current < stop:
        yield current      *2*
        current += 1       *3*
```

+   ***1* 解析参数以确定范围的边界**

+   ***2* 逐个产生每个值**（one at a time））

+   ***3* 为下一个值执行必要的设置**

在这个实现中，你会看到一种模式，在生成器中会经常重复：

1.  执行生成所有值所需的主要设置。

1.  创建一个循环。

1.  在循环的每次迭代中产生一个值。

1.  更新循环下一次迭代的状。

现在尝试检查你的 `range` 生成器的值。例如，你可以使用 `list(range(5, 10))` 将其转换为列表。你还可以通过将 `range(5, 10)` 保存到一个变量中，并连续调用 `next(my_range)` 来逐个前进一个值。

现在你已经掌握了这个模式，我想让你编写你自己的生成器。你的生成器函数 `squares` 将接受一个整数列表，并产生每个整数的平方。试一试，然后回到以下列表中看看你的成果。

##### 列表 4.3\. 一个生成平方数的简短生成器

```
def squares(items):
    for item in items:
        yield item ** 2
```

`squares` 函数最终变得相当紧凑，因为没有需要设置或状态管理的事情要做。我也说过这个函数接受一个列表，但真正酷的是你可以传入另一个生成器。`squares(range (100_000_000))` 也可以正常工作。它将一次只存储范围中的一个项目和平方结果，从而节省更多的空间（如图 4.6 所示）。

##### 图 4.6\. 连锁生成器的内存使用情况

![图片](img/f0091-01_alt.jpg)

我建议尽可能使用生成器而不是列表，因为如果你需要，你可以通过编写 `list(range(10000))` 或 `list(squares([1, 2, 3, 4]))` 来从生成器中构建一个完整的列表。使用生成器可以节省内存，而且还可以节省时间，因为消耗生成器值的代码可能根本不需要所有的值。

|  |
| --- |

**延迟评估**

每次产生一个值，并且消耗代码可能不需要你能够产生的所有值，这种想法通常被称为 *延迟评估*。它被称为 *延迟* 是因为你想做尽可能少的工作，并且只有在你被明确要求这样做的时候。想象一下，每次生成器被要求 `yield` 一个值时，它都会发出夸张的叹息。

|  |
| --- |

### 4.3\. 让它工作，让它正确，让它快速

“先让它工作，再让它正确，最后让它快速”这句谚语来自极限编程的创始人肯特·贝克。从表面上看，这可能意味着你应该首先编写可工作的代码，*然后* 重新设计它以使其清晰简洁，最后 *然后* 使其具有性能。但我喜欢将这些规则看作是在编写代码的每次小迭代中采取的步骤。记住，设计、实现和重构都在编码的紧密循环中发生。

#### 4.3.1\. 让它工作

这正是开发者花费大量时间做的事情。你试图将问题陈述或想法转化为实现目标的代码。开发者（包括我自己）经常在重构或性能之前一直工作在问题上。这可以感觉像是一个鸡生蛋的问题：*如果“它”还没有完成，我怎么能让它快起来呢*？

就像分解对于软件本身是有用的，它作为分解目标为可管理块的工具也是很有用的。这些更小的目标中的每一个都可以在实现过程中逐步实现和检查，以实现更大的目标。这种方法中“让它工作”也更容易，因为“它”是一个更细粒度的目标。你更容易为“计算下落物体的速度”构思一些想法，而不是“制作一个物理引擎”。

#### 4.3.2\. 让它变得正确

让它工作，关键在于尝试从 A 点到 B 点。如果你清楚任务的目的是什么，“它工作了吗？”这是一个二元答案。

让它变得正确，关键在于重构。重构旨在以更清晰或更适应的方式重新实现现有代码，同时提供相同的一致结果.^([1])

> ¹
> 
> 有一种观点认为，你可以为编写的代码编写测试，如果测试足够并且通过，你可以在进行更改时依赖它们，以确保你没有破坏任何东西。关于这个主题有许多优秀的文本。参见哈里·佩尔西瓦尔，Python 测试驱动开发，第二版（O’Reilly，2017）。

重构没有明确的“完成”时刻。在实现过程中，你将发现自己会迭代，当重新访问代码以添加新功能时也是如此。关于何时你绝对*应该*重构的一个指标，马丁·福勒的*三法则*说，在你已经实现了类似功能三次左右时，你应该重构你的代码，为这种行为提供一个抽象。我喜欢这个前提，因为它暗示了重构的平衡：不要立即抽象化某物，甚至在你复制了两次之后，因为这可能是过早的。等待看看会出现什么用例。它们将使你能够更有效地概括解决方案，并确保它是必要的。

让某物变得正确的一个方面是利用语言的优势。看看以下代码，它确定列表中最频繁出现的整数：

```
def get_number_with_highest_count(counts):       *1*
    max_count = 0
    for number, count in counts.items():
        if count > max_count:
            max_count = count
            number_with_highest_count = number
    return number_with_highest_count

def most_frequent(numbers):
    counts = {}
    for number in numbers:                       *2*
        if number in counts:
            counts[number] += 1
        else:
            counts[number] = 1

    return get_number_with_highest_count(counts)
```

+   ***1* 确定映射数字到计数的字典中计数最高的数字**

+   ***2* 统计数字出现的次数，以查看哪个数字出现次数最多**

我已经让这个*工作*了，但 Python 有一些工具可以使这更容易。第一个工具帮助处理增加计数的代码。对于列表中的每个数字，它必须检查我们是否已经看到它，以知道是否可以增加计数或是否需要初始化计数。Python 有一个内置的数据类型可以避免这种额外的工作：`defaultdict`。你可以告诉`defaultdict`它存储的值的类型，如果访问一个新的键，它将默认为该类型的合理值：

```
from collections import defaultdict       *1*

def get_number_with_highest_count(counts):
    max_count = 0
    for number, count in counts.items():
        if count > max_count:
            max_count = count
            number_with_highest_count = number
    return number_with_highest_count

def most_frequent(numbers):
    counts = defaultdict(int)             *2*
    for number in numbers:
        counts[number] += 1               *3*

    return get_number_with_highest_count(counts)
```

+   ***1* 从 collections 模块导入 defaultdict**

+   ***2* 计数是整数，所以`defaultdict`中每个值的默认类型应该是 int。**

+   ***3* 默认的 int 值是 0，所以当我们第一次看到数字时，它的计数将是 0 + 1 = 1。**

还不错——你节省了一行代码，函数的精神也稍微清晰了一些。但你可以做得更好。Python 还有一个用于在序列中计数事物的辅助工具：

```
from collections import Counter                  *1*

def get_number_with_highest_count(counts):
    max_count = 0
    for number, count in counts.items():
        if count > max_count:
            max_count = count
            number_with_highest_count = number
    return number_with_highest_count

def most_frequent(numbers):
    counts = Counter(numbers)                     *2*
    return get_number_with_highest_count(counts)
```

+   ***1* 计数器也位于集合模块中。**

+   ***2* 几乎与你自己制作的计数字典的行为相同**

你又节省了几行代码，现在 `most_frequent` 的精神相当清晰：计数唯一数字，并返回计数最高的那个。但 `get_number_with_highest_count` 呢？它是在一个将数字映射到它们的计数的字典中寻找最大值。Python 提供了两个工具可以简化这个函数。

第一个功能是 `max`。`max` 接受一个可迭代对象（列表、集合、字典等）并返回该可迭代对象中的最大值。在字典的情况下，`max` 默认返回 *键* 的最大值。`counts` 字典的键是数字本身，而不是计数。`max` 接受第二个参数，`key`，它是一个函数，告诉 `max` 使用可迭代对象的哪一部分。

Python 只会将一个参数传递给 `key`：可迭代对象的值。在字典的情况下，Python 会遍历它们的键，所以传递给 `max` 的 `key` 参数的函数只会得到数字，而不会得到它们的计数。你需要告诉 `key`，当给定一个数字时，它应该在该数字处索引 `counts` 字典以获取计数值。在模块中编写一个单独的函数不会起作用，因为 `counts` 在其命名空间中根本不可用。你该如何解决这个问题？

在函数式编程中，通常会将函数作为参数传递给其他函数，有时这些传递的函数非常简短且清晰，以至于它们不需要名字。与你在 Python 中可能编写的大多数函数不同，它们是 *匿名* 函数，被称为 *lambda*。Lambda 确实是函数；它们接受参数并返回值。它们没有名字，你不能直接调用它们，但你可以将它们用作其他函数的行内参数来完成工作。

在 `get_number_with_highest_count` 函数的情况下，你可以向 `max` 传递一个 lambda 表达式，该表达式接受一个数字并返回 `counts[number]`。这解决了命名空间问题，并提供了你想要给 `max` 的行为。让我们看看这将如何使代码更加简洁：

```
from collections import Counter

def get_number_with_highest_count(counts):
    return max(                             *1*
        counts,
        key=lambda number: counts[number]
    )

def most_frequent(numbers):
    counts = Counter(numbers)
    return get_number_with_highest_count(counts)
```

+   ***1* 在迭代 `counts` 中的数字时，使用 `counts[number]`（该数字的计数）作为比较值**

这很简洁，而且仍然清晰。了解一种语言为哪些活动提供了哪些工具通常会帮助你编写更短的代码。

当然，短小并不总是最好。您可以将`max`直接移动到`most_frequent`函数中，但当我使用像`max`这样的函数，它们的行为并不总是完全清晰时，我喜欢有一个具有更清晰名称的独立函数。

一旦您写出的代码开始工作，并且足够清晰，其他人可以理解其工作方式并使用它，您就做得正确了。

#### 4.3.3. 让它变得更快

调整代码的性能可能需要的时间与最初编写代码所需的时间一样长。复杂性分析和随后的改进需要细心和对代码中的数据类型和操作进行良好的长期审视。您需要权衡性能调整所损失的时间与将您的作品推向市场的需求。正如本章开头提到的，您还需要决定何时代码的表现“足够好”。正如他们所说，完美是足够好的敌人，因此，推出一个有价值但速度较慢的产品通常比完全不推出产品要好。

如果您的优先级是尽快将产品推向市场，那么在您的初始发布后，考虑为自己设定一些可以逐步实现的表现里程碑。这样，您可以专注于让某个功能工作，确保它工作得正确以便于未来的改进，并交付您的产品。您可能会在生产环境中运行代码时发现新的和意外的瓶颈。

您可接受的表现水平也会根据您的目标而有所不同。如果您在点击“登录”后显示一个登录网站的模态窗口，它需要瞬间发生，否则您的用户可能会离开。如果您正在尝试构建一个年度报告系统，以便客户可以看到他们的销售情况，他们可能会期望等待一段时间。

系统的*架构*——所有不同的服务、页面、交互等等——也会影响性能。更大的系统需要在 API、数据库和缓存之间进行更多的网络通信。它们也可能有一些在用户工作流程之外发生的进程，比如夜间累积指标以进行分析。您可以检查这个架构中执行类似任务的其它服务，以获得基线。从那里，您可以创建一个关于您软件性能的明智预期，并努力实现它。大型系统的性能超越了代码本身。

随着您编写更多的代码，将您关于数据类型和技术性能的知识应用到您的软件中。您可以开始培养一种对可能导致性能问题的代码行的感觉。嵌套循环和巨大的内存列表将开始跳入您的视线。

### 4.4. 工具

在现实世界中进行性能测试需要遵循基于证据的方法。这是由于具有真实用户的系统不可避免地会经历不同的行为；意外的输入、时间、硬件、网络延迟等因素共同影响着系统的性能。因此，在代码中随意尝试以偶然发现巨大的性能提升可能不是最好的时间利用方式。

#### 4.4.1\. timeit

Python 中的 timeit 模块是一个用于测试代码片段执行时间的工具。它可以从命令行或直接在你的代码中使用以获得更多控制。timeit 模块对于验证你打算做出的性能更改非常有用。

想象一下，你想要看到求和从 0 到 999 的整数所需的时间。要从命令行计时这个活动，你可以使用 Python 调用 timeit 模块：

```
python -m timeit "total = sum(range(1000))"
```

这将导致 timeit 多次运行求和代码，最终打印出一些关于执行时间的统计数据：

```
20000 loops, best of 5: 18.9 usec per loop
```

从这个输出中，你可以得出结论，求和 0–999 通常需要少于 20 微秒。

要查看求和 0–4999 如何影响结果，你可以更改你的命令并重新运行它：

```
python -m timeit "total = sum(range(5000))"
2000 loops, best of 5: 105 usec per loop
```

从这个结果中，你可以得出结论，求和整数 0–4999 所需的时间比 0–999 多出五倍以上。

请记住，timeit 实际上是在运行你的代码，由于许多变量的影响，现实世界的执行会有小的变化。除了代码之外，像电池水平和 CPU 时钟速度这样的因素也会影响计时。因此，运行你的计时命令几次以查看测量的稳定性是好的，当进行更改时，从基线寻找显著的改进。所以尽管 timeit 提供了定量测量，但最好用它来定性比较两种不同的实现，关注趋势。这就是你将注意到那些数量级改进的地方，这些改进明显加快了你的代码。

timeit 的命令行界面很棒，但当你想要测试更大的或更复杂的代码片段时，可能会有些繁琐。如果你需要更多控制被计时的内容，你可以在你的代码中使用 timeit。如果你想计时代码的特定部分而不计时所需的全部设置代码，你可以将设置步骤分开，这样它的执行时间就不会被包括在内：

```
from timeit import timeit
setup = 'from datetime import datetime'       *1*
statement = 'datetime.now()'                  *2*
result = timeit(setup=setup, stmt=statement)  *3*
print(f'Took an average of {result}ms')
```

+   ***1* 此代码为计时测试设置场景。**

+   ***2* 此代码在计时器内执行。**

+   ***3* timeit 产生的计时结果是毫秒。**

这将只计时`datetime.now()`调用，而不计时执行调用所需的`import`。

假设你想证明检查一个元素是否在集合中比检查它是否在列表中更快。你将如何使用 timeit 模块来做这件事？使用`set(range(10000))`和`list(range(10000))`构建输入，并计时查找`300`是否在其中的任务。集合快了多少？

timeit 模块多次救我于水火之中，因为它告诉我关于加速某些代码的假设是错误的。它真的节省了时间（绝对是有意为之）。

#### 4.4.2\. CPU 分析

当你使用 timeit 时，该模块正在对你的代码进行*分析*。分析意味着在代码运行时分析它以收集一些关于其行为的指标。timeit 模块测量你的代码运行所需的总时间，但衡量你的代码性能的另一种有洞察力的方式是通过 CPU 分析。CPU 分析让你可以看到你的代码中哪些*部分*执行了昂贵的计算，以及它们被调用的频率。这种输出很有用，因为它可以帮助你了解在尝试加速代码时，你首先想看哪里。

假设你编写了一个函数，它不是特别昂贵，但在你的应用程序中被多次调用。你还编写了一个昂贵的函数，但它只被调用一次。如果你只有时间修复一个，你会选择哪一个？不进行代码分析，很难知道哪个可以最快地加速你的代码。你可以使用 Python 的 cProfile 模块来找出答案。

|  |
| --- |

##### 注意

如果你尝试导入 cProfile 模块但得到错误，你可以使用 profile 模块代替。

|  |
| --- |

cProfile 模块在执行你的程序时打印出关于每个被调用的方法或函数的一些信息。对于每次调用，它将显示

+   调用的次数（`ncalls`）

+   在这次调用中单独花费的时间，不包括它依次调用的东西（`tottime`）

+   在这次调用中平均花费的时间，跨`ncalls`次调用（`每调用一次`）

+   在这次调用中累积花费的时间，包括在子调用中花费的时间（`cumtime`）

这个信息很有用，因为它会揭示那些运行缓慢的东西——具有大的`cumtime`——但也会揭示那些运行速度快但被多次调用的东西。以下列表显示了一个调用函数 1000 次的玩具程序。函数调用执行所需的时间是随机的，最多 10 毫秒。

##### 列表 4.4\. 分析 Python 程序的 CPU 性能

```
import random
import time

def an_expensive_function():
    execution_time = random.random() / 100   *1*
    time.sleep(execution_time)

if __name__ == '__main__':
    for _ in range(1000):                    *2*
        an_expensive_function()
```

+   ***1* 执行所需时间随机（最多 10 毫秒）**

+   ***2* 运行函数 1000 次**

将此程序保存在 cpu_profiling.py 模块中。然后你可以使用 cProfile 从命令行进行分析：

```
python -m cProfile --sort cumtime cpu_profiling.py
```

在大量调用中，你可以预期一个耗时 0-10 毫秒的函数平均大约需要 5 毫秒（`每调用一次`）。调用它 1000 次（`ncalls`），你预计总共需要大约 5 秒（`cumtime`）。运行 cProfile 程序以查看它是否符合你的预期。你会看到很多输出，但按累积时间排序意味着`an_expensive_function`的调用将接近顶部：

```
$ python -m cProfile --sort cumtime cpu_profiling.py
         5138 function calls (5095 primitive calls) in 5.644 seconds

   Ordered by: cumulative time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
      4/1    0.000    0.000    5.644    5.644 {built-in method builtins.exec}
        1    0.002    0.002    5.644    5.644 cpu_profiling.py:1(<module>)
     1000    0.003    0.000    5.625    0.006 cpu_profiling.py:5
 (an_expensive_function)
     1000    5.622    0.006    5.622    0.006 {built-in method time.sleep}
     ...
```

在这次运行中，`an_expensive_function`在 1000 次调用中平均每次调用大约花费了 6 毫秒，导致该函数内部总共花费了 5.625 秒。

当查看 cProfile 的输出时，你会想要寻找具有高`percall`值或`cumtime`大幅增加的调用。这些特征意味着调用占用了你程序执行时间的好大一部分。加快慢速函数的速度可以显著提高程序速度，而减少被调用数千次的函数的执行时间可以带来巨大的收益。

### 4.5\. 尝试一下

考虑以下代码。它包含一个函数`sort_expensive`，该函数必须对 0 到 999,999 范围内的 1000 个整数进行排序。它还包含一个函数`sort_cheap`，该函数只需要对 0 到 999 范围内的 10 个整数进行排序。

排序算法通常比*O*(1)更昂贵，所以`sort_expensive`函数将比`sort_cheap`函数耗时更长。如果你只运行每个函数一次，`sort_cheap`肯定能赢。但如果你需要运行`sort_cheap` 1,000 次，哪个操作会更快就不是很明确了。

```
import random

def sort_expensive():
    the_list = random.sample(range(1_000_000), 1_000)
    the_list.sort()

def sort_cheap():
    the_list = random.sample(range(1_000), 10)
    the_list.sort()

if __name__ == '__main__':
    sort_expensive()
    for i in range(1000):
        sort_cheap()
```

你需要分析代码以了解性能。使用 timeit 和 cProfile 模块查看每个任务的表现。

### 摘要

+   在开发过程中，从一开始就设计性能，并迭代改进。

+   仔细考虑适合任务的正确数据类型。

+   当你不需要一次性获取所有值时，优先使用生成器而不是列表，以节省内存使用。

+   使用 timeit 和 cProfile/profile Python 模块来测试你对复杂性和性能的假设。

## 第五章\. 测试你的软件

*本章涵盖*

+   理解测试的构成

+   为你的应用程序使用不同的测试方法

+   使用 unittest 框架编写测试

+   使用 pytest 框架编写测试

+   采用测试驱动开发

我在之前的章节中谈到了使用具有良好命名的函数编写清晰代码以提高可维护性，但这只是问题的一部分。随着你添加一个又一个功能，你能确保应用程序仍然按照你的意图运行吗？任何希望长期存在的应用程序都需要对其长期性的保证。测试可以帮助你确保新功能被正确构建，并且每次你更新代码时都可以运行这些测试来确保它*保持*正确。

对于必须不失败的应用程序，如发射航天器和保持飞机飞行，测试可以是一个严格、正式的过程。这些测试是严格的，并且通常是数学上可证明的。这很酷，但这对大多数 Python 应用程序来说既不必要也不实用。在本章中，你将了解 Python 开发者使用的测试方法和工具，并有机会亲自编写一些测试。

### 5.1\. 什么是软件测试？

通俗地说，*软件测试*是验证软件是否按预期行为的一种实践。这可以从确保一个函数在给定特定输入时产生预期的输出，到确保你的应用程序能够处理 100 个用户同时的压力。作为开发者，我们不断地无意识地做这种形式的测试。如果你正在开发一个网站，你可能会在本地运行服务器，并在编码时在浏览器中检查你的更改。这是一种测试形式。

你可能会认为花更多时间验证你的代码是否工作意味着更少的时间来发布软件。在短期内，这是真的，尤其是在你熟悉与测试相关的工具和流程时。但从长远来看，测试将通过限制行为和性能错误的复发，并提供你可以用来在未来自信地重构代码的框架，来为你节省时间。代码对你的业务越关键，你愿意花在彻底测试它上的时间就越多。

#### 5.1.1\. 它是否如其名？

测试软件的一个原因是要确定它是否真的做了它声称的事情。一个命名良好的函数向读者描述了其意图，但正如人们所说，通往地狱的道路是由好意图铺成的。我无法计算我写了多少次函数，完全相信它忠实于其预期目的，结果却发现我犯了一个错误。

有时这些错误很容易被发现——在你熟悉的代码区域中的一个打字错误或异常可能很容易追踪。更难发现的错误是那些不会立即引起问题，但随着应用程序的进展而级联的错误。通过良好的测试，可以在早期发现问题，并保护你的应用程序免受未来类似问题的困扰。存在多种测试类别，每个类别都专注于识别特定类型的问题。我将在下面介绍一些，但你可以确信这不是一个详尽的列表。

#### 5.1.2\. 功能测试的结构

你之前看到，测试可以确保软件为给定的输入产生正确的输出。这种类型的测试被称为*功能测试*，因为它确保代码*功能*正确。这与其他类型的测试形成对比，例如性能测试，我将在第 5.6 节中介绍。

尽管功能测试策略在规模和方法上有所不同，但功能测试的基本结构始终保持一致。因为它们检查软件是否根据给定的输入产生正确的输出，所以所有功能测试都需要执行一些特定的任务，包括以下内容：

1.  *准备软件的输入*。

1.  *确定软件的预期输出*。

1.  *获取软件的实际输出*。

1.  *比较实际输出和预期输出*，以查看它们是否匹配。

准备输入和识别预期输出是你在创建测试时作为开发人员的大部分工作，而获取和比较实际输出则是执行你的代码的问题，如图 5.1 所示。

##### 图 5.1. 功能测试的基本流程

![图片](img/f0102-01.jpg)

以这种方式构建测试还有另一个有益的效果：你可以将测试读作代码工作方式的规范。当你再次回顾你很久以前（或对我来说是上周）编写的代码时，这会很有帮助。一个针对 `calculate_mean` 函数的良好测试可能如下所示：

*给定整数列表* `[1, 2, 3, 4]`，*`calculate_mean` 的预期输出是* `2.5`。*验证 `calculate_mean` 的实际输出是否与这个预期相符*。

这种格式可以扩展到更大的功能工作流程。在一个电子商务系统中，“输入”可能是点击一个产品然后点击“添加到购物车”。预期的“输出”是将项目添加到购物车中。对该工作流程的功能测试可能如下所示：

*假设我访问了产品页面* `53-DE-232` *并点击“添加到购物车”，我期望看到* `53-DE-232` *出现在我的购物车中*。

最终，当你的测试不仅验证了你的代码是否工作，还充当了如何使用它的文档时，这会很好。在下一节中，你将看到编写功能测试的这种配方如何应用于不同的测试方法。

### 5.2. 功能测试方法

实际上，功能测试采取了多种形式。从我们作为开发者所做的持续的小检查到在生产部署之前启动的完全自动化测试，存在一系列实践和能力。你将认识到以下测试类型中的一些，但我建议阅读关于它们的每一篇，以了解它们之间的相似性和差异。

#### 5.2.1. 手动测试

*手动测试* 是运行你的应用程序，给它一些输入，并检查它是否按预期工作的实践。例如，如果你正在为网站编写注册工作流程，你会输入用户名和密码，并确保创建了一个新用户。如果你有密码要求，你希望检查使用无效密码不会创建新用户。同样，你会测试你选择的用户名已经存在的情况。

在网站上注册通常是大多数用户产品体验中一个小（且一次性）的部分，但正如你所看到的，你已经有几个需要验证的情况。如果其中任何一项出错，你的用户可能无法注册，或者他们的账户信息可能会被覆盖。鉴于这段代码如此重要，长期依赖手动测试最终会导致你错过某些东西。手动探索应用程序以寻找新的错误或新的测试内容仍然是一项有价值的活动，但它应该被视为其他类型测试的补充。

#### 5.2.2. 自动化测试

与手动测试相比，*自动化测试*允许你编写大量测试，然后可以执行任意次数，而不会在试图在长周末的周五离开办公室时错过检查。如果这个假设的情况看起来过于具体，那是因为它不是假设的。我经历过。

自动化测试缩小了反馈循环，这样你可以快速看到你所做的更改是否破坏了预期的行为。与手动测试相比，你将节省的时间将使你能够进行更多富有创造性的探索性测试。当你发现需要修复的问题时，你应该将它们纳入你的自动化测试中。你可以将此视为锁定一个验证，以确保特定的错误不再发生。本章其余部分中你将看到的测试大多数可以，并且通常都是自动化的。

#### 5.2.3\. 验收测试

与添加到购物车工作流程测试最相似的是，*验收测试*验证系统的整体需求。通过这些测试的软件根据指定的要求是*可接受的*。如图 5.2 所示，验收测试回答了诸如“用户能否成功完成购买工作流程并购买他们想要的产品？”等问题。这些都是业务的关键检查——保持业务运转的事情。

##### 图 5.2\. 验收测试从用户的角度验证工作流程。

![](img/f0104-01_alt.jpg)

验收测试通常由业务利益相关者手动执行，但也可以通过*端到端测试*在一定程度上实现自动化。端到端测试确保一系列操作（从一端到另一端）可以在需要的地方流动适当的数据。如果从用户的角度表达工作流程，它几乎看起来与添加到购物车工作流程完全一样。

| |
| --- |

**测试是每个人的事**

类似于 Cucumber（https://cucumber.io）这样的库，允许你使用自然语言描述端到端测试，如高级动作，例如“点击提交按钮”。这些测试通常比一大堆代码更容易理解。在自然语言文档中编写步骤以记录系统，这样组织中的任何人都可以理解。

这个关于*行为驱动开发*（BDD）的想法让你能够在端到端测试中与他人协作，即使他们没有在编码能力方面的软件开发经验。许多组织使用 BDD 作为一种方法，首先定义期望的结果，然后仅实现代码以确保测试通过。

| |
| --- |

端到端测试通常验证对业务价值较高的区域——如果购物车不工作，没有人可以购买产品，你将失去收入——但它们也最容易出问题，因为它们跨越了如此广泛的功能范围。如果工作流程中的任何一步不起作用，整个端到端测试都会失败。创建一系列具有不同粒度的测试可以帮助表明整个工作流程是否健康，以及哪些步骤具体失败。这允许你更快地定位问题。

端到端测试是**最不**细粒度的，那么光谱的另一端是什么呢？

#### 5.2.4. 单元测试

**单元测试**可能是你可以从这个章节中学到的最重要的东西。单元测试确保你软件的所有小部分都在正常工作，并为更大规模的测试工作，如端到端测试，奠定了坚实的基础。我将在第 5.4 节中向你展示如何开始使用 Python 进行单元测试。

| |
| --- |

##### 定义

**单元**是软件的一个小型、基本的部分——就像“单位圆”中的“单位”。构成单元的是什么，这是许多哲学思考的源头，但一个良好的工作定义是，它是一段可以用于测试的代码。函数通常被认为是单元——它们可以通过使用适当的输入来独立执行。那些函数内的代码行无法独立，所以它们比单元小。类包含许多可以进一步分离的部分，所以它们通常比单元大，但它们偶尔也被视为单元。

| |
| --- |

单元测试旨在验证你应用程序中所有单个代码单元是否正常工作，每个软件的小部分都做它所说的。这些是你能写的最基础的测试，因此是开始测试的绝佳起点。

函数是功能单元测试最常见的目标。毕竟，“函数”就在名字中。这是因为函数的输入-输出特性。如果你已经将代码的关注点分离成小的函数，测试它们将是功能测试食谱的直接应用。

事实证明，使用关注点分离、封装和松散耦合来结构化你的代码的一大好处是，这使得代码更容易进行测试。测试可能会感觉枯燥乏味，所以任何减少摩擦的机会都受欢迎。代码越容易测试，你最初就越有可能编写那些测试，从而可以享受到对你软件的信心带来的回报。单元是你在坚持到目前为止学到的实践的基础上自然到达的小型、分离的部分。

大多数 Python 单元测试使用简单的相等比较来比较预期和实际输出。你现在就可以自己做一个。打开 Python 交互式解释器，创建这个`calculate_mean`函数：

```
>>> def calculate_mean(numbers):
...     return sum(numbers) / len(numbers)
```

现在，你可以通过一些不同的输入来测试你对这个函数的预期，比较输出与你的预期结果：

```
>>> 2.5 == calculate_mean([1, 2, 3, 4])
True
>>> 5.5 == calculate_mean([5, 5, 5, 6, 6, 6])
True
```

现在在 REPL 中尝试一些其他的数字列表，以验证`calculate_mean`是否给出了正确的结果。考虑一些可能改变函数行为的输入集合：

+   它是否正确处理负数？

+   当数字列表中包含 `0` 时，它是否有效？

+   当列表为空时，它是否有效？

这类好奇心值得编写测试。它们偶尔会揭示你在代码中没有考虑到的问题，这给你一个机会在有人通过艰难的方式发现特定用例未考虑之前解决这些问题。

```
>>> 0.0 == calculate_mean([-1, 0, 1])
True
>>> 0.0 == calculate_mean([])             *1*
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 2, in calculate_mean
ZeroDivisionError: division by zero
```

+   ***1* 对于尚未考虑的情况抛出异常**

你可以通过如果列表为空则返回 `0` 来修复`calculate_mean`：

```
>>> def calculate_mean(numbers):
...     if not numbers:
...         return 0
...     return sum(numbers) / len(numbers)
>>> 0.0 == calculate_mean([])
True
```

太好了——`calculate_mean`通过了我们向其投掷的所有测试用例。记住，单元测试是使更大测试努力（如端到端测试）成功的基础。为了更好地理解这种关系，我们将在接下来的几节中查看其他两个测试类别。

#### 5.2.5\. 集成测试

虽然单元测试都是确保你的代码各个部分按预期工作，但*集成测试*专注于确保这些单元协同工作以产生正确的行为（见图 5.3）。你可能拥有 10 个完全功能的软件单元，但如果它们不能组合起来完成你想要的功能，它们就不是很有用。而端到端工作流程测试通常从用户的角度来构建，集成测试则更多地关注代码的行为。它们处于不同的抽象层次。

##### 图 5.3\. 集成测试关注操作如何协同工作。

![](img/f0105-01_alt.jpg)

尽管集成测试有几个注意事项。因为集成测试需要将多个代码片段串联起来，所以构建与被测试代码结构相似的测试是很常见的。这会在测试和代码之间引入紧密耦合——产生相同结果的代码更改仍可能导致测试失败，因为测试过于关注*如何*实现结果。

集成测试可能比单元测试执行时间更长。它们通常不仅仅是执行一些函数并检查输出；例如，它们可能使用数据库来创建和操作记录。被测试的交互更复杂，因此执行所需的时间可能会增加。出于这些原因，集成测试的数量通常比单元测试少。

#### 5.2.6\. 测试金字塔

现在你已经看到了手动、单元和集成测试，让我们回顾一下它们之间的相互作用。像图 5.4 中那样的测试金字塔理念表明，你应该自由地应用功能测试，如单元和集成测试，但对于长、脆弱和手动测试则应更加谨慎。1] 每种方法都有其优点，你的效果将取决于应用程序和可用资源，但这是一个关于如何投资时间的合理经验法则。

> ¹
> 
> 测试金字塔最早由 Mike Cohn 在《Succeeding with Agile》（Addison-Wesley Professional，2009 年）中描述。

##### 图 5.4\. 测试金字塔

![](img/f0105-02_alt.jpg)

通过确保软件的各个小部分都正常工作，然后确保它们都能协同工作，你可以获得最大的效益。再次强调，自动化这一过程将使你能够利用节省出来的时间来思考软件可能出错的新方法。然后你可以将这些想法作为新的测试纳入，并逐渐建立信心，这将支持你前进。

#### 5.2.7\. 回归测试

*回归测试*与其说是一种测试方法，不如说是一种在开发应用程序时遵循的过程。当你编写测试时，假设你是在说，“我想确保代码保持这种方式运行。”如果你以改变测试行为的方式更改代码，那将是一个*回归*。回归是一种向不希望（或至少是意外）的状态的转变，通常是不好的事情。

回归测试是在将代码部署到生产环境之前，运行你现有的测试套件的一种实践。*测试套件*是你随着时间的推移所积累的测试集合，这些测试可能是为了验证代码作为单元/集成测试，或者是为了修复在探索性手动测试中发现的错误。许多开发团队在*持续集成*（CI）环境中运行这些测试套件，在那里应用程序的更改经常被合并并测试，然后再发布。本书不涉及 CI 的全面讨论，但理念是通过运行所有测试来确保所有更改的成功。我强烈推荐查看 Travis CI（https://docs.travis-ci.com/user/for-beginners/）或 CircleCI（https://circleci.com/docs/2.0/about-circleci/）以了解更多信息。

| |
| --- |

**版本控制钩子**

在源代码控制系统中自动化单元测试的一种实践是使用 precommit 钩子。每次你提交代码时，钩子都会触发测试运行。如果发生任何失败，提交将失败，你将被告知在提交代码之前修复它们。大多数单元测试工具都应该很好地与这种方法集成。在持续集成环境中再次运行测试确保在代码部署前测试通过。

| |
| --- |

随着新功能的添加，新的测试会被添加到测试套件中。这些测试被锁定为回归测试，以应对未来的更改。同样，添加你发现的错误测试也很常见，这样你可以建立信心，确信特定的错误不会再次发生。就像代码一样，测试套件并不总是完美的。但依靠一个健壮的套件来告诉你事情出错，可以帮助你专注于其他领域，如创新和性能。

有了这些，让我们看看如何在 Python 中开始编写测试。

### 5.3. 事实陈述

创建真实测试的下一步是*断言*某个特定的比较是否成立。断言是事实的陈述；如果你做出的断言不成立，要么是你的一些假设不正确，要么是断言本身不正确。如果你断言“你每天早上都能在地平线上看到太阳”，大多数时候这是成立的。但当地平线上有云时，你的断言就不成立了。如果你更新你的假设以包括天空晴朗，你的断言就再次成立。

软件中的断言与此类似。它们断言某些表达式必须成立，如果断言失败，则会大声报错。在 Python 中，可以使用 `assert` 关键字编写断言。当断言失败时，它们会引发 `AssertionError`。

你可以通过在比较前添加 `assert` 来使用断言测试 `calculate_mean`。一个通过断言将没有任何输出；一个失败的断言将显示 `AssertionError` 的回溯信息：

```
>>> assert 10.0 == calculate_mean([0, 10, 20])
>>> assert 1.0 == calculate_mean([1000, 3500, 7_000_000])
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AssertionError
```

这种行为是许多 Python 测试工具的基础。使用功能测试的配方（设置输入，确定预期输出，获取实际输出，并比较），这些工具帮助你进行比较，并在你的断言失败时提供有价值的上下文。继续阅读，了解 Python 中最广泛使用的两个测试工具如何处理对代码的断言。

### 5.4. 单元测试与 unittest

Unittest 是 Python 的内置测试框架。尽管它被称为 unittest，但它也可以用于集成测试。Unittest 提供了关于代码的断言功能，以及运行测试的工具。在本节中，你将了解测试是如何组织的，以及如何运行它们，你最终将有机会练习编写真实的测试。让我们开始吧！

#### 5.4.1. 使用 unittest 进行测试组织

Unittest 提供了一组用于执行断言的功能。你之前看到了如何编写原始的 `assert` 语句来测试代码，但 unittest 提供了一个 `TestCase` 类，它具有自定义断言方法，以便更易于理解的测试输出。你的测试将继承这个类，并使用方法来做出断言。

我鼓励你使用这些测试类作为分组测试的策略。这些类很灵活——你可以使用它们来分组任何你喜欢的测试。如果你对一个类有很多测试，将它们放在自己的 `TestCase` 中是个好主意。如果你对一个类中的单个方法有很多测试，甚至可以只为这些创建一个 `TestCase`。你学习了如何使用内聚性、命名空间和关注点分离来编写代码，你也可以将这些想法应用到测试中。

#### 5.4.2\. 使用 unittest 运行测试

Unittest 提供了一个测试运行器，你可以在终端中通过输入 `python -m unittest` 来使用它。当你运行 unittest 测试运行器时，它将通过以下方式查找测试：

1.  在当前目录（以及任何子目录）中查找名为 `test_*` 或 `*_test` 的模块

1.  在这些模块中查找继承自 `unittest.TestCase` 的类

1.  在这些类中查找以 `test_` 开头的方法

有些人喜欢将他们的测试尽可能接近相关代码，这样更容易找到特定模块的测试。其他人喜欢将所有测试放在项目根目录下的 tests/ 目录中，以将它们与代码分开。我两种方法都试过，自己没有强烈的偏好。做对你、你的团队或你与之一同编写软件的社区有用的事情。

#### 5.4.3\. 使用 unittest 编写第一个测试

现在你已经了解了 unittest 的工作方式，你需要一些东西来测试。以下列表展示了一个你将使用的类，用于获得一些测试实践。

##### 列表 5.1\. 一个电子商务系统的产品类

```
class Product:
    def __init__(self, name, size, color):   *1*
        self.name = name
        self.size = size
        self.color = color

    def transform_name_for_sku(self):
        return self.name.upper()

    def transform_color_for_sku(self):
        return self.color.upper()

    def generate_sku(self):                  *2*
        """
        Generates a SKU for this product.

        Example:
            >>> small_black_shoes = Product('shoes', 'S', 'black')
            >>> small_black_shoes.generate_sku()
            'SHOES-S-BLACK'
        """
        name = self.transform_name_for_sku()
        color = self.transform_color_for_sku()
        return f'{name}-{self.size}-{color}'
```

+   **1* 产品属性在创建 Product 实例时指定。**

+   **2* 一个 SKU 唯一标识产品属性。**

这个类代表一个电子商务系统中可购买的产品。一个产品有一个名称和大小、颜色选项，这些属性的每个组合都产生一个 *库存单位* (SKU)。SKU 是公司用于定价和库存的唯一、内部 ID，通常使用全大写格式。将此类定义放在 product.py 模块中。

在你创建了产品模块之后，你就可以开始编写你的第一个测试了。在 product.py 相同目录下创建一个 test_product.py 模块。首先，导入 unittest 并创建一个空的 `ProductTestCase` 类，该类继承自基本 `TestCase` 类：

```
import unittest

class ProductTestCase(unittest.TestCase):
    pass
```

如果你此时运行 `python -m unittest`，只有 product.py 和你的空测试用例在 test_product.py 中，它将表示它没有运行任何测试：

```
$ python -m unittest

----------------------------------------------------------------------
Ran 0 tests in 0.000s

OK
```

它可能找到了 test_product 模块和 `ProductTestCase` 类，但你还没有在那里编写任何测试。你可以通过向该类添加一个空测试方法来检查这一点：

```
import unittest

class ProductTestCase(unittest.TestCase):
    def test_working(self):
        pass
```

再次尝试运行测试运行器；你应该看到这次它运行了一个测试：

```
$ python -m unittest
.
----------------------------------------------------------------------
Ran 1 test in 0.000s

OK
```

现在你已经准备好进行真正的魔法了。记住功能性测试的结构：

1.  设置输入。

1.  确定预期输出。

1.  获取实际输出。

1.  比较预期输出和实际输出。

如果你想测试`Product`类中的`transform_name_for_sku`方法，这个食谱就变成了

1.  创建一个具有名称、尺寸和颜色的`Product`实例。

1.  注意到`transform_name_for_sku`返回`name.upper()`；期望的结果是名称的大写形式。

1.  调用`Product`实例的`transform_name_for_sku`方法并将其保存在一个变量中。

1.  将期望结果与保存的实际结果进行比较。

你可以使用常规代码编写前三个步骤来创建`Product`实例和获取`transform_name_for_sku`的值。使用`assert`语句进行第四步也可以，但默认情况下`AssertionError`在其跟踪信息中提供的信息不多。这就是 unittest 中自定义断言方法发挥作用的地方。最常用的一个用于比较两个值的是`assertEqual`，它接受期望值和实际值作为参数。如果不相等，它将抛出一个`AssertionError`，并提供额外的信息，显示两个值之间的差异。这种附加的上下文可以帮助你更容易地找到问题。

下面是一个初步测试可能的样子：

```
import unittest

from product import Product

class ProductTestCase(unittest.TestCase):
    def test_transform_name_for_sku(self):
        small_black_shoes = Product('shoes', 'S', 'black')            *1*
        expected_value = 'SHOES'                                      *2*
        actual_value = small_black_shoes.transform_name_for_sku()     *3*
        self.assertEqual(expected_value, actual_value)                *4*
```

+   ***1* 为 transform_name_for_sku 的转换准备设置：具有其属性的该产品**

+   ***2* 给定输入时，声明 generate_sku 的期望结果**

+   ***3* 获取 generate_sku 的实际结果以进行比较**

+   ***4* 使用特殊的相等断言方法来比较两个值**

现在运行测试运行器应该仍然显示`Ran 1 test`，如果测试通过（应该是），你不会看到更多的输出。

看看你的测试失败是个好主意，这样可以验证如果出现问题时，它们实际上能否捕捉到你的代码中的问题。将期望值`'SHOES'`改为`'SHOEZ'`，然后再次运行测试。现在，unittest 将抛出一个`AssertionError`，指出`'SHOEZ' != 'SHOES'`：

```
$ python -m unittest
F
======================================================================
FAIL: test_transform_name_for_sku (test_product.ProductTestCase)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/dhillard/test/test_product.py", line 11, in
 test_transform_name_for_sku
    self.assertEqual(expected_value, actual_value)
AssertionError: 'SHOEZ' != 'SHOES'
- SHOEZ
?     ^
+ SHOES
?     ^

----------------------------------------------------------------------
Ran 1 test in 0.001s

FAILED (failures=1)
```

确信测试正在密切关注你的代码，你可以将其改回适当的值，然后继续进行另一个测试。

#### 5.4.4\. 使用 unittest 编写你的第一个集成测试

现在你已经了解了单元的概念以及如何进行测试，是时候看看如何测试多个单元的集成。单元测试旨在单独检查软件小块的行为，因此如果没有集成测试，就很难说这些小块是否能够作为一个整体协同工作以产生有用的结果（参见图 5.5）。

##### 图 5.5\. 单元测试和集成测试

![图片](img/f0113-01_alt.jpg)

现在你可以使用 SKU 系统管理你的库存产品，人们应该能够开始购买它们。一个具有添加和删除产品功能的新`ShoppingCart`类是一个很好的第一步。购物车将产品存储为一个看起来像这样的字典：

```
{
    'SHOES-S-BLACK': {  *1*
        'quantity': 2,  *2*
        ...
    },
    'SHOES-M-BLUE': {
        'quantity': 1,
        ...
    },
}
```

+   ***1* 键是产品 SKU。**

+   ***2* 一个关于购物车项元数据的嵌套字典，如数量**

`ShoppingCart`类包含通过管理这个字典中的数据来添加和删除产品的方法。

```
from collections import defaultdict

class ShoppingCart:
    def __init__(self):
        self.products = defaultdict(lambda: defaultdict(int))            *1*

    def add_product(self, product, quantity=1):                          *2*
        self.products[product.generate_sku()]['quantity'] += quantity

    def remove_product(self, product, quantity=1):                       *3*
        sku = product.generate_sku()
        self.products[sku]['quantity'] -= quantity
        if self.products[sku]['quantity'] == 0:
            del self.products[sku]
```

+   ***1* 使用 defaultdict 简化了检查产品是否已在购物车字典中的逻辑。**

+   ***2* 将产品的数量添加到购物车**

+   ***3* 从购物车中移除产品的数量**

`ShoppingCart` 的行为现在呈现了几个应该进行测试的集成点：

+   购物车依赖于（与 `Product` 实例的 `generate_sku` 方法**集成**）。

+   添加和移除产品必须协同工作；已添加的产品也必须能够被移除。

测试这些集成的方式将与单元测试非常相似；区别在于测试中执行了多少软件代码。单元测试通常只执行一个方法中的代码，并断言输出符合预期，而集成测试可能会运行多个方法，并在过程中对一些事情进行断言。

对于 `ShoppingCart`，一个有用的测试是将购物车初始化，添加一个产品，移除它，并确保购物车为空，如下所示。

##### 列表 5.2\. 对 `ShoppingCart` 类的集成测试

```
import unittest

from cart import ShoppingCart
from product import Product

class ShoppingCartTestCase(unittest.TestCase):      *1*
    def test_add_and_remove_product(self):
        cart = ShoppingCart()                       *2*
        product = Product('shoes', 'S', 'blue')     *3*

        cart.add_product(product)                   *4*
        cart.remove_product(product)                *5*

        self.assertDictEqual({}, cart.products)     *6*
```

+   ***1* 测试设置与早期的单元测试相似。**

+   ***2* 创建一个购物车以添加产品**

+   ***3* 创建一些小蓝色鞋子**

+   ***4* 将鞋子添加到购物车**

+   ***5* 从购物车中移除鞋子**

+   ***6* 购物车应该是空的！**

此测试调用了购物车的 `__init__` 方法、产品的 `generate_sku` 方法以及购物车的 `add_product` 和 `remove_product` 方法。发生了很多事情。正如你所预期的，集成测试通常会更长一些。

#### 5.4.5\. 测试双倍

你经常会需要为与另一个系统交互的代码编写测试，无论是数据库还是 API 调用。这些调用可能会对真实数据造成破坏性影响，因此在运行测试时调用它们可能会产生不良后果。它们也可能很慢，如果测试套件多次执行该代码区域，效果会更明显。这些其他系统可能甚至不在你的控制之下。通常来说，模仿它们而不是使用真实的东西更有意义。

有几种微妙不同的方式可以使用 *测试双倍* 来模仿这些系统：

+   *模拟*—使用与真实系统行为非常相似的系统，但避免昂贵或破坏性行为

+   *存根*—使用预定的值作为响应，而不是从实时系统中获取

+   *模拟*—使用与真实系统具有相同接口的系统，但同时也记录交互以便稍后检查和断言

在 Python 中，模拟和存根涉及编写自己的模仿作为函数或类，并在测试执行期间告诉你的代码使用它们。另一方面，模拟通常使用 unittest.mock 模块来完成。

假设你的代码调用 API 端点来获取一些产品销售所需的税率信息。你不想在测试中真正使用这个端点，因为你看到它需要几秒钟才能响应。更不用说，它返回动态数据，所以你无法确定在测试中应该对什么值进行断言。如果代码看起来像这样：

```
from urllib.request import urlopen

def add_sales_tax(original_amount, country, region):
    sales_tax_rate =
 urlopen(f'https://tax-api.com/{country}/{region}').read().decode()
    return original_amount * float(sales_tax_rate)
```

一个带有模拟的单元测试可能看起来像这样：

```
import io
import unittest
from unittest import mock

from tax import add_sales_tax

class SalesTaxTestCase(unittest.TestCase):
    @mock.patch('tax.urlopen')   *1*
    def test_get_sales_tax_returns_proper_value_from_api(
            self,
            mock_urlopen  *2*
    ):
        test_tax_rate = 1.06
        mock_urlopen.return_value = io.BytesIO(  *3*
            str(test_tax_rate).encode('utf-8')
        )

        self.assertEqual(  *4*
            5 * test_tax_rate,
            add_sales_tax(5, 'USA', 'MI')
        )
```

+   ***1* The mock.patch decorator mocks the object or method specified.**

+   ***2* The test function receives the mocked object or method.**

+   ***3* The mocked urlopen call will now return the mocked response with the expected test tax rate.**

+   ***4* Asserts that the add_sales_tax method calculates the new value from the tax rate returned by the API**

以这种方式进行测试允许你声明，“在给定的假设下，我控制的代码表现是这样的，”其中假设是通过测试替身创建的。如果你对 requests 库按其说明工作的信心足够，你可以使用测试替身来避免将其耦合到它。如果你将来需要使用不同的 HTTP 客户端库，或者需要更改获取税率信息的 API，测试将不需要更改。

测试替身可能会过度使用。我确实有时会犯这个错误。通常，你想要使用测试替身来避免之前提到的缓慢、昂贵或破坏性的行为，但有时模拟自己的代码以完美隔离你试图测试的单元是很诱人的。这可能导致*脆弱*的测试，当你的代码更改时，它们经常崩溃，部分原因是因为它们与实现的结构过于相似。更改实现，你必须更改测试。

尝试编写测试用例来验证你需要的功能，但又要对底层实现的变更保持灵活性。这又是一次松耦合的应用。松耦合不仅适用于实现代码，也适用于测试代码。

#### 5.4.6\. 尝试一下

你会如何测试`Product`和`ShoppingCart`类中的其他方法？考虑到功能测试的配方，尝试为剩余的方法添加额外的测试。一个全面的测试套件将包含对每个方法的断言，以及你可能从该方法期望的每个不同结果。你甚至可能会发现一个微小的错误！作为一个提示，尝试测试当你从购物车中移除比其包含的更多的物品时会发生什么。

你需要测试的一些值是字典。Unittest 有一个特殊的方法，`assertDictEqual`，当测试失败时，它为字典提供有用的输出。

对于像你已经写过的这样的短测试用例，你可以跳过将预期值和实际值保存为变量。直接将表达式作为`assertEqual`函数的参数传入：

```
def test_transform_name_for_sku(self):
    small_black_shoes = Product('shoes', 'S', 'black')
    self.assertEqual(
        'SHOES',
        small_black_shoes.transform_name_for_sku(),
    )
```

尝试过后，回来查看以下列表，看看你的表现如何。记住，在编写或更改测试后，使用 unittest 测试运行器来查看测试是否仍然通过。

##### 列表 5.3\. `Product`和`ShoppingCart`的测试套件

```
class ProductTestCase(unittest.TestCase):
    def test_transform_name_for_sku(self):
        small_black_shoes = Product('shoes', 'S', 'black')
        self.assertEqual(
            'SHOES',
            small_black_shoes.transform_name_for_sku(),
        )

    def test_transform_color_for_sku(self):
        small_black_shoes = Product('shoes', 'S', 'black')
        self.assertEqual(
            'BLACK',
            small_black_shoes.transform_color_for_sku(),
        )

    def test_generate_sku(self):
        small_black_shoes = Product('shoes', 'S', 'black')
        self.assertEqual(
            'SHOES-S-BLACK',
            small_black_shoes.generate_sku(),
        )

class ShoppingCartTestCase(unittest.TestCase):
    def test_cart_initially_empty(self):
        cart = ShoppingCart()
        self.assertDictEqual({}, cart.products)

    def test_add_product(self):
        cart = ShoppingCart()
        product = Product('shoes', 'S', 'blue')

        cart.add_product(product)

        self.assertDictEqual({'SHOES-S-BLUE': {'quantity': 1}},
 cart.products)

    def test_add_two_of_a_product(self):
        cart = ShoppingCart()
        product = Product('shoes', 'S', 'blue')

        cart.add_product(product, quantity=2)
        self.assertDictEqual({'SHOES-S-BLUE': {'quantity': 2}},
 cart.products)

    def test_add_two_different_products(self):
        cart = ShoppingCart()
        product_one = Product('shoes', 'S', 'blue')
        product_two = Product('shirt', 'M', 'gray')

        cart.add_product(product_one)
        cart.add_product(product_two)

        self.assertDictEqual(
            {
                'SHOES-S-BLUE': {'quantity': 1},
                'SHIRT-M-GRAY': {'quantity': 1}
            },
            cart.products
        )

    def test_add_and_remove_product(self):
        cart = ShoppingCart()
        product = Product('shoes', 'S', 'blue')

        cart.add_product(product)
        cart.remove_product(product)

        self.assertDictEqual({}, cart.products)

    def test_remove_too_many_products(self):
        cart = ShoppingCart()
        product = Product('shoes', 'S', 'blue')

        cart.add_product(product)
        cart.remove_product(product, quantity=2)

        self.assertDictEqual({}, cart.products)
```

你可以通过更新`remove_product`来修复购物车中的错误，使其在数量**小于或等于**0 时从购物车中删除产品：

```
if self.products[sku]['quantity'] <= 0:
            del self.products[sku]
```

#### 5.4.7\. 编写有趣的测试

好的测试将使用影响被测试方法行为的数据。SKU 通常是全部大写，通常也不包含空格——只有字母、数字和破折号。但如果产品名称中包含空格怎么办？你希望在名称放入 SKU 之前移除空格。例如，一件 T 恤的 SKU 应该以`'TANKTOP'`开头。

这是一个新的要求，因此你可以编写一个新的测试来描述代码应该如何表现。

```
def test_transform_name_for_sku(self):
    medium_pink_tank_top = Product('tank top', 'M', 'pink')
    self.assertEqual(
        'TANKTOP',
        medium_pink_tank_top.transform_name_for_sku(),
    )
```

这个测试失败是因为当前代码返回了`'TANK TOP'`。这没关系，因为你还没有为名称中包含空格的产品建立支持。看到这个测试因为预期的原因而失败意味着，当你编写代码来正确处理空格时，测试应该会通过。

自己思考有趣的测试是有价值的，因为它可以在开发早期阶段提出类似的问题。然后你可以调查其他利益相关者并询问，“我们可能需要支持的所有可能的产品名称格式是什么？”如果他们的回答给你提供了新的信息，你可以在代码和测试中包含它，以提供更好的软件。

现在你已经了解了 unittest 的好处，是时候学习 pytest 了。

### 5.5\. 使用 pytest 进行测试

虽然 unittest 是一个功能齐全且成熟的框架，它是 Python 内置的，但它有一些缺点。对于一些人来说，它感觉“非 Pythonic”，因为它使用`camelCase`而不是`snake_case`作为方法名称（这是其 JUnit 历史的遗迹）。Unittest 还要求相当多的样板代码，这使得底层测试更难理解。

| |
| --- |

**Pythonic 代码**

如果代码使用了 Python 语言的特征和常见的风格指南，那么它通常被称为*Pythonic*。Pythonic 代码使用`snake_case`作为变量和方法名称，使用列表推导式而不是简单的`for`循环，等等。

| |
| --- |

对于喜欢简洁、直接到点的测试的人来说，pytest 是一个解决方案（https://docs.pytest.org/en/latest/getting-started.html）。一旦安装了 pytest，你就可以回到之前看到的原始`assert`语句。pytest 在底层进行了一些隐藏的魔法操作来实现这一点，但它提供了一个流畅的体验。

Pytest 默认产生更易读的输出，告诉你关于系统、它找到的测试数量、单个测试的结果以及整体测试结果的摘要：

```
$ pytest
========== test session starts ==========
platform darwin -- Python 3.7.3, pytest-5.0.1, py-1.8.0,  *1*
 pluggy-0.12.0
rootdir: /path/to/ecommerce/project
collected 15 items                                        *2*

test_cart.py ............    [ 80%]                       *3*
test_product.py ..           [ 93%]
test_tax.py .                [100%]

======= 15 passed in 0.12 seconds =======                 *4*
```

+   ***1* 系统信息**

+   ***2* pytest 发现的测试数量**

+   ***3* 每个模块中每个测试的状态，以及一个整体进度指示器**

+   ***4* 整个测试套件结果的摘要**

#### 5.5.1\. 使用 pytest 进行测试组织

Pytest 自动发现你的测试，就像 unittest 一样。它甚至可以发现你周围的任何 unittest 测试。一个关键的区别是，正确的 pytest 测试类被命名为 `Test*`，并且不需要从基类（如 `unittest.TestCase`）继承即可工作。

运行 pytest 测试的命令更简单：

```
pytest
```

因为 pytest 不要求你从基类继承或使用任何特殊方法，所以你并不严格需要将你的测试组织到类中。尽管如此，我仍然推荐这样做，因为它仍然是一个很好的组织工具。pytest 将在失败输出中包含测试类名等，这可以帮助你了解测试所在的位置以及它们的内容。总的来说，pytest 测试可以像 unittest 测试那样组织。

#### 5.5.2\. 将 unittest 测试转换为 pytest

因为 pytest 会发现你的现有 unittest 测试，所以你可以根据需要（以及 *如果* 你愿意，我想）逐步将你的测试转换为 pytest。对于你迄今为止编写的测试套件，转换看起来是这样的：

+   从 test_product.py 中移除 unittest 导入。

+   将 `ProductTestCase` 类重命名为 `TestProduct` 并移除从 `unittest.TestCase` 的继承。

+   将任何 `self.assertEqual(expected, actual)` 替换为 `assert actual == expected`。

在 pytest 下，之前的测试用例看起来更像是以下这样。

##### 列表 5.4\. pytest 中的一个测试用例

```
class TestProduct:                                                    *1*
    def test_transform_name_for_sku(self):
        small_black_shoes = Product('shoes', 'S', 'black')
        assert small_black_shoes.transform_name_for_sku() == 'SHOES'  *2*

    def test_transform_color_for_sku(self):
        small_black_shoes = Product('shoes', 'S', 'black')
        assert small_black_shoes.transform_color_for_sku() == 'BLACK'

    def test_generate_sku(self):
        small_black_shoes = Product('shoes', 'S', 'black')
        assert small_black_shoes.generate_sku() == 'SHOES-S-BLACK'
```

+   ***1* 不需要从任何基类继承**

+   ***2* self.assertEqual 被移除；使用原始的 assert 语句代替**

如你所见，pytest 导致测试代码更短，并且可以说是更易读。它还提供自己的功能框架，这使得设置测试的环境和依赖项更容易。为了深入了解 pytest 提供的所有功能，我强烈推荐 Brian Okken 的书籍，*Python Testing with pytest: Simple, Rapid, Effective, and Scalable*（Pragmatic Bookshelf，2017）。

你现在已经有了一些单元和集成测试；继续阅读，简要了解非功能性测试。

### 5.6\. 功能测试之外

你在本章的大部分时间里都在学习功能测试。让代码工作并使其正确都在让代码快速之前，所以功能测试先于测试代码的速度。一旦你确保代码是可工作的，确保它是高效的就成为了下一步的好方法。

#### 5.6.1\. 性能测试

性能测试会告诉你你所做的更改如何影响内存、CPU 和磁盘使用等方面。在 第四章 中，你学习了可用于测试代码 *单元* 的某些性能测试工具。你使用了 timeit 模块，这也是我用来查看特定代码行和函数选项的方法。这些并不是你通常会自动执行的计算；它们是为了对两种方法进行临时比较，当你试图查看两种实现哪个更快时，它们编写起来很快。

当你开发具有多个需要保持效率的关键操作的大型应用程序时，将一些自动性能测试集成到你的流程中可能是有益的。在实际操作中，自动性能测试看起来很像回归测试；如果你部署了一个更改，并注意到应用程序开始消耗 20% 的更多内存，那么这是一个很好的迹象，表明你应该调查这个更改。当修复了缓慢的代码并看到应用程序加速时，这也是庆祝的好时机。

与产生二进制通过/失败结果的单元测试不同，性能测试更侧重于定性。如果你看到你的应用程序随着时间的推移而变慢（或部署后的突然跳跃），那就需要关注一下。这种测试的性质使得它自动化和监控起来有点困难，但解决方案是存在的。

#### 5.6.2. 压力测试

压力测试是一种性能测试，但它能告诉你你的应用程序能承受多大的压力直到崩溃。可能它消耗了过多的 CPU、内存或网络带宽，或者变得太慢以至于用户无法可靠地使用它。无论哪种情况，压力测试都提供了你可以用来微调分配给应用程序的资源的数据。在更复杂的情况下，它可能促使你改变系统部分的设计，使其更高效。

压力测试需要比单元测试更多的基础设施和策略。为了清晰地了解负载下的性能，你需要在架构和用户行为上紧密模拟你的生产环境。由于应用级压力测试的复杂性，在我看来，它在测试金字塔中位于集成测试之上（图 5.6）。

##### 图 5.6. 压力测试在测试金字塔中的位置

![](img/f0123-01_alt.jpg)

压力测试有助于你在更接近现实世界用户行为的场景中对应用程序进行性能测试。

### 5.7. 测试驱动开发：入门

围绕使用单元和集成测试驱动软件开发存在一个完整的思维体系。这些实践的一般名称是 *测试驱动开发*（TDD）。TDD 可以帮助你提前承诺进行测试，从而获得我们之前讨论过的测试的好处。

#### 5.7.1. 它是一种心态

对我来说，TDD 的真正好处是它让我保持的心态。质量保证工程师的典型形象是总能找到你代码中的问题。这通常带有一些轻蔑的语气，但我认为这是值得注意的。列举系统可能崩溃的所有方式既有用又令人印象深刻。

Netflix 将这种理念推向了极致，即混沌工程。他们积极思考系统可能失败的方式，同时也引入了一定程度的不确定性失败。² 这导致了应对失败的创新方法。

> ²
> 
> 想了解更多关于 Netflix 在混沌工程领域取得的进展，请查看他们关于该主题的博客文章集合：https://medium.com/netflix-techblog/tagged/chaos-engineering。

当你编写测试时，尝试成为一个混沌工程师。故意思考代码能够承受的极限，并向其投掷。当然，有一个限制——并不是所有代码都对所有输入都有可预测的反应。但在 Python 中，异常系统允许你的代码对罕见或意外的情况以可预测的方式做出反应。

#### 5.7.2. 这是一种哲学

TDD 在其周围有一个子文化，比如何正确做的观点更强烈的，是如何**不**正确做的观点。它是一种艺术形式，就像任何其他运动一样，产生了许多风格和批评。我发现学习不同团队如何处理他们流程中的测试方面是有用的；一旦你这样做，你就可以识别出你喜欢的部分，并将它们融入自己的工作中。

一些 TDD 文献提倡确保你的代码每一行都由测试覆盖。虽然拥有强大的测试覆盖率，能够覆盖代码可以处理的不同情况是好事，但超过一定程度的覆盖率可能会带来递减的回报。有时用测试覆盖最后几行代码意味着测试与实现之间的耦合变得更加紧密，需要通过集成测试来实现。

如果你发现测试函数行为的一些方面很尴尬或困难，尝试确定这是否是因为代码的关注点没有很好地分离，或者测试本身固有的尴尬。如果必须包含尴尬，最好是在测试中而不是在真实代码中。不要仅仅为了使测试更容易或覆盖率更强而重构代码——这样做是为了使测试更容易，并且使代码更加连贯。

### 摘要

+   功能测试确保代码从给定的输入产生预期的输出。

+   测试通过捕捉错误和简化代码重构，从长远来看可以节省你的时间。

+   手动测试不可扩展，应该用于补充自动化测试。

+   Unittest 和 pytest 是 Python 中两个流行的单元和集成测试框架。

+   测试驱动开发将测试放在首位，根据需求引导你到一个可工作的实现。

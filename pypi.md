* [PyPI](#pypi)
    * [aiohttp](#aiohttp)
    * [Beautiful Soup](#beautiful-soup)
        * [输出](#输出)
            * [Pretty-printing](#pretty-printing)
    * [camelot-py](#camelot-py)
    * [chardet](#chardet)
    * [cssselect](#cssselect)
    * [Django](#django)
        * [settings.py](#settingspy)
    * [Flake8](#flake8)
    * [Flask](#flask)
    * [Gerapy](#gerapy)
    * [IPython](#ipython)
        * [Installation](#installation)
            * [安装IPython内核](#安装ipython内核)
                * [Kernels for Python 2 and 3](#kernels-for-python-2-and-3)
    * [lxml](#lxml)
        * [lxml.html](#lxmlhtml)
            * [解析HTML](#解析html)
                * [解析HTML片段](#解析html片段)
            * [HTML元素方法](#html元素方法)
    * [matplotlib](#matplotlib)
    * [mitmproxy](#mitmproxy)
    * [MySQL-python](#mysql-python)
* [NumPy](#numpy)
    * [NumPy API 参考](#numpy-api-参考)
        * [按主题分类的例程与对象](#按主题分类的例程与对象)
            * [数学函数](#数学函数)
    * [openpyxl](#openpyxl)
* [pandas](#pandas)
    * [pandas用户指南](#pandas用户指南)
        * [索引与选择数据](#索引与选择数据)
        * [选项和设置](#选项和设置)
    * [Pandas API 参考](#pandas-api-参考)
        * [输入/输出](#输入输出)
        * [通用函数](#通用函数)
        * [Series](#series)
        * [DataFrame](#dataframe)
        * [索引对象](#索引对象)
        * [pandas 常见用法](#pandas-常见用法)
    * [pdfplumber](#pdfplumber)
    * [pillow](#pillow)
    * [pip](#pip)
    * [PyMongo](#pymongo)
        * [collection – 集合级操作](#collection--集合级操作)
    * [PyMySQL](#pymysql)
    * [pyquery](#pyquery)
        * [使用伪类](#使用伪类)
        * [pyquery – PyQuery 完整 API](#pyquery--pyquery-完整-api)
    * [pyspider](#pyspider)
    * [redis-py](#redis-py)
    * [Requests](#requests)
        * [快速上手](#快速上手)
        * [高级用法](#高级用法)
        * [API 参考](#api-参考)
    * [SciPy](#scipy)
    * [Scrapy](#scrapy)
    * [Scrapy-Redis](#scrapy-redis)
    * [Scrapy-Splash](#scrapy-splash)
    * [Scrapyd](#scrapyd)
    * [Scrapyd API](#scrapyd-api)
    * [Scrapyd-Client](#scrapyd-client)
    * [Scrapyrt](#scrapyrt)
    * [Selenium](#selenium)
    * [tesserocr](#tesserocr)
    * [Tornado](#tornado)
    * [tushare](#tushare)
    * [wand](#wand)


# PyPI
## aiohttp
用于 [asyncio](https://aiohttp.readthedocs.io/en/stable/glossary.html#term-asyncio) 和 Python 的异步 HTTP 客户端/服务器。  

官方文档：[https://aiohttp.readthedocs.io/en/stable/](https://aiohttp.readthedocs.io/en/stable/)  
GitHub：[https://github.com/aio-libs/aiohttp](https://github.com/aio-libs/aiohttp)  

**库安装**

```sh
$ pip install aiohttp
```

你可能想安装可选的 [cchardet](https://aiohttp.readthedocs.io/en/stable/glossary.html#term-cchardet) 库替换 [chardet](https://aiohttp.readthedocs.io/en/stable/glossary.html#term-chardet) ，因为 [cchardet](https://aiohttp.readthedocs.io/en/stable/glossary.html#term-cchardet) 更快：

```sh
$ pip install cchardet
```

为了通过客户端 API 加速DNS解析你也可以安装 [aiodns](https://aiohttp.readthedocs.io/en/stable/glossary.html#term-aiodns)。高度推荐这个选择：

```sh
$ pip3 install aiodns
```

### Beautiful Soup
官方文档：[https://www.crummy.com/software/BeautifulSoup/bs4/doc](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)  
中文文档：[https://www.crummy.com/software/BeautifulSoup/bs4/doc.zh](https://www.crummy.com/software/BeautifulSoup/bs4/doc.zh/)  
中文文档里有很多错误，而且代码的输出都是基于Python 2的输出。建议直接参考英文文档。    

安装Beautiful Soup  

```sh
$ pip3 install beautifulsoup4
```

**注意**  
这里我们虽然安装的是 beautifulsoup4 这个包，但是在引入的时候却是 bs4。这是因为这个包源代码本身的库文件夹名称就是 bs4，所以安装完成之后，这个库文件夹就被移入到本机 Python3 的 lib 库（/usr/local/lib/python3.6/site-packages）里，所以识别到的库文件名就叫作 bs4。

因此，包本身的名称和我们使用时导入的包的名称并不一定是一致的。  

### 安装解析器
Beautiful Soup支持Python标准库中的HTML解析器,还支持一些第三方的解析器,其中一个是 [lxml](http://lxml.de/) .根据操作系统不同,可以选择下列方法来安装lxml:  

$ apt-get install Python-lxml  

$ easy_install lxml  

$ pip install lxml  

另一个可供选择的解析器是纯Python实现的 [html5lib](http://code.google.com/p/html5lib/) , html5lib的解析方式与浏览器相同,可以选择下列方法来安装html5lib:  

$ apt-get install Python-html5lib  

$ easy_install html5lib  

$ pip install html5lib  

下表列出了主要的解析器,以及它们的优缺点:  

解析器        |使用方法                               |优势  |劣势  
-------------|--------------------------------------|------|------
Python标准库  |BeautifulSoup(markup, "html.parser")  |<ul><li>Python的内置标准库</li><li>执行速度适中</li><li>文档容错能力强</li></ul>  |Python 2.7.3 或 3.2.2 以前的版本中文档容错能力差  
lxml HTML 解析器  |BeautifulSoup(markup, "lxml")  |<ul><li>速度快</li><li>文档容错能力强</li></ul>  |<ul><li>需要安装C语言库</li></ul>  
lxml XML 解析器  |BeautifulSoup(markup, ["lxml-xml"])<br><br>BeautifulSoup(markup, "xml")  |<ul><li>速度快</li><li>唯一支持XML的解析器</li></ul>  |<ul><li>需要安装C语言库</li></ul>  
html5lib  |BeautifulSoup(markup, "html5lib")  |<ul><li>最好的容错性</li><li>以浏览器的方式解析文档</li><li>生成HTML5格式的文档</li></ul>  |<ul><li>速度慢</li><li>不依赖外部扩展</li></ul>  

推荐使用lxml作为解析器,因为效率更高. 在Python2.7.3之前的版本和Python3中3.2.2之前的版本,必须安装lxml或html5lib, 因为那些Python版本的标准库中内置的HTML解析方法不够稳定.  

提示: 如果一段HTML或XML文档格式不正确的话,那么在不同的解析器中返回的结果可能是不一样的。  

从文档中获取所有文字内容  

```python
>>> from bs4 import BeautifulSoup
>>> html_doc = """
... <div bdsfid="72" class="answer_2AM9f">动词加ed的读音主要有三种：<br bdsfid="73">以清辅音结尾的读t,如worked<br bdsfid="74">以浊辅音结尾的读d,如rained.<br bdsfid="75">以t和d结尾的读id.如needed.</div>
... """
>>> soup = BeautifulSoup(html_doc, 'html.parser')
>>> print(soup)

<div bdsfid="72" class="answer_2AM9f">动词加ed的读音主要有三种：<br bdsfid="73"/>以清辅音结尾的读t,如worked<br bdsfid="74"/>以浊辅音结尾的读d,如rained.<br bdsfid="75"/>以t和d结尾的读id.如needed.</div>

>>> print(soup.get_text())

动词加ed的读音主要有三种：以清辅音结尾的读t,如worked以浊辅音结尾的读d,如rained.以t和d结尾的读id.如needed.
              
>>> html_doc2 = soup.prettify()
>>> print(html_doc2)
<div bdsfid="72" class="answer_2AM9f">
 动词加ed的读音主要有三种：
 <br bdsfid="73"/>
 以清辅音结尾的读t,如worked      
 <br bdsfid="74"/>
 以浊辅音结尾的读d,如rained.                                                                                  
 <br bdsfid="75"/>                                                              
 以t和d结尾的读id.如needed.
</div>                                           
                   
>>> soup2 = BeautifulSoup(html_doc2, 'html.parser')                                                            
>>> print(soup2.get_text())

 动词加ed的读音主要有三种：                                                                              

 以清辅音结尾的读t,如worked    
                   
 以浊辅音结尾的读d,如rained.
                                                                                                                         
 以t和d结尾的读id.如needed.                                                 

   
>>>         
```

#### .descendants  
`.contents` 和 `.children` 属性仅包含tag的直接子节点.例如,\<head>标签只有一个直接子节点\<title>  

```python
html_doc = """<html><head><title>The Dormouse's story</title></head>
<body>
<p class="title"><b>The Dormouse's story</b></p>

<p class="story">Once upon a time there were three little sisters; and their names were
<a href="http://example.com/elsie" class="sister" id="link1">Elsie</a>,
<a href="http://example.com/lace" class="sister" id="link2">Lacie</a> and
<a href="http://example.com/tillie" class="sister" id="link3">Tillie</a>;
and they lived at the bottom of a well.</p>

<p class="story">...</p>
"""
from bs4 import BeautifulSoup
soup = BeautifulSoup(html_doc, "html.parser")
```

```python
>>> head_tag = soup.head
>>> head_tag.contents
[<title>The Dormouse's story</title>]
>>>
```

但是\<title>标签本身也有一个子节点:字符串 “The Dormouse’s story”。这种情况下字符串 “The Dormouse’s story”也属于\<head>标签的子孙节点. `.descendants` 属性可以让你对所有tag的子孙节点进行递归遍历：其直接子节点，直接子节点的子孙节点，等等：  

```python
>>> for child in head_tag.descendants:
...     print(child)
... 
<title>The Dormouse's story</title>
The Dormouse's story
>>>
```

`.descendants` 的返回类型是生成器。  

```python
>>> type(soup.descendants) 
<class 'generator'>
>>>
```

上面的例子中, \<head>标签只有一个子节点,但是有2个子孙节点:\<title>节点和\<title>的子节点, `BeautifulSoup` 对象仅有一个直接子节点(\<html>节点),却有很多子孙节点:  

```python
>>> len(list(soup.children))
1
>>> len(list(soup.descendants)) 
26
>>>
```

## 输出
### Pretty-printing
`prettify()` 方法将Beautiful Soup的文档树格式化后以Unicode编码输出,每个XML/HTML标签都独占一行

```python
>>> from bs4 import BeautifulSoup
>>> html = '<a href="http://example.com/">I linked to <i>example.com</i></a>'
>>> soup = BeautifulSoup(html, 'lxml')
>>> print(soup.prettify())
<html>
 <body>
  <a href="http://example.com/">
   I linked to
   <i>
    example.com
   </i>
  </a>
 </body>
</html>
>>>
```

`BeautifulSoup` 对象和它的tag节点都可以调用 `prettify()` 方法:

```python
>>> print(soup.a.prettify())
<a href="http://example.com/">
 I linked to
 <i>
  example.com
 </i>
</a>
>>> print(soup.i.prettify())
<i>
 example.com
</i>
>>>
```  

## camelot-py
安装时的包名叫camelot-py，导入时的包名叫 camelot，安装camelot-py时会自动安装pypdfium2，但不会安装pillow，而pillow是完整使用pypdfium2功能所必须的，如安装camelot-py时，需同时安装pillow。  

camelot-py的主要作用之一是将PDF转换为Excel，封装强大，只需很少的代码就能完成任务，但对于那些Excel结构清晰的PDF，即通过Excel转换功能将Excel文件转换成PDF的文件，使用pdfplumber效果更好。 

camelot-py 官方文档：[https://camelot-py.readthedocs.io/en/latest/index.html](https://camelot-py.readthedocs.io/en/latest/index.html) 

安装依赖 ghostscript 
Debian系统： 
apt install ghostscript 

安装 camelot-py 
pip install camelot-py pillow 

将PDF文件转换为Excel文件  

```python
>>> import camelot
>>> tables = camelot.read_pdf('documents/2024-2025学年深圳市罗湖区幼儿园办学基本信息表.pdf', pages='all')
>>> tables.export('documents/幼儿园camelot.xlsx', f='excel')
>>> 
```

## chardet
官方文档：[https://chardet.readthedocs.io/en/latest/index.html](https://chardet.readthedocs.io/en/latest/index.html)

```python
>>> import urllib
>>> rawdata = urllib.urlopen('http://yahoo.co.jp/').read()
>>> import chardet
>>> chardet.detect(rawdata)
{'encoding': 'EUC-JP', 'confidence': 0.99}
```

```python
import urllib.request
import chardet


proxy_handler = urllib.request.ProxyHandler(proxies={'https': 'https://127.0.0.1:11824'})
opener = urllib.request.build_opener(proxy_handler)
page = opener.open('https://www.google.com')
print(chardet.detect(page.read()))
```

上面代码的运行结果为：

```
{'encoding': 'ISO-8859-1', 'confidence': 0.73, 'language': ''}
```

## cssselect
cssselect: 适用于Python的CSS选择器  
[https://cssselect.readthedocs.io/en/latest/](https://cssselect.readthedocs.io/en/latest/)

*cssselect* 解析 [CSS3 选择器](https://www.w3.org/TR/selectors-3/) 并将它们转换成 [XPath 1.0](https://www.w3.org/TR/xpath/) 表达式。这些表达式可以被用在 [lxml](http://lxml.de/) 或另一个 XPath 引擎中，用于在XML或HTML文档中查找匹配的元素。

在它被提取出来作为一个独立的项目以前，这个模块过去一直作为 `lxml.cssselect` 存在于lxml中。

安装  
`pip install cssselect`  

## Django
Django官网  
[https://www.djangoproject.com](https://www.djangoproject.com)

### 安装Django  
pip3 install Django

#### settings.py
**ALLOWED_HOSTS**

默认值：[]（空列表）

一个表示 Django 站点可以服务的主机/域名名称的字符串列表。

当 **DEBUG** 为 True 且 **ALLOWED_HOSTS** 为空时，针对列表 **['localhost', '127.0.0.1', '[::1]']** 中的主机是有效的。
<br><br>

**TIME_ZONE**

默认值： **'America/Chicago'**

一个表示时区的字符串。看[时区列表](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)。

**注解**

自从 Django 第一版发布将 **TIME_ZONE** 设置为 **'America/Chicago'** 以来，全局设置 (如果你的项目的 **settings.py** 中什么都没定义则使用) 保持 **'America/Chicago'** 是为了向后兼容。新项目模板默认为 **'UTC'**。

### django.contrib.auth
django.contrib.auth 是 Django 开发的认证框架，它提供 “组和用户” 相关功能。  

### 创建项目
创建一个名为mysite的项目  
$ django-admin startproject mysite  

#### 创建一个应用
创建一个名为web的应用  
$ python3 manage.py startapp web  

创建应用后需要修改项目的urls.py文件，将新应用添加到urlpatterns中。  

{% 和 {{ 标签是 Django 模板语言的一部分。
## Flake8
GitHub：[https://github.com/pycqa/flake8](https://github.com/pycqa/flake8)  
官方文档：[https://flake8.pycqa.org/en/latest/](https://flake8.pycqa.org/en/latest/)  

### 使用 Flake8  
#### 选择和忽略违规
##### 使用 Flake8 忽略违规  
**行内忽略错误**  
在某些情况下，我们可能不想忽略整个项目的错误代码（或错误代码类别）。 相反，我们可能希望忽略特定行上的特定错误代码。 让我们以这样的一行为例  

```python
example = lambda: 'example'
```

有时我们真的需要这么简单的东西。 我们可以代替像往常一样定义一个函数。请注意，在某些情况下，这会使人从实际发生的事情上分心。 在这些情况下，我们还可以这样做：  

```python
example = lambda: 'example'  # noqa: E731
```

这只会忽略 pycodestyle 检查 lambda 赋值并生成 `E731` 的错误。 如果行内还有其他错误，则会报告这些错误。 `# noqa` 不区分大小写，如果没有冒号，`# noqa` 之后的部分将被忽略。  

**注意**  
如果我们想要禁用 **Flake8** 遵守 `#noqa` 注释，我们可以引用 `flake8 --disable-noqa`。  

如果我们希望忽略多个错误，我们可以列出所有错误，并用逗号分隔它们：  

```python
# noqa: E731,E123
```

最后，如果我们有一个特别糟糕的代码行，我们可以简单地使用 `#noqa`，后面没有任何内容，忽略每个错误。  

`# noqa: ...` 部分之前和之后的内容将被忽略，因此多条注释可能会出现在一行上。 这里有几个例子：  

```python
# mypy requires `# type: ignore` to appear first
x = 5  # type: ignore  # noqa: ABC123

# can use to add useful user information to a noqa comment
y = 6  # noqa: ABC456  # TODO: will fix this later
```

### Flask
GitHub：[https://github.com/pallets/flask](https://github.com/pallets/flask)  
官方文档：[http://flask.pocoo.org](http://flask.pocoo.org)  
中文文档：[http://docs.jinkan.org/docs/flask](http://docs.jinkan.org/docs/flask/)  

安装Flash

```sh
$ pip3 install flask
```

### Gerapy
GitHub：[https://github.com/Gerapy/Gerapy](https://github.com/Gerapy/Gerapy)  
PyPI：[https://pypi.org/project/gerapy/](https://pypi.org/project/gerapy/)  

**安装Gerapy**

```sh
pip3 install gerapy
```

## IPython
官方文档：[https://ipython.readthedocs.io/en/stable/index.html](https://ipython.readthedocs.io/en/stable/index.html)

### Installation
#### 安装IPython内核
##### Kernels for Python 2 and 3
If you’re running Jupyter on Python 3, you can set up a Python 2 kernel like this:

```
python2 -m pip install ipykernel
python2 -m ipykernel install --user
```

**On Windows:**  

```
py -2 -m pip install ipykernel
py -2 -m ipykernel install --user
```

If you’re running Jupyter on Python 2 and want to set up a Python 3 kernel, follow the same steps, replacing `2` with `3`.

The last command installs a [kernel spec](https://jupyter-client.readthedocs.io/en/latest/kernels.html#kernelspecs) file for the current python installation. Kernel spec 文件是JSON文件，可以被普通文本编辑器浏览和修改。

### 教程
#### 内置魔法命令
**注意**

To Jupyter users: Magics are specific to and provided by the IPython kernel. Whether Magics are available on a kernel is a decision that is made by the kernel developer on a per-kernel basis. 为了正确地工作，Magics 必须使用一个在底层语言中无效的语法元素。例如，the IPython kernel uses the `%` syntax element for Magics as `%` is not a valid unary operator in Python. 然而，`%` 可能在其它语言中有意义。

**%load**  
加载代码到当前的前端。

用法：  
%load [options] source

其中 source 可以是一个文件名，URL，输入历史范围，宏，或者用户命名空间中的元素

用法举例：  

```
%load myfile.txt
%load temp.py
```

## lxml
官方网站：[https://lxml.de](https://lxml.de)  
GitHub：[https://github.com/lxml/lxml](https://github.com/lxml/lxml)  

安装lxml

```sh
$ pip3 install lxml
```

### lxml.html
从版本2.0开始，lxml 与一个用于处理 HTML 的独立的 Python 包（lxml.html）一起发布了。它基于 lxml 的 HTML 解析器，但它提供一个特殊的元素API用于 HTML 元素，以及一些用于常见HTML处理任务的工具。

### 解析HTML
#### 解析HTML片段
有几个可用于解析HTML的函数：

**fromstring(string):**  
返回 document_fromstring 或者 fragment_fromstring，基于字符串看起来是否像是一个完整的文档，或者仅仅是一个片段。

### HTML元素方法
HTML元素除了拥有ElementTree的所有方法，还包含一些额外的方法：

**.text_content():**  
返回元素及其子元素的内容，且不带标记。

**.cssselect(expr):**  
使用一个CSS选择器表达式，从这个元素和它的子元素中选择元素。(注意 .xpath(expr) is also available as on all lxml elements.)【该方法返回的是一个由 lxml.html.HtmlElement 类型的元素构成的列表】

```python
>>> import lxml.html
>>> from urllib.request import urlopen
>>> html = urlopen('http://example.webscraping.com/places/default/view/Afghanistan-1').read().decode()
>>> tree = lxml.html.fromstring(html)
>>> type(tree)
<class 'lxml.html.HtmlElement'>
>>> area = tree.cssselect('table > tr#places_area__row > td.w2p_fw')
>>> type(area)
<class 'list'>
>>> area = tree.cssselect('table > tr#places_area__row > td.w2p_fw')[0]
>>> type(area)
<class 'lxml.html.HtmlElement'>
>>> area = tree.cssselect('table > tr#places_area__row > td.w2p_fw')[0].text_content()
>>> type(area)
<class 'lxml.etree._ElementUnicodeResult'>
>>> print(area)
647,500 square kilometres
>>>
```

## matplotlib
PyPI链接：[https://pypi.org/project/matplotlib/](#https://pypi.org/project/matplotlib/)  

### 安装matplotlib
pip install matplotlib

引用 matplotlib API 通常使用标准约定：  

```python
import matplotlib.pyplot as plt

# 如果你正在使用 Jupyter Notebook，你可能也想运行下面这行代码，以便在你的 notebook 中显示你的代码：

%matplotlib inline
```

### 用法
简单的折线图  

```python
>>> import matplotlib.pyplot as plt
>>> x_data = ['01', '02', '03', '04', '05']
>>> y_data = [1.1, 1.5, 1.7, 2.0, 2.5]
>>> plt.plot(x_data, y_data)
>>> plt.xlabel('month')  # 设置x轴的标签
>>> plt.ylabel('ratio')  # 设置y轴的标签
>>> plt.title('600031')  # 设置绘图的标题
>>> plt.show()
>>>
```

![简单的折线图](img/simple_matplotlib_1.png)  

### matplotlib.pyplot.plot
Plot y versus x as lines and/or markers.

Call signatures:  
plot([x], y, [fmt], \*, data=None, \*\*kwargs)  

可选参数 *fmt* 是一种用于定义基本格式如颜色，标记及线条样式的简单方式。

#### 格式化字符串
格式字符串由颜色，标记及线条的一部分组成：

`fmt = '[marker][line][color]'`

**标记**  

字符 |描述
-----|----
'.'  |点标记
'o'  |圆标记

**线条风格**  

字符 |描述
-----|-----
'-'  |实线风格
'--' |虚线风格

**颜色**  

支持的颜色缩写是单个字母代码

字符 |颜色
-----|-----
'b'  |blue
'g'  |green
'r'  |red
'c'  |cyan
'm'  |magenta
'y'  |yellow
'k'  |black
'w'  |white

### mitmproxy
GitHub：[https://github.com/mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy)  
官方网站：[https://mitmproxy.org](https://mitmproxy.org)  
官方文档：[https://docs.mitmproxy.org/stable/](https://docs.mitmproxy.org/stable/)  
mitmdump：[https://docs.mitmproxy.org/stable/tools-mitmdump/](https://docs.mitmproxy.org/stable/tools-mitmdump/)  
下载地址：[https://github.com/mitmproxy/mitmproxy/releases](https://github.com/mitmproxy/mitmproxy/releases)  
DockerHub：[https://hub.docker.com/r/mitmproxy/mitmproxy](https://hub.docker.com/r/mitmproxy/mitmproxy)  

#### 安装mitmproxy  

**Windows平台**  
到 [https://github.com/mitmproxy/mitmproxy/releases](https://github.com/mitmproxy/mitmproxy/releases) 页面下载 mitmproxy-4.0.1-windows-installer.exe 文件，之后双击即可安装。

**Linux平台**  
CentOS 7.6.1810  
到 [https://github.com/mitmproxy/mitmproxy/releases](https://github.com/mitmproxy/mitmproxy/releases) 页面下载 mitmproxy-3.0.3-linux.tar.gz 文件，因为 mitmproxy 3.0.3 以上的版本要求glibc的版本为2.18，而CentOS 7.6的glibc版本为2.17，所以无法使用更新版本的mitmproxy。

```sh
$ cd /usr/local/bin
$ wget https://github.com/mitmproxy/mitmproxy/releases/download/v3.0.3/mitmproxy-3.0.3-linux.tar.gz
$ tar zxvf mitmproxy-3.0.3-linux.tar.gz
$ rm -f mitmproxy-3.0.3-linux.tar.gz
```

`tar zxvf mitmproxy-3.0.3-linux.tar.gz` 命令会将 mitmproxy-3.0.3-linux.tar.gz 文件中的三个可执行文件解压到当前目录，这三个可执行文件分别是mitmproxy、mitmdump和mitmweb。

**macOS平台**  

```sh
$ brew install mitmproxy
```

#### 配置mitmproxy证书
运行mitmdump命令以产生CA证书（产生的CA证书在用户的HOME目录下的.mitmproxy目录，Windows为 `%USERPROFILE%\.mitmproxy`，Linux及macOS为 `~/.mitmproxy`），并启动mitmdump；

证书及其说明

名称                    |描述
-----------------------|------------------------------------
mitmproxy-ca-cert.p12  |PKCS12 格式的证书，适用于Windows平台
mitmproxy-ca-cert.pem  |PEM 格式证书，适用于大多数非Windows平台

**Windows平台**  
1. 双击 mitmproxy-ca-cert.p12，之后“下一步”即可，在“私钥保护”界面不用设置密码，直接“下一步”；
2. 在“证书存储”界面选择“将所有的证书都放入下列存储”——“受信任的根证书颁发机构”；

**macOS平台**  
1. 双击 mitmproxy-ca-cert.pem 文件，之后点击“添加”；
2. 在“钥匙串访问”窗口中找到“mitmproxy”，之后双击该证书，然后展开“信任”，在“使用此证书时”后面的下拉选项框中选择“始终信任”即可。

**Android平台**  
在移动设备上配置正确的代理设置（配置代理前要在PC上启动mitmdump），然后访问 http://mitm.it 。之后点击Android图标下载证书，下载完成后会提示安装，填好证书名称再点确定即可。


## MySQL-python
简介：Python interface to MySQL  
官方主页：[https://pypi.org/project/MySQL-python/](https://pypi.org/project/MySQL-python/)  
这个包（最新的发布日期是2014-01-03）至今都不支持 Python 3，且这个库需要编译安装，安装前需要安装 MySQL 和 Python 的开发包，MySQL 的 Python 接口不建议使用这个库。  

### 项目描述

MySQLdb is an interface to the popular [MySQL](http://www.mysql.com/) database server for Python. 设计目标是：

* Compliance with Python database API version 2.0 [[PEP-0249](http://www.python.org/peps/pep-0249.html)]  
* Thread-safety  
* Thread-friendliness (threads will not block each other)  

当前支持 MySQL-3.23 到 5.5 以及 Python-2.4 到 2.7 。未来的版本将支持 Python-3.0 。支持 PyPy 。

安装 MySQL-python  
`pip install MySQL-python`  

**用法**  

```python
>>> import MySQLdb
>>>
```

**注意：** 安装 MySQL-python 库以后，导入的模块名是 **MySQLdb**。

# NumPy
习惯上，我们按以下方式导入numpy：

```python
import numpy as np
```

### NumPy: 初学者的绝对基础
#### 欢迎来到 NumPy!
NumPy (**Numerical Python**) 是一个开源的 Python 库，它几乎用于科学与工程学的每一个领域。NumPy API 广泛用于 Pandas, SciPy, Matplotlib, scikit-learn, scikit-image 以及大多数其它数据科学及与科学有关的 Python 包。

**ndarray** —— a homogeneous n-dimensional array（一个同类型的N维数组）

#### 关于 arrays 的更多信息
NumPy **ndarray** 类被用于表示矩阵及向量。一个**向量**是一个一维数组 (行向量和列向量之间没有区别)，而一个**矩阵**指的是一个二维数组。对于 **3-D** 或 更高维度的数组，通常使用术语张量。  

在 NumPy 中，维被称为**坐标轴**。   

**ndarray.ndim** 将高速你数组的坐标轴或者维的个数。  

**ndarray.shape** 将显示一个整型数元组用以表明数组的每个维所存储的元素的个数。例如，如果你有一个2行3列的2维数组，则你的数组的形状是 (2, 3)。
<br><br>

## NumPy API 参考
### 按主题分类的例程与对象
#### 数学函数
##### numpy.nan_to_num
```py
numpy.nan_to_num(x, copy=True, nan=0.0, posinf=None, neginf=None)
```

将 NaN 替换为 0，将无穷大替换为较大的有限数值（默认行为），或者使用用户通过 [nan](https://numpy.org/doc/stable/reference/constants.html#numpy.nan)、*posinf* 和/或 *neginf* 关键字指定的数值进行替换。

**参数：**  
**x：** ***标量或类数组***  
输入数据。如果 x 是有限值，则直接返回其本身。

**nan：** ***整型数、浮点数或布尔值或者整型数、浮点数或布尔值的类数组，可选的***  
用于填充 NaN 值的值。如果没有传入值，则使用 0.0 代替 NaN 值。

**返回值：**  
**out：** ***ndarray***  
x，其中的非有限值已被替换。如果 [copy](https://numpy.org/doc/stable/reference/generated/numpy.copy.html#numpy.copy) 为 False，这可能是 x 本身。  

```py
>>> df = pd.DataFrame(data={"cost": [20, 30, np.nan, 40]})
>>> df.cost
0    20.0
1    30.0
2     NaN
3    40.0
Name: cost, dtype: float64
>>> df['price'] = df['cost'] + 10
>>> df
   cost  price
0  20.0   30.0
1  30.0   40.0
2   NaN    NaN
3  40.0   50.0
>>> np.nan + 10    # NaN 与任何值想加都等于 NaN
nan
>>> df.loc[2, 'cost']
np.float64(nan)
>>> type(df.loc[2, 'cost'])
<class 'numpy.float64'>
>>> df.loc[2, 'cost'] + 10
np.float64(nan)
>>> np.nan_to_num(df.loc[2, 'cost'], nan=0.0)
np.float64(0.0)
>>> np.nan_to_num(df.loc[2, 'cost'], nan=0.0) + 10
np.float64(10.0)
>>> np.nan_to_num(df['cost'], nan=0.0)
array([20., 30.,  0., 40.])
>>> df['new_price'] = np.nan_to_num(df['cost'], nan=0.0) + 10
>>> df
   cost  price  new_price
0  20.0   30.0       30.0
1  30.0   40.0       40.0
2   NaN    NaN       10.0
3  40.0   50.0       50.0
>>> np.nan_to_num(5, nan=0.0)  # 有限值直接返回其本身
np.int64(5)
>>>
```

NaN 与任何值想加都等于 NaN。
<br><br>

### numpy.arange
numpy.**arange**([*start*, ]*stop*, [*step*, ]*dtype=None*)  
在指定的区间内返回等间距的值。

```python
>>> np.arange(3)
array([0, 1, 2])
>>> type(np.arange(3))
<class 'numpy.ndarray'>
>>>
```

返回值：  
类型：*ndarray*  

### numpy.ndarray.reshape
方法  

ndarray.**reshape**(*shape, order='C'*)  
返回一个包含相同数据的新的形状的数组。

完整的文档请参考 [numpy.reshape](https://numpy.org/doc/stable/reference/generated/numpy.reshape.html#numpy.reshape)。

**另请参考：**  
[numpy.reshape](https://numpy.org/doc/stable/reference/generated/numpy.reshape.html#numpy.reshape) 等价函数

**注意**  
与自由函数 [numpy.reshape](https://numpy.org/doc/stable/reference/generated/numpy.reshape.html#numpy.reshape) 不同，这个 [ndarray](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) 方法允许形状参数的元素作为单独的参数被传递。例如，`a.reshape(10, 11)` 等同于 `a.reshape((10, 11))`。

```python
>>> a = np.arange(6)
>>> type(a)
<class 'numpy.ndarray'>
>>> a.reshape(3, 2)
array([[0, 1],
       [2, 3],
       [4, 5]])
>>> np.arange(6).reshape(3, 2)
array([[0, 1],
       [2, 3],
       [4, 5]])
>>>
```

### numpy.random.randn
numpy.random.**randn**(*d0, d1, ..., dn*)  
如果没有指定参数则返回一个随机的浮点数。  

**参数：**  
整型数，可选的

**返回值：**  
浮点数或者 ndarray 类型的数组  

```python
>>> np.random.randn()
-1.2479550666117432
```

```python
>>> np.random.randn(2, 3)
array([[ 2.19473825,  1.1897689 , -0.27926663],
       [ 0.16774206,  0.05763704,  0.54997363]])
>>> type(np.random.randn(2, 3))
<class 'numpy.ndarray'>
>>> df =pd.DataFrame(np.random.randn(2, 3), columns=list('ABC'))
>>> df
          A         B         C
0 -0.150573 -0.545417  0.112082
1 -0.238589  1.684458  0.141182
>>>
```

`pd.DataFrame(np.random.randn(2, 3), columns=list('ABC'))` 返回的是一个2行3列的 DataFrame。  

```python
>>> np.random.randn(3)
array([-1.00131874, -1.56444553, -0.44134847])
>>> np.random.randn(3, 1)
array([[1.22019482],
       [0.47821871],
       [2.00688915]])
>>> pd.DataFrame(np.random.randn(3))
          0
0  1.348695
1 -0.592470
2 -2.501976
>>> pd.DataFrame(np.random.randn(3, 1))
          0
0 -2.009443
1  1.227551
2  0.116526
>>>
```

通过 np.random.randn() 来构建 DataFrame 时，np.random.randn() 的第一个参数表示行数，第二个参数表示列数，如果第二个没有，则表示列数为 1。  

```python
>>> s1 = pd.Series(np.random.randn(3), index=list('abc'))
>>> s1
a   -0.276098
b    0.571327
c   -0.605284
dtype: float64
>>>
```

构建 Series 的数据必须是一维的，所以通过 np.random.randn() 来构建 Series 对象时只能使用一个参数。  

### numpy.reshape
numpy.**reshape**(*a, newshape, order='C'*)  
在不改变数组数据的前提下给出一个新的数组形态。

**参数：**  
**a：** **_array_like_**  
需要被改造的数组。  

**newshape：**  
*整型数或者整型数元组*  
新的形状应该与原始的形状相兼容。  

**返回值：**  
**reshaped_array：** **_ndarray_** 类型  

**另请参考：**  
[ndarray.reshape](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.reshape.html#numpy.ndarray.reshape) 等价方法。

```python
>>> a = np.arange(6).reshape((3, 2))
>>> a
array([[0, 1],
       [2, 3],
       [4, 5]])
>>>
```

### 术语表
**along an axis**  
参考链接：[https://docs.scipy.org/doc/numpy-1.10.0/glossary.html](https://docs.scipy.org/doc/numpy-1.10.0/glossary.html)  
轴被用于定义超过一维的数组。一个 2 维的数组有两个对应的轴：第一个垂直向下穿过行 (axis 0)，而第二个水平运行穿过列 (axis 1)。  

许多操作可以沿着一个轴发生。例如，we can sum each row of an array, in which case we operate along columns, or axis 1:  

```python
>>> x = np.arange(12).reshape((3, 4))
>>> x
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
>>> x.sum(axis=1)
array([ 6, 22, 38])
>>>
```

**along an axis**  
参考链接：[https://numpy.org/doc/stable/glossary.html](https://numpy.org/doc/stable/glossary.html)  
沿着数组 **a** 的*轴 n* 的一个操作的行为就好像它的参数是数组 **a** 的分片，并且每个分片都有一个连续的轴 *n* 索引。    

例如，如果 **a** 是一个 3 x *N* 数组，一个沿轴 0 的操作行为就好像它的参数是一个包含每一行分片的数组一样：  

```python
>>> np.array((a[0,:], a[1,:], a[2,:]))
```

为使它更具体，我们可以选择操作数组逆转的函数 [numpy.flip](https://numpy.org/doc/stable/reference/generated/numpy.flip.html#numpy.flip)，它接受一个 **axis** 参数。我们构造一个 3 x 4 的数组 **a**：  

```python
>>> a = np.arange(12).reshape(3, 4)
>>> a
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
>>> 
```

沿轴 0 反转 (the row axis)   

```python
>>> np.flip(a, axis=0)
array([[ 8,  9, 10, 11],
       [ 4,  5,  6,  7],
       [ 0,  1,  2,  3]])
>>> 
```

回顾沿一个轴的定义，沿轴 0 翻转对待它的参数就好像它是  

```python
>>> np.array((a[0,:], a[1,:], a[2,:]))
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
>>>
```

而 **np.flip(a,axis=0)** 的结果是反转分片：  

```python
>>> np.array((a[2,:], a[1,:], a[0,:]))
array([[ 8,  9, 10, 11],
       [ 4,  5,  6,  7],
       [ 0,  1,  2,  3]])
>>> 
```

三维数组  

```python
>>> a = np.arange(27).reshape(3, 3, 3)                                                            
>>> a
array([[[ 0,  1,  2],
        [ 3,  4,  5],
        [ 6,  7,  8]],

       [[ 9, 10, 11],
        [12, 13, 14],
        [15, 16, 17]],

       [[18, 19, 20],
        [21, 22, 23],
        [24, 25, 26]]])
>>> a[0,:,:]
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])
>>> a[:,0,:]
array([[ 0,  1,  2],
       [ 9, 10, 11],
       [18, 19, 20]])
>>> a[:,:,0]
array([[ 0,  3,  6],
       [ 9, 12, 15],
       [18, 21, 24]])
>>> a.sum(axis=0)     
array([[27, 30, 33],
       [36, 39, 42],
       [45, 48, 51]])
>>> a[0,:,:] + a[1,:,:] + a[2,:,:]   
array([[27, 30, 33],
       [36, 39, 42],
       [45, 48, 51]])
>>> a.sum(axis=1)
array([[ 9, 12, 15],
       [36, 39, 42],
       [63, 66, 69]])
>>> a[:,0,:] + a[:,1,:] + a[:,2,:]      
array([[ 9, 12, 15],
       [36, 39, 42],
       [63, 66, 69]])
>>> a.sum(axis=2)
array([[ 3, 12, 21],
       [30, 39, 48],
       [57, 66, 75]])
>>> a[:,:,0] + a[:,:,1] + a[:,:,2]     
array([[ 3, 12, 21],
       [30, 39, 48],
       [57, 66, 75]])
>>> 
```

## openpyxl
介绍：openpyxl is a Python library to read/write Excel 2010 xlsx/xlsm/xltx/xltm files.  

**安装**  

```sh
pip install openpyxl
```

如果需要将 pandas DataFrame 数据导出为 Excle 文件，则必须安装 openpyxl。  

# pandas
官方网站：[https://pandas.pydata.org](https://pandas.pydata.org)  
PyPi主页：[https://pypi.org/project/pandas/](https://pypi.org/project/pandas/)  
pandas 参考手册：[https://pandas.pydata.org/pandas-docs/stable/reference/index.html](https://pandas.pydata.org/pandas-docs/stable/reference/index.html)  

### 安装pandas
$ pip install pandas  

习惯上，我们按以下方式导入：  

```python
import pandas as pd
```

## pandas用户指南
### 索引与选择数据
**注意**  
Python 和 NumPy 的索引运算符 `[]` 以及属性运算符 `.` 能够在各种使用场景下快速便捷地访问 pandas 数据结构。这使得交互式操作更加直观——如果你已经熟悉 Python 字典和 NumPy 数组的用法，几乎无需额外学习新知识。然而，由于待访问数据的类型无法事先确定，直接使用这些标准运算符在性能优化方面存在一定的局限性。因此，在生产代码中，我们建议你充分利用本章所介绍的经过优化的 pandas 数据访问方法。

#### 索引的不同选择
为了支持更明确的位置，对象选择已经添加了一些用户要求的基本索引。Pandas 现在支持三种类型的多轴索引。

* .loc 主要是基于标签，但是也可以和一个布尔数组一起使用。当元素没有找到时 .loc 将抛出 KeyError 。允许的输入是： 

    * 一个单一的标签，例如 5 或者 'a' (注意 5 被解释为一个索引标签。这种用法 **不是** 沿着索引位置的一个整型数。)。

    * 一个列表或标签数组 ['a', 'b', 'c']。

    * 一个标签分片对象 `'a':'f'` (注意与通常的 python 分片相反，当起点（'a'）和终点（'f'）都在索引中出现时，它们将都被包含！参见 [标签分片](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-slicing-with-labels) 及 [端点被包含](https://pandas.pydata.org/pandas-docs/stable/user_guide/advanced.html#advanced-endpoints-are-inclusive)。)

    * 一个布尔数组 (所有 NA 值都将被当作 False)。

    * A callable function with one argument (the calling Series or DataFrame) and that returns valid output for indexing (one of the above).

  更多信息参见 [通过标签选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-label)。

* .iloc 主要是基于位置的整型数 (从 0 到 轴的长度减1)，但也可以和一个布尔数组一起使用。如果请求的索引在界外，则 .iloc 将抛出 IndexError，除了分片索引，因为分片索引允许界外索引。 (这与 Python/NumPy 的 *分片* 语义一致)。允许的输入是：

    * 一个整型数，例如 5。

    * 一个整型数列表或数组 [4, 3, 0]。

    * 一个整型数分片对象 1:7。

    * 一个布尔数组 (所有 NA 值都将被作为 False)。

    * A callable function with one argument (the calling Series or DataFrame) and that returns valid output for indexing (one of the above).

  更多信息请参考 [根据位置选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-integer)，[高级索引](https://pandas.pydata.org/pandas-docs/stable/user_guide/advanced.html#advanced) 和 [高级层次结构](https://pandas.pydata.org/pandas-docs/stable/user_guide/advanced.html#advanced-advanced-hierarchical)。

* .loc，.iloc，以及 [] 索引可以接受一个可调用对象作为索引。更多信息参见 [通过可调用对象选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-callable)。

用多轴筛选从一个对象中获取值使用下面的记法 (以 .loc 为例，但下面的例子也适用于 .iloc)。任何轴存取器都可以是空分片 `:`。忽略轴的规格会假定轴为 `:`，例如 `p.loc['a']` 等同于 `p.loc['a', :]`。

对象类型   |索引  
----------|------
Series    |s.loc[indexer]  
DataFrame |df.loc[row_indexer,column_indexer]  

```python
>>> import numpy as np
>>> import pandas as pd
>>> df = pd.DataFrame(np.arange(16).reshape(4, 4), columns=list('ABCD'), index=list('1234'))
>>> df
    A   B   C   D
1   0   1   2   3
2   4   5   6   7
3   8   9  10  11
4  12  13  14  15
>>> df.loc['1']              # 获取第'1'行的数据
A    0
B    1
C    2
D    3
Name: 1, dtype: int32
>>> df.loc['1', :]           # 获取第'1'行的数据
A    0
B    1
C    2
D    3
Name: 1, dtype: int32
>>> df.loc['1', 'B':]        # 获取第'1'行从'B'列开始的数据
B    1
C    2
D    3
Name: 1, dtype: int32
>>> df.loc['1', ['B', 'D']]  # 获取第'1'行'B'列和'D'列的数据
B    1
D    3
Name: 1, dtype: int32
>>>
```

#### 基础
就像在[上一节](https://pandas.pydata.org/pandas-docs/stable/user_guide/basics.html#basics)中介绍数据结构时提到的那样，`[]` 索引 (对于那些熟悉在 Python 中实现类行为的人来说，这亦称 `__getitem__`) 的主要功能是选出低维切片。下表展示的是当使用 `[]` 索引 pandas 对象时返回值的类型：

对象类型    |选择           |返回值类型  
-----------|---------------|-----------
Series     |series[label]  |scalar value  
DataFrame  |frame[colname] |`Series` corresponding to colname  

你可以给 `[]` 传递一个关于列的列表，然后按该列表中的顺序选择列。多列也可以通过这种方式来设置：  

```python
>>> df = pd.DataFrame(np.arange(16).reshape(4, 4), columns=list('ABCD'), index=list('1234'))
>>> df
    A   B   C   D
1   0   1   2   3
2   4   5   6   7
3   8   9  10  11
4  12  13  14  15
>>> df[['D', 'B']]
    D   B
1   3   1
2   7   5
3  11   9
4  15  13
>>>
```

#### 属性访问
你可以直接访问 Series 的一个索引或者 DataFrame 的一个列，就像访问一个属性一样：  

```python
>>> sa = pd.Series([1, 2, 3], index=list('abc'))
>>> sa.b
2
>>>
```

```python
>>> dfa = df.copy()
>>> dfa.A
1     0
2     4
3     8
4    12
Name: A, dtype: int32
>>>
```

**警告**  
* 如果一个属性与一个已存在的方法名冲突了，则该属性将不可用，例如 `s.min` 是不被允许的，但 `s['min']` 是可以的。  

你也可以将一个字典赋值给 DataFrame 的一个行：  

```python
>>> x = pd.DataFrame({'x': [1, 2, 3], 'y': [3, 4, 5]})
>>> x.iloc[1] = {'x': 9, 'y': 99}
>>> x
   x   y
0  1   3
1  9  99
2  3   5
>>>
```

你可以使用属性访问来修改一个已存在的 Series 元素或者 DataFrame 列，但是要小心；如果你尝试使用属性访问来创建一个新列，它将创建一个新属性而不是一个新列。在 0.21.0 及更新的版本中，这将抛出一个 `UserWarning`：  

```python
>>> df = pd.DataFrame({'one': [1., 2., 3.]})
>>> df.two = [4, 5, 6]
__main__:1: UserWarning: Pandas doesn't allow columns to be created via a new attribute name - see https://pandas.pydata.org/pandas-docs/stable/indexing.html#attribute-access
>>> df
   one
0  1.0
1  2.0
2  3.0
>>>
```

#### 切片范围
沿任意轴切片范围的最稳健及一致的方式在 [按位置选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-integer) 章节的 `.iloc` 方法的详述中描述。从现在起，我们解释使用 `[]` 运算符分片的语法。

对于 Series，当使用一个 ndarray 时，句法正确地工作，返回一个值切片及对应的标签：  

```python
In [945]: s[:5]              
Out[945]: 
2000-01-01    0.934894
2000-01-02   -1.052417
2000-01-03   -1.239888
2000-01-04   -1.125825
2000-01-05   -0.768745
Freq: D, Name: A, dtype: float64

In [946]: s[::2]             
Out[946]: 
2000-01-01    0.934894
2000-01-03   -1.239888
2000-01-05   -0.768745
2000-01-07    0.593572
Freq: 2D, Name: A, dtype: float64

In [947]: s[::-1]            
Out[947]: 
2000-01-08   -0.868615
2000-01-07    0.593572
2000-01-06   -1.268688
2000-01-05   -0.768745
2000-01-04   -1.125825
2000-01-03   -1.239888
2000-01-02   -1.052417
2000-01-01    0.934894
Freq: -1D, Name: A, dtype: float64
```

对于 DataFrame，`[]` 中的切片切割行。这大大提高了便利性，因为这是一个如此常用的操作。

```python
In [949]: df[:3]             
Out[949]: 
                   A         B         C         D
2000-01-01  0.934894  1.246335  1.000530  0.468386
2000-01-02 -1.052417 -0.121034  0.004829  2.353777
2000-01-03 -1.239888  0.839079  0.449671  0.404814

In [950]: df[::-1]           
Out[950]: 
                   A         B         C         D
2000-01-08 -0.868615 -0.824368 -0.488416  0.450658
2000-01-07  0.593572 -0.265830 -1.508893 -1.381523
2000-01-06 -1.268688  0.597614  0.618702  1.465065
2000-01-05 -0.768745  0.179232 -1.804884  0.522359
2000-01-04 -1.125825 -0.065592  0.461488  0.886664
2000-01-03 -1.239888  0.839079  0.449671  0.404814
2000-01-02 -1.052417 -0.121034  0.004829  2.353777
2000-01-01  0.934894  1.246335  1.000530  0.468386
```

#### 按标签选择
**警告**  
用于设置操作而返回的，不管是一个副本还是一个引用，可能依赖于上下文。这有时被成为链式赋值且应该被避免。参考 [返回一个视图 vs 副本](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-view-versus-copy)。

```python
In [1234]: df = pro.fund_daily(ts_code='512760.SH', start_date='20200825', end_date='20200901', fields='ts_code, trade_date, amount')                                                            

In [1235]: df                                   
Out[1235]: 
     ts_code trade_date      amount
0  512760.SH   20200901  301999.161
1  512760.SH   20200831  499673.933
2  512760.SH   20200828  457668.061
3  512760.SH   20200827  800757.929
4  512760.SH   20200826  850562.865
5  512760.SH   20200825  414941.116

In [1236]: df1 = df.head(1)                     

In [1237]: df1                                  
Out[1237]: 
     ts_code trade_date      amount
0  512760.SH   20200901  301999.161

In [1238]: df1['average_amoount'] = df.amount.mean()                                            
/usr/bin/ipython:1: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: http://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  #!/usr/bin/python

In [1239]: df1                                  
Out[1239]: 
     ts_code trade_date      amount  average_amoount
0  512760.SH   20200901  301999.161      554267.1775
```

通过上面的例子可以看出，当给一个 DataFrame 切片的副本添加列，并赋值时，弹出了警告。对于上述问题，有两种解决办法，一是可以先对原 DataFrame 进行操作，之后再进行切片。二是先创建一个空的 DataFrame（使其与原 DataFrame 既无引用关系，也无复制关系），再对其进行赋值。  

方法一：  

```python
In [1254]: df['average_amount'] = df.amount.mean()                                              

In [1255]: df                                   
Out[1255]: 
     ts_code trade_date      amount  average_amount
0  512760.SH   20200901  301999.161     554267.1775
1  512760.SH   20200831  499673.933     554267.1775
2  512760.SH   20200828  457668.061     554267.1775
3  512760.SH   20200827  800757.929     554267.1775
4  512760.SH   20200826  850562.865     554267.1775
5  512760.SH   20200825  414941.116     554267.1775

In [1256]: df1 = df.head(1)                     

In [1257]: df1                                  
Out[1257]: 
     ts_code trade_date      amount  average_amount
0  512760.SH   20200901  301999.161     554267.1775
```

方法二：

```python
In [1303]: df                                   
Out[1303]: 
     ts_code trade_date      amount
0  512760.SH   20200901  301999.161
1  512760.SH   20200831  499673.933
2  512760.SH   20200828  457668.061
3  512760.SH   20200827  800757.929
4  512760.SH   20200826  850562.865
5  512760.SH   20200825  414941.116

In [1304]: df1 = pd.DataFrame(columns=df.columns)                                               

In [1305]: df1                                  
Out[1305]: 
Empty DataFrame
Columns: [ts_code, trade_date, amount]
Index: []

In [1306]: df1.loc[0] = df.loc[0]               

In [1307]: df1                                  
Out[1307]: 
     ts_code trade_date      amount
0  512760.SH   20200901  301999.161

In [1308]: df1['average_amount'] = df.amount.mean()                                             

In [1309]: df1                                  
Out[1309]: 
     ts_code trade_date      amount  average_amount
0  512760.SH   20200901  301999.161     554267.1775
```

**警告**  

当你提交的分片与索引类型不兼容（或者不可转换）时，.loc 是严格的。例如在一个 `DatetimeIndex` 中使用整型数。这将抛出一个 `TypeError`。

```python
In [1310]: df1 = pd.DataFrame(np.random.randn(5, 4), columns=list('ABCD'), index=pd.date_range('20130101', periods=5)) 

In [1311]: df1               
Out[1311]: 
                   A         B         C         D
2013-01-01  0.687998  0.286866 -2.024732  0.221790
2013-01-02 -0.313433  1.907409 -1.874109  1.530983
2013-01-03 -0.853349 -0.028631 -1.125664  2.389619
2013-01-04  0.089914  0.762910 -0.781565 -0.445401
2013-01-05 -0.488538 -0.221172  0.645656 -0.131853

In [1312]: df1.loc[2:3]      
TypeError: cannot do slice indexing on <class 'pandas.core.indexes.datetimes.DatetimeIndex'> with these indexers [2] of <class 'int'>
```

对于 DatetimeIndex，分片中的类字符串可以被转换成 DatetimeIndex 类型的索引并获得正常的切片。

```python
In [1313]: df1.loc['20130102':'20130104']                  
Out[1313]: 
                   A         B         C         D
2013-01-02 -0.313433  1.907409 -1.874109  1.530983
2013-01-03 -0.853349 -0.028631 -1.125664  2.389619
2013-01-04  0.089914  0.762910 -0.781565 -0.445401
```

为了拥有**纯粹基于标签的索引**pandas 提供了一整套方法。这是一种基于协议的严格包含。每一个请求的标签都必须在索引中，否则将抛出一个 `KeyError`。当切片时，起始边界**和**终止边界都将被包含，如果它们出现在索引中的话。整型数是有效的标签，但它们指的是标签**而不是位置**。

`.loc` 属性是主要的访问方法。下面的是有效输入：  

* 一个单一的标签，例如 5 或者 'a' (注意 5 被解释为一个索引标签。这种用法**不是**一个沿着索引的整型数位置。)。

* 一个列表或者一个标签数组 `['a', 'b', 'c']`。

* 一个标签分片对象 `'a':'f'` (注意与通常的 python 分片相反，当它们出现在索引中时，开始索引（'a'）和结束索引（'f'）都将被包含！参见 [标签分片](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-slicing-with-labels)。

* 一个布尔数组。

* 一个可调用对象，参见 [通过可调用对象选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-callable)。  

```python
In [1993]: s1 = pd.Series(np.random.randn(6), index=list('abcdef'))                            

In [1994]: s1                
Out[1994]: 
a   -1.395686
b    0.424361
c   -0.258070
d   -0.868951
e   -1.274847
f   -1.050252
dtype: float64

In [1995]: s1.loc['c':]      
Out[1995]: 
c   -0.258070
d   -0.868951
e   -1.274847
f   -1.050252
dtype: float64

In [1996]: s1.loc['b']       
Out[1996]: 0.42436116596528517
```

For getting a cross section using a label (等同于 `df.xs('a')`):

```python
In [2269]: df1.loc['a']      
Out[2269]: 
A    0.088747
B    0.561819
C    0.331591
D    0.355395
Name: a, dtype: float64

In [2270]: df1.xs('a')       
Out[2270]: 
A    0.088747
B    0.561819
C    0.331591
D    0.355395
Name: a, dtype: float64
```

当 DataFrame 的列超过了一屏时，可以通过 df.loc[row label] 或 df.xs(row label) 命令来将指定的行按纵向的方式来展示：

```python
In [2284]: df = pro.fund_basic(status='L', market='E')     

In [2285]: df.head(1)        
Out[2285]: 
   ts_code    name            management  custodian  fund_type  ...    type        trustee purc_startdate redm_startdate market
0  502056.SH  医疗基金(LOF)    广发基金     北京银行    股票型     ...  契约型开放式    None       20200831       20200831      E

[1 rows x 25 columns]

In [2286]: df.loc[0]         
Out[2286]: 
ts_code                               502056.SH
name                                  医疗基金(LOF)
management                                 广发基金
custodian                                  北京银行
fund_type                                   股票型
found_date                             20200826
due_date                                   None
list_date                              20150731
issue_date                             20200826
delist_date                                None
issue_amount                             0.5931
m_fee                                       0.5
c_fee                                      0.15
duration_year                              None
p_value                                       1
min_amount                                  NaN
exp_return                                 None
benchmark         中证医疗指数收益率*95%+银行活期存款利率(税后)*5%
status                                        L
invest_type                               被动指数型
type                                     契约型开放式
trustee                                    None
purc_startdate                         20200831
redm_startdate                         20200831
market                                        E
Name: 0, dtype: object
```

#### 用标签分片
当使用 `.loc` 分片时，如果起始标签和终止标签都出现在索引中，则它们两者之间的元素 (包括它们自身) 被返回：  

```python
In [2033]: s = pd.Series(list('abcde'), index=[0, 3, 2, 5, 4])                                                         

In [2034]: s.loc[3:5]        
Out[2034]: 
3    b
2    c
5    d
dtype: object
```

#### 按位置选择
**警告**  
为了一个设置操作而返回的，不管是一个副本还是一个引用，有可能依赖于上下文。这有时被称为 `链式赋值` 且应该被禁止。参见 [返回一个视图 vs 副本](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-view-versus-copy)。  

为了获得**完全基于整型数的索引** Pandas 提供了一整套方法。语法接近 Python 和 NumPy 分片。有基于 0 的索引。当分片时，会包含起始边界，但不会包含终止边界。当尝试使用一个非整型数时，即使是一个**有效的**标签也将抛出一个 `IndexError`。

`.iloc` 属性是主要的访问方法。下面是有效的输入：

* 一个整型数，例如：`5`。

* 一个整型数列表或者数组 `[4, 3, 0]`。

* 一个整型数分片对象 `1:7`。

* 一个布尔数组。

* 一个可调用对象，参见 [按可调用对象选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-callable)。

For getting a cross section using an integer position (等同于 `df.xs(1)`):  
df.xs() 的 key 参数只能为标签或标签元组。  

```python
In [2287]: df1 = pd.DataFrame(np.random.randn(6, 4), index=list(range(0, 12, 2)), 
                              columns=list(range(0, 8, 2)))        

In [2288]: df1.iloc[1]       
Out[2288]: 
0    0.163863
2    0.948425
4   -0.035419
6   -0.183619
Name: 2, dtype: float64
```

当 DataFrame 的列太多时，可以通过 df.iloc[row position] 或 df.xs(row position) 命令来将指定行中的列按纵向展示，以便查看完整的列数据。  

超出范围的分片索引会被优雅地处理，就像 Python/Numpy 中一样。  

```python
# these are allowed in python/numpy.
In [2300]: x = list('abcdef')

In [2301]: x                 
Out[2301]: ['a', 'b', 'c', 'd', 'e', 'f']

In [2302]: x[4:10]           
Out[2302]: ['e', 'f']

In [2303]: x[8:10]           
Out[2303]: []

In [2304]: s = pd.Series(x)  

In [2305]: s                 
Out[2305]: 
0    a
1    b
2    c
3    d
4    e
5    f
dtype: object

In [2306]: s.iloc[4:40]      
Out[2306]: 
4    e
5    f
dtype: object

In [2307]: s.iloc[8:10]      
Out[2307]: Series([], dtype: object)
```

一个超出范围的单一索引将抛出一个 `IndexError`。一个索引列表中任何一个元素超出范围都将抛出一个 `IndexError`。

```python
>>> df1 = pd.DataFrame(np.random.randn(5, 2), columns=list('AB'))
>>> df1.iloc[[4, 5, 6]]
IndexError: positional indexers are out-of-bounds

>>> df1.iloc[:, 4]
IndexError: single positional indexer is out-of-bounds
```

#### 按可调用对象选择
`.loc`, `.iloc`, 和 `[]` 索引可以接受一个可调用对象作为索引。The callable must be a function with one argument (the calling Series or DataFrame) that returns valid output for indexing.

#### 重建索引
实现选择可能找不到的元素的惯用方式是通过 `.reindex()`。另请参考关于 [重建索引](https://pandas.pydata.org/pandas-docs/stable/user_guide/basics.html#basics-reindexing) 的章节。

```python
In [2338]: s = pd.Series([1, 2, 3])                        

In [2339]: s                 
Out[2339]: 
0    1
1    2
2    3
dtype: int64

In [2340]: s.reindex([1, 2, 3])                            
Out[2340]: 
1    2.0
2    3.0
3    NaN
dtype: float64
```

另一种选择是，如果你想仅选择*有效的*键，下面的方法是惯用且有效的；它确保保护选择的数据的类型。

```python
In [2343]: labels = [1, 2, 3]

In [2344]: s.loc[s.index.intersection(labels)]             
Out[2344]: 
1    2
2    3
dtype: int64
```

#### 扩大设置
当设置一个不存在的键时，`.loc/[]` 操作可以为相应的轴执行扩大设置。

对于 `Series` 这等效于附加操作。  

```python
In [2358]: se = pd.Series([1, 2, 3])                       

In [2359]: se                
Out[2359]: 
0    1
1    2
2    3
dtype: int64

In [2360]: se[5] = 5         

In [2361]: se                
Out[2361]: 
0    1
1    2
2    3
5    5
dtype: int64

In [2362]: se.loc[6] = 6

In [2363]: se
Out[2363]:
0    1
1    2
2    3
5    5
6    6
dtype: int64
```

#### 快速地获取及设置标量值
因为 `[]` 索引必须处理一些情况 (单标签访问，分片，布尔索引，等等。)，为了计算出你正在问什么它有一定的开销。如果你仅仅想访问一个标量值，最快的方式是使用 `at` 和 `iat` 方法，这两个方法在所有数据结构上都实现了。

与 `loc` 类似，`at` 提供基于标签的标量查找，与此同时，`iat` 提供类似于 `iloc` 基于整型数的查找  

```python
In [2395]: s = pd.Series([0, 1, 2, 3, 4, 5])               

In [2396]: s.iat[5]          
Out[2396]: 5

In [2397]: dates = pd.date_range('1/1/2000', periods=8)    

In [2398]: df = pd.DataFrame(np.random.randn(8, 4), index=dates, columns=['A', 'B', 'C', 'D'])                         

In [2399]: df                
Out[2399]: 
                   A         B         C         D
2000-01-01  0.532947 -0.265345  2.131531 -1.060020
2000-01-02  0.318499  1.453165  1.650231 -0.193968
2000-01-03  1.406332  0.452542  0.027695  0.333423
2000-01-04 -0.903745  1.229573 -0.265945  0.700144
2000-01-05  0.097685  0.049682 -0.150477 -0.622863
2000-01-06  1.005626  1.778057 -0.873678 -1.065244
2000-01-07 -0.524694  1.234492 -0.220565 -1.095799
2000-01-08 -1.158843 -0.239093 -0.188501  0.061266

In [2400]: df.at[dates[5], 'A']                            
Out[2400]: 1.0056264261667067

In [2401]: df.iat[3, 0]      
Out[2401]: -0.903744648864624
```

#### 布尔索引
另一种常用操作是使用布尔向量过滤数据。这些操作符是：`|` for `or`, `&` for `and`, and `~` for `not`。这些必须使用圆括号分组，因为默认情况下 Python 将一个表达式如 `df['A'] > 2 & df['B'] < 3` 计算为 `df['A'] > (2 & df['B']) < 3`，而期望的计算顺序是 `(df['A'] > 2) & (df['B'] < 3)`。

使用一个布尔向量索引一个 Series 能正确地工作就像在一个 NumPy ndarray 中一样：

```python
In [2402]: s = pd.Series(range(-3, 4))                     

In [2403]: s                 
Out[2403]: 
0   -3
1   -2
2   -1
3    0
4    1
5    2
6    3
dtype: int64

In [2404]: s[s > 0]          
Out[2404]: 
4    1
5    2
6    3
dtype: int64
```

列表包含以及 Series 的 `map` 方法也可以用来创作更复杂的条件：  

```python
In [2469]: df2 = pd.DataFrame({'a': ['one', 'one', 'two', 'three', 'two', 'one', 'six'], 
      ...:                     'b': ['x', 'y', 'y', 'x', 'y', 'x', 'x'], 
      ...:                     'c': np.random.randn(7)})   

# only want 'two' or 'three'
In [2470]: criterion = df2['a'].map(lambda x: x.startswith('t'))                                                       
In [2471]: df2[criterion]    
Out[2471]: 
       a  b         c
2    two  y -0.151329
3  three  x -0.574711
4    two  y  0.763878

# equivalent but slower
In [2472]: df2[[x.startswith('t') for x in df2['a']]]      
Out[2472]: 
       a  b         c
2    two  y -0.151329
3  three  x -0.574711
4    two  y  0.763878

# Multiple criteria
In [2473]: df2[criterion & (df2['b'] == 'x')]              
Out[2473]: 
       a  b         c
3  three  x -0.574711

```

对于可供选择的方法 [按标签选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-label)，[按位置选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-integer)，以及 [高级索引](https://pandas.pydata.org/pandas-docs/stable/user_guide/advanced.html#advanced)，你可能会使用布尔向量结合其它索引表达式沿多个轴选择数据。

```python
In [2474]: df2.loc[criterion & (df2['b'] == 'x'), 'b':'c'] 
Out[2474]: 
   b         c
3  x -0.574711

```

#### 用 isin 方法索引
考虑到 Series 的 [isin()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.isin.html#pandas.Series.isin) 方法，它返回一个布尔向量，如果 Series 的元素存在于传递的列表中，则相应的布尔值为 true。这个方法允许你选择那些一列或者多列中包含你想要的值的行：

```python
In [15]: s = pd.Series(np.arange(5), index=np.arange(5)[::-1], dtype='int64')                           

In [16]: s                   
Out[16]: 
4    0
3    1
2    2
1    3
0    4
dtype: int64

In [17]: s.isin([2, 4, 6])   
Out[17]: 
4    False
3    False
2     True
1    False
0     True
dtype: bool

In [18]: s[s.isin([2, 4, 6])]
Out[18]: 
2    2
0    4
dtype: int64

```

这个方法也适用于 Index 对象，当你不知道哪些被寻找的标签实际存在时很有用：

```python
In [44]: s[s.index.isin([2, 4, 6])]                        
Out[44]: 
4    0
2    2
dtype: int64

# compare it to the following
In [45]: s.reindex([2, 4, 6])
Out[45]: 
2    2.0
4    0.0
6    NaN
dtype: float64
```

DataFrame 也有一个 [isin()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.isin.html#pandas.DataFrame.isin) 方法。当调用 `isin` 时，传递一个数组或字典的值的集合。如果值是一个数组，`isin` 返回一个与原始 DataFrame 形状相同的布尔值 DataFrame，只要元素在值的序列中则相应的布尔值为 True。

```python
In [233]: df = pd.DataFrame({'vals': [1, 2, 3, 4], 'ids': ['a', 'b', 'f', 'n'], 'ids2': ['a', 'n', 'c', 'n']})         

In [234]: values = ['a', 'b', 1, 3]                        

In [235]: df.isin(values)    
Out[235]: 
    vals    ids   ids2
0   True   True   True
1  False   True  False
2   True  False  False
3  False  False  False
```

你常常想在确定的列中匹配确定的值。只需将一个字典作为值，其中键是列名，而值是你想检查的项的列表。

```python
In [236]: values = {'ids': ['a', 'b'], 'vals': [1, 3]}     

In [237]: df.isin(values)    
Out[237]: 
    vals    ids   ids2
0   True   True  False
1  False   True  False
2   True  False  False
3  False  False  False
```

结合 DataFrame 的 isin 和 any() 及 all() 方法可以快速地从你的数据中筛选出符合指定条件的子集。选择每一列都符合它自己的条件的行：

```python
In [252]: values = {'ids': ['a', 'b'], 'ids2': ['a', 'c'], 'vals': [1, 3]}                               

In [253]: row_mask = df.isin(values).all(1)                

In [254]: df[row_mask]       
Out[254]: 
   vals ids ids2
0     1   a    a
```

### where() 方法及 Masking  
通过布尔向量从一个 Series 中选择值通常返回一个原始数据的子集。为了保证筛选的输出与原始数据的形状相同，你可以在 Series 和 DataFrame 中使用 where 方法。  

仅返回被选择的行：  

```python
In [264]: s[s > 0]           
Out[264]: 
3    1
2    2
1    3
0    4
dtype: int64
```

返回一个和原始 Series 形状相同的 Series：

```python
In [265]: s.where(s > 0)     
Out[265]: 
4    NaN
3    1.0
2    2.0
1    3.0
0    4.0
dtype: float64
```

现在通过布尔规范从一个 DataFrame 中选择值也将保持输入数据的形状。背后的实现是通过 where 。下面的代码等同于 `df.where(df < 0)`。  

```python
In [271]: df[df < 0]         
Out[271]: 
                   A         B         C         D
2000-01-01       NaN -1.254982       NaN -0.016761
2000-01-02       NaN -0.656100 -2.003315       NaN
2000-01-03 -1.211283       NaN -1.021318 -0.181545
2000-01-04 -1.093566 -0.267235       NaN -0.393395
2000-01-05 -1.479570 -0.924544 -0.380941       NaN
2000-01-06 -0.190404 -0.212619       NaN       NaN
2000-01-07       NaN       NaN -1.721793       NaN
2000-01-08       NaN       NaN -0.067199       NaN
```

另外，`where` 带有一个可选的 `other` 参数用于替换条件为假的值，并就地返回相应的副本。

```python
In [273]: df.where(df < 0, -df)                            
Out[273]: 
                   A         B         C         D
2000-01-01 -1.027261 -1.254982 -0.347028 -0.016761
2000-01-02 -0.959209 -0.656100 -2.003315 -1.678398
2000-01-03 -1.211283 -2.775171 -1.021318 -0.181545
2000-01-04 -1.093566 -0.267235 -0.211445 -0.393395
2000-01-05 -1.479570 -0.924544 -0.380941 -0.046379
2000-01-06 -0.190404 -0.212619 -1.470182 -0.710863
2000-01-07 -1.620551 -1.852458 -1.721793 -1.036632
2000-01-08 -0.148211 -2.144672 -0.067199 -1.913107
```

默认情况下，`where`返回一个数据副本的修改版本。有一个可选参数 `inplace` 可以在不创建副本的情况下直接修改原始数据：

```python
In [285]: df_orig = df.copy()

In [286]: df_orig.where(df > 0, -df, inplace=True)         

In [287]: df_orig            
Out[287]: 
                   A         B         C         D
2000-01-01  1.027261  1.254982  0.347028  0.016761
2000-01-02  0.959209  0.656100  2.003315  1.678398
2000-01-03  1.211283  2.775171  1.021318  0.181545
2000-01-04  1.093566  0.267235  0.211445  0.393395
2000-01-05  1.479570  0.924544  0.380941  0.046379
2000-01-06  0.190404  0.212619  1.470182  0.710863
2000-01-07  1.620551  1.852458  1.721793  1.036632
2000-01-08  0.148211  2.144672  0.067199  1.913107
```

**注意**

[DataFrame.where()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.where.html#pandas.DataFrame.where) 的签名不同于 [numpy.where()](https://numpy.org/doc/stable/reference/generated/numpy.where.html#numpy.where)。虽然 `df1.where(m, df2)` 大体上等同于 `np.where(m, df1, df2)`。

```python
In [294]: df.where(df < 0, -df) == np.where(df < 0, df, -df)                                                           
Out[294]: 
               A     B     C     D
2000-01-01  True  True  True  True
2000-01-02  True  True  True  True
2000-01-03  True  True  True  True
2000-01-04  True  True  True  True
2000-01-05  True  True  True  True
2000-01-06  True  True  True  True
2000-01-07  True  True  True  True
2000-01-08  True  True  True  True
```

**对齐**

而且，`where` 使输入的布尔条件对齐 (ndarray 或者 DataFrame)，因此设置部分数据是可能的。这类似于通过 `.loc` 设置部分数据 (但这是通过内容而不是轴标签)。  

```python
In [295]: df2 = df.copy()    

In [296]: df2[df2[1:4] > 0] = 3                            

In [297]: df2                
Out[297]: 
                   A         B         C         D
2000-01-01  1.027261 -1.254982  0.347028 -0.016761
2000-01-02  3.000000 -0.656100 -2.003315  3.000000
2000-01-03 -1.211283  3.000000 -1.021318 -0.181545
2000-01-04 -1.093566 -0.267235  3.000000 -0.393395
2000-01-05 -1.479570 -0.924544 -0.380941  0.046379
2000-01-06 -0.190404 -0.212619  1.470182  0.710863
2000-01-07  1.620551  1.852458 -1.721793  1.036632
2000-01-08  0.148211  2.144672 -0.067199  1.913107
```

当执行 `where` 时，Where 也能接受 `axis` 和 `level` 参数使输入对齐。

```python
In [299]: df2 = df.copy()    

In [300]: df2.where(df2 > 0, df2['A'], axis='index')       
Out[300]: 
                   A         B         C         D
2000-01-01  1.027261  1.027261  0.347028  1.027261
2000-01-02  0.959209  0.959209  0.959209  1.678398
2000-01-03 -1.211283  2.775171 -1.211283 -1.211283
2000-01-04 -1.093566 -1.093566  0.211445 -1.093566
2000-01-05 -1.479570 -1.479570 -1.479570  0.046379
2000-01-06 -0.190404 -0.190404  1.470182  0.710863
2000-01-07  1.620551  1.852458  1.620551  1.036632
2000-01-08  0.148211  2.144672  0.148211  1.913107
```

这等同于下面的代码（但比下面的更快）。

```python
In [301]: df2 = df.copy()    

In [302]: df.apply(lambda x, y: x.where(x > 0, y), y=df['A'])                                                          
Out[302]: 
                   A         B         C         D
2000-01-01  1.027261  1.027261  0.347028  1.027261
2000-01-02  0.959209  0.959209  0.959209  1.678398
2000-01-03 -1.211283  2.775171 -1.211283 -1.211283
2000-01-04 -1.093566 -1.093566  0.211445 -1.093566
2000-01-05 -1.479570 -1.479570 -1.479570  0.046379
2000-01-06 -0.190404 -0.190404  1.470182  0.710863
2000-01-07  1.620551  1.852458  1.620551  1.036632
2000-01-08  0.148211  2.144672  0.148211  1.913107
```

**Mask**

[mask()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.mask.html#pandas.DataFrame.mask) 是 `where` 的反向布尔操作。

```python
In [310]: s.mask(s >= 0)     
Out[310]: 
4   NaN
3   NaN
2   NaN
1   NaN
0   NaN
dtype: float64
```

### query() 方法
[DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html#pandas.DataFrame) 对象有一个 query() 方法，该方法允许筛选使用一个表达式。

```python
In [320]: n = 10             

In [321]: df = pd.DataFrame(np.random.rand(n, 3), columns=list('abc'))                                                 
In [322]: df                 
Out[322]: 
          a         b         c
0  0.322170  0.380921  0.571703
1  0.951441  0.335061  0.146904
2  0.245722  0.686748  0.609397
3  0.230059  0.531634  0.924360
4  0.749230  0.862731  0.882803
5  0.490591  0.138896  0.666389
6  0.699899  0.453408  0.537391
7  0.383800  0.440843  0.381102
8  0.214088  0.200563  0.919920
9  0.327337  0.507083  0.887235

# pure python      
In [324]: df[(df['a'] < df['b']) & (df['b'] < df['c'])]    
Out[324]: 
          a         b         c
0  0.322170  0.380921  0.571703
3  0.230059  0.531634  0.924360
4  0.749230  0.862731  0.882803
9  0.327337  0.507083  0.887235

# query            
In [326]: df.query('(a < b) & (b < c)')                    
Out[326]: 
          a         b         c
0  0.322170  0.380921  0.571703
3  0.230059  0.531634  0.924360
4  0.749230  0.862731  0.882803
9  0.327337  0.507083  0.887235
```

### 重置索引
为方便起见，DataFrame 有一个新的函数叫作 [reset_index()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.reset_index.html#pandas.DataFrame.reset_index)，它将索引值转换为 DataFrame 的列并设置一个简单的整型数索引。这是 [set_index()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.set_index.html#pandas.DataFrame.set_index) 的反向操作。

```python
In [503]: data               
Out[503]: 
         c    d
a   b          
bar one  z  1.0
    two  y  2.0
foo one  x  3.0
    two  w  4.0

In [504]: data.reset_index() 
Out[504]: 
     a    b  c    d
0  bar  one  z  1.0
1  bar  two  y  2.0
2  foo  one  x  3.0
3  foo  two  w  4.0
```

### 返回一个视图 vs 一个副本
当给 pandas 对象设置值时，必须小心一种称之为 **链索引** 的情况。这里有一个例子。

```python
In [516]: dfmi = pd.DataFrame([list('abcd'), list('efgh'), list('ijkl'), list('mnop')], 
     ...: columns=pd.MultiIndex.from_product([['one', 'two'], ['first', 'second']]))      

In [517]: dfmi               
Out[517]: 
    one          two       
  first second first second
0     a      b     c      d
1     e      f     g      h
2     i      j     k      l
3     m      n     o      p
```

比较这两种访问方法：

```python
In [518]: dfmi['one']['second']                            
Out[518]: 
0    b
1    f
2    j
3    n
Name: second, dtype: object

In [519]: dfmi.loc[:, ('one', 'second')]                   
Out[519]: 
0    b
1    f
2    j
3    n
Name: (one, second), dtype: object
```

方法2比方法1（chained []）更好。方法2不仅更快，而且还允许同时索引两个轴。  

参考链接：  
[https://pandas.pydata.org/docs/user_guide/indexing.html](https://pandas.pydata.org/docs/user_guide/indexing.html)  

### 选项和设置
#### 概述
pandas 有一个选项系统，可以让你自定义其行为的某些方面，与显示相关的选项是用户最有可能调整的选项。  

选项有一个完整的“dotted-style”，不区分大小写的名称（例如 display.max_rows）。 您可以直接获取/设置选项作为顶层 **options** 属性的属性：  

```python
In [602]: pd.options.display.max_rows                      
Out[602]: 60

In [603]: pd.options.display.max_rows = 999                

In [604]: pd.options.display.max_rows                      
Out[604]: 999
```

启用 Copy-On-Write(COW)  

```py
>>> pd.options.mode.copy_on_write
False
>>> pd.options.mode.copy_on_write = True
>>> pd.options.mode.copy_on_write
True
>>>
```

这个 API 由 5 个相关函数组成，可直接从 pandas 命名空间获得：  

* [get_option()](https://pandas.pydata.org/docs/reference/api/pandas.get_option.html#pandas.get_option) / [set_option()](https://pandas.pydata.org/docs/reference/api/pandas.set_option.html#pandas.set_option) - 获取/设置一个单一选项的值。  
* [reset_option()](https://pandas.pydata.org/docs/reference/api/pandas.reset_option.html#pandas.reset_option) - 将一个或多个选项重置为其默认值。  
* [describe_option()](https://pandas.pydata.org/docs/reference/api/pandas.describe_option.html#pandas.describe_option) - 打印一个或多个选项的描述。  
* [option_context()](https://pandas.pydata.org/docs/reference/api/pandas.option_context.html#pandas.option_context) - 使用一组选项执行代码块，这些选项在执行后恢复为先前的设置。  
**注意：** 开发者可以查看 [pandas/core/config_init.py](https://github.com/pandas-dev/pandas/blob/master/pandas/core/config_init.py) 以了解更多信息。  

#### Unicode 格式
**警告：**  
启用此选项将影响打印 DataFrame 和 Series 的性能（大约慢 2 倍）。仅在实际需要时使用。  

一些东亚国家使用 Unicode 字符，其宽度对应于两个拉丁字符。如果 DataFrame 或 Series 包含这些字符，则默认输出模式可能无法正确对齐它们。  

```python
>>> df = pd.read_excel('E:/Downloads/2021-10-13.xlsx').head(1)
>>> df
        股票代码  股票简称 最新户均持股市值(元) 最新户均持股数量(股) 最新户均持股比例(%) 股东人数变动公告日2021.10.13    holders
0  601728.SH  中国电信     6204.72      1453.1           0            20210819  303.1684万
```

![默认设置](img/display.unicode.east_asian_width-1.png)  

启用 **display.unicode.east_asian_width** 允许 pandas 检查每个字符的“东亚宽度”属性。通过将此选项设置为 True，可以正确对齐这些字符。但是，这将导致比标准 **len** 函数更长的渲染时间。  

```python
>>> pd.set_option("display.unicode.east_asian_width", True)
>>> df
    股票代码   股票简称   最新户均持股市值(元)  最新户均持股数量(股)   最新户均持股比例(%)  股东人数变动公告日2021.10.13  holders
0  601728.SH  中国电信              6204.72               1453.1                   0                     20210819  303.1684万
```

![display.unicode.east_asian_width-with-True](img/display.unicode.east_asian_width-2.png)  

```py
>>> df2 = pd.DataFrame({"sku": ['A', 'B', 'D'], '成本': [10, '重发', 30], '运费': [np.nan, np.nan, 10], 'total': [np.nan, np.nan, 40]})
>>> df2
  sku  成本    运费  total
0   A  10   NaN    NaN
1   B  重发   NaN    NaN
2   D  30  10.0   40.0
>>> pd.options.display.unicode.east_asian_width = True
>>> df2
  sku  成本  运费  total
0   A    10   NaN    NaN
1   B  重发   NaN    NaN
2   D    30  10.0   40.0
>>>
```

参考链接：  
[https://pandas.pydata.org/docs/user_guide/options.html](https://pandas.pydata.org/docs/user_guide/options.html)  

## Pandas API 参考
### 输入/输出
#### pandas.read_csv
__pandas.read_csv(*filepath_or_buffer, sep=NoDefault.no_default, delimiter=None, header='infer', names=NoDefault.no_default, index_col=None, usecols=None, squeeze=None, prefix=NoDefault.no_default, mangle_dupe_cols=True, dtype=None, engine=None, converters=None, true_values=None, false_values=None, skipinitialspace=False, skiprows=None, skipfooter=0, nrows=None, na_values=None, keep_default_na=True, na_filter=True, verbose=False, skip_blank_lines=True, parse_dates=None, infer_datetime_format=False, keep_date_col=False, date_parser=None, dayfirst=False, cache_dates=True, iterator=False, chunksize=None, compression='infer', thousands=None, decimal='.', lineterminator=None, quotechar='"', quoting=0, doublequote=True, escapechar=None, comment=None, encoding=None, encoding_errors='strict', dialect=None, error_bad_lines=None, warn_bad_lines=None, on_bad_lines=None, delim_whitespace=False, low_memory=True, memory_map=False, float_precision=None, storage_options=None*)__  

将逗号分隔值 (csv) 文件读入 DataFrame。  

还支持可选地将文件迭代或分解成块。  

更多帮助可以在 [IO Tools](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html) 的在线文档中找到。  

**参数：**  
**sep: _str, default ‘,’_**  
要使用的分隔符。如果 sep 为 None，C 引擎无法自动检测分隔符，但 Python 解析引擎可以，这意味着后者将被使用并通过 Python 内置的嗅探工具 `csv.Sniffer` 自动检测分隔符。此外，长度超过 1 个字符且不同于 `'\s+'` 的分隔符将被解释为正则表达式，也会强制使用 Python 解析引擎。请注意，正则表达式定界符容易忽略引用的数据。 正则表达式示例：`'\r\t'`。  

```python
>>> a = '\u202f'
>>> len(a)
1
>>> re.match('\s+', a)
<re.Match object; span=(0, 1), match='\u202f'>
>>>
```

**delimiter: _str, default None_**  
sep 的别名。  

**engine： _{‘c’, ‘python’, ‘pyarrow’}, 可选的_**  
要使用的解析引擎。C 和 pyarrow 引擎更快，而 python 引擎当前功能更全面。当前仅 pyarrow 引擎支持多线程。  

***1.4.0 新版功能：*** 添加了 “pyarrow” 引擎作为实验引擎，一些功能不受支持，或者可能无法正常使用该引擎。  

处理法国的千位分隔符时，必须使用 python 引擎，且需同时指定 decimal 和 thousands 参数。  

```python
>>> df = pd.read_csv("FR02 2022MarMonthlyTransaction.csv", skiprows=7)
>>> df.iloc[67:70, -3:]
   autres frais de transaction      autre      total
67                           0          0      31,11
68                           0          0      25,98
69                           0  -1 263,04  -1 263,04
>>> df = pd.read_csv("FR02 2022MarMonthlyTransaction.csv", skiprows=7, decimal=',', thousands='\u202f')
>>> df.iloc[67:70, -3:]
    autres frais de transaction      autre      total
67                          0.0          0      31,11
68                          0.0          0      25,98
69                          0.0  -1 263,04  -1 263,04
>>> df = pd.read_csv("FR02 2022MarMonthlyTransaction.csv", skiprows=7, decimal=',', thousands='\u202f', engine='python')
>>> df.iloc[67:70, -3:]
    autres frais de transaction    autre    total
67                          0.0     0.00    31.11
68                          0.0     0.00    25.98
69                          0.0 -1263.04 -1263.04
>>>
```

**skiprows:** __*list-like, int or callable, 可选的*__  
文件开头要跳过的行号（0-indexed）或要跳过的行数（int）。  

**thousands:** __*str, 可选的*__  
千位分隔符。  

**decimal:** __*str, 默认为 ‘.’*__  
识别为小数点的字符（例如，对欧洲数据使用“,”）。   

**注意： 如果数值列中出现了字符串（如空格），则整个列都无法应用 decimal 选项。**  

**encoding:** __*str, 可选的*__  
读取/写入时用于 UTF 的编码（例如“utf-8”）。 [Python 标准编码列表](https://docs.python.org/3/library/codecs.html#standard-encodings)。  

#### pandas.read_excel
**pandas.read_excel(*io, sheet_name=0, header=0, names=None, index_col=None, usecols=None, squeeze=None, dtype=None, engine=None, converters=None, true_values=None, false_values=None, skiprows=None, nrows=None, na_values=None, keep_default_na=True, na_filter=True, verbose=False, parse_dates=False, date_parser=None, thousands=None, decimal='.', comment=None, skipfooter=0, convert_float=None, mangle_dupe_cols=True, storage_options=None*)**  

pandas.**read_excel**(\*args, \*\*kwargs)  
将一个 Excel 文件读取到一个 pandas DataFrame 中。  

**参数：**  
**io：** *__str, bytes, ExcelFile, xlrd.Book, path object, or file-like object__*  
任何有效的字符串路径都是可接受的。  

**sheet_name： *str, int, list, or None, 默认值 0***  
字符串用于工作表名称。 整数用于零索引工作表位置（图表工作表不计为工作表位置）。 字符串/整数列表用于请求多张工作表。 指定 None 以获取所有工作表。  

可用实例：  
* 默认为 0： 第一张工作表作为一个 *DataFrame*  
* 1： 第二张工作表作为一个 *DataFrame*  
* “Sheet1”： 加载名为“Sheet1”的工作表  
* [0, 1, "Sheet5"]: 加载第一个、第二个和名为“Sheet5”的工作表作为一个 *DataFrame* 的字典  
* None： 所有工作表。  

**index_col：** *__int, list of int, default None__*  
用作 DataFrame 行标签的列 (0-indexed)。  

例子：  

```python
>>> pd.read_excel('SZ.xlsx')
   Unnamed: 0   code  trade_date    ts_code  name         vol  ratio exchange
0           0  70001    20200522  000001.SZ  平安银行  1647348155   8.48       SZ
1           1  70002    20200522  000002.SZ  万 科A   482338018   4.96       SZ
2           2  70005    20200522  000005.SZ  世纪星源        2010   0.00       SZ
>>> pd.read_excel('SZ.xlsx', index_col=0)
    code  trade_date    ts_code  name         vol  ratio exchange
0  70001    20200522  000001.SZ  平安银行  1647348155   8.48       SZ
1  70002    20200522  000002.SZ  万 科A   482338018   4.96       SZ
2  70005    20200522  000005.SZ  世纪星源        2010   0.00       SZ
>>>
``` 

**thousands： *str, 默认值 None***  
千位分隔符用于将字符串列解析为数字。请注意，此参数仅对在 Excel 中存储为 TEXT 的列是必需的，无论显示格式如何，任何数字列都会被自动解析。  

**decimal： *str, 默认值 ‘.’***  
将字符串列解析为数字时识别为小数点的字符。请注意，此参数仅对在 Excel 中存储为 TEXT 的列是必需的，任何数字列都将自动被解析，无论显示格式如何。（例如，对于欧洲数据使用“,”）。  

***1.4.0 版中的新功能。***  

**Returns： DataFrame 或 DataFrames 字典**  
来自传入的 Excel 文件的 DataFrame。 有关何时返回 DataFrames 字典的更多信息，请参阅 sheet_name 参数中的注释。  

#### pandas.DataFrame.to_excel
**DataFrame.to_excel(*excel_writer, sheet_name='Sheet1', na_rep='', float_format=None, columns=None, header=True, index=True, index_label=None, startrow=0, startcol=0, engine=None, merge_cells=True, encoding=None, inf_rep='inf', verbose=True, freeze_panes=None, storage_options=None*)**  

将对象写入 Excel 工作表。  

要将单个对象写入 Excel .xlsx 文件，只需指定目标文件名。 要写入多个工作表，需要创建一个具有目标文件名的 *ExcelWriter* 对象，并在文件中指定要写入的工作表。  

通过指定唯一的 *sheet_name* 可以写入多个工作表。 将所有数据写入文件后，有必要保存更改。请注意，使用已存在的文件名创建 *ExcelWriter* 对象将导致现有文件的内容被删除。

**参数：**  
**excel_writer：** **_path-like, file-like, or ExcelWriter 对象_**  
文件路径或者已存在的 ExcelWriter。  

**sheet_name：** **_str, 默认为 ‘Sheet1’_**  
将包含 DataFrame 的工作表的名称。  

**header：** **_bool or list of str, 默认为 True_**  
写出列名。 如果给出字符串列表，则假定它是列名的别名。  

**index：** **_bool, 默认为 True_**  
写行名称（索引）。  

**例子**  
创建、写入和保存工作簿：  

```python
>>> df1 = pd.DataFrame([['a', 'b'], ['c', 'd']], index=['row 1', 'row 2'], columns=['col 1', 'col 2'])
>>> df1.to_excel("output.xlsx", sheet_name='Sheet_name_1')
```

如果您希望在工作簿中写入多个工作表，则需要指定一个 ExcelWriter 对象：
如果未指定 ExcelWriter 对象，则该工作簿中永远都只有最后一个工作表，后写入的工作表会覆盖前面的工作表。   

```python
>>> df2 = df1.copy()
>>> with pd.ExcelWriter('output.xlsx') as writer:
...     df1.to_excel(writer, sheet_name='Sheet_name_1')
...     df2.to_excel(writer, sheet_name='Sheet_name_2')
```

```py
>>> df1.to_excel('output.xlsx', sheet_name='sheet_name_1')
>>> df2.to_excel('output.xlsx', sheet_name='sheet_name_2')
>>> pd.ExcelFile('output.xlsx').sheet_names
['sheet_name_2']
>>> with pd.ExcelWriter('output2.xlsx') as writer:
...     df1.to_excel(excel_writer=writer, sheet_name='sheet_name_1')
...     df2.to_excel(excel_writer=writer, sheet_name='sheet_name_2')
... 
>>> pd.ExcelFile('output2.xlsx').sheet_names
['sheet_name_1', 'sheet_name_2']
>>>
```

ExcelWriter 也可用于附加到现有的 Excel 文件：  

```python
>>> with pd.ExcelWriter('output.xlsx', mode='a') as writer:
...     df.to_excel(writer, sheet_name='Sheet_name_3')
```

#### pandas.ExcelFile
```py
class pandas.ExcelFile(path_or_buffer, engine=None, storage_options=None, engine_kwargs=None)
```

用于将表格形式的 Excel 工作表解析为 DataFrame 对象的类。

更多文档请参见 read_excel。

查看 Excel 文件中有多个工作表（Sheet）以及工作表的名称    

```py
>>> pd.ExcelFile('output2.xlsx').sheet_names
['sheet_name_1', 'sheet_name_2']
>>>
```

#### pandas.ExcelWriter  
**class pandas.ExcelWriter(*path, engine=None, date_format=None, datetime_format=None, mode='w', storage_options=None, if_sheet_exists=None, engine_kwargs=None, \*\*kwargs*)**  

用于将 DataFrame 对象写入 Excel 工作表的类。  

默认使用：* xlwt 用于 xls，* xlsxwriter 用于 xlsx，如果安装了 xlsxwriter 否则 openpyxl，* odf 用于 ods。有关典型用法，请参阅 DataFrame.to_excel。  

writer 应该用作上下文管理器。否则，调用 *close()* 保存并关闭任何打开的文件句柄。  

**参数：**  
**path：** **_str or typing.BinaryIO_**  
xls 或 xlsx 或 ods 文件的路径。  

**mode：** **_{‘w’, ‘a’}, 默认值 ‘w’_**  
要使用的文件模式（写入或附加）。 附加不适用于 fsspec URLs。  

**if_sheet_exists :** ***{‘error’, ‘new’, ‘replace’, ‘overlay’}, default ‘error’***  
尝试写入已存在的工作表时的行为方式（仅限追加模式）。  

* error: 抛出一个 ValueError。  
* new: 创建一个新的工作表，名称由引擎决定。  
* replace: 写入之前删除已存在的工作表中的内容。  
* overlay: 写入内容到已存在的工作表且不删除旧的内容。  

*在版本 1.3.0 中新增*。  

*在版本 1.4.0 中发生改变*: 增加 **overlay** 选项。  

```python
In [44]: df = pd.read_excel("test.xlsx", sheet_name="Sheet1")

In [45]: df
Out[45]: 
   a  b    c  d
0  0  0  NaN  0
1  0  1  inf  0
2  1  2  2.0  2

In [46]: df.drop(columns=["c", "d"], inplace=True)

In [47]: df
Out[47]: 
   a  b
0  0  0
1  0  1
2  1  2

In [48]: with pd.ExcelWriter("test.xlsx", mode='a', if_sheet_exists="replace") as writer:
    ...:     df.to_excel(writer, sheet_name="Sheet1", index=False)
    ...: 

In [49]: df = pd.read_excel("test.xlsx", sheet_name="Sheet1")

In [50]: df
Out[50]: 
   a  b
0  0  0
1  0  1
2  1  2
```

### 通用函数
#### pandas.concat  
pandas.**concat**_(objs: Union[Iterable[‘DataFrame’], Mapping[Label, ‘DataFrame’]], axis='0', join: str = "'outer'", ignore_index: bool = 'False', keys='None', levels='None', names='None', verify_integrity: bool = 'False', sort: bool = 'False', copy: bool = 'True') → ’DataFrame’_  

**参数：**  
**objs：** a sequence or mapping of Series or DataFrame objects

**axis：** _{0/’index’, 1/’columns’}, default 0_  
指定沿哪一个轴合并，默认是按横轴合并。  

**例子**  

合并两个具有相同列的 DataFrame 对象。

```python
>>> df1 = pd.DataFrame([['a', 1], ['b', 2]], columns=['letter', 'number'])
>>> df1
  letter  number
0      a       1
1      b       2
>>> df2 = pd.DataFrame([['c', 3], ['d', 4]], columns=['letter', 'number'])
>>> df2
  letter  number
0      c       3
1      d       4
>>> pd.concat([df1, df2])
  letter  number
0      a       1
1      b       2
0      c       3
1      d       4
>>>
```

#### pandas.to_numeric
```py
pandas.to_numeric(arg, errors='raise', downcast=None, dtype_backend=<no_default>)
```

将参数转换为数值类型。  

默认返回数据类型为 *float64* 或 *int64*，具体取决于提供的数据。使用 *downcast* 参数获取其它数据类型。  

**参数：**  
**arg：** 标量、列表、元组、一维数组或 Series  
要被转换的参数。  

**errors：** ***{‘ignore’, ‘raise’, ‘coerce’}, 默认值 ‘raise’***  
* 如果为 ‘raise’，则无效的解析将引发异常。  
* 如果为 ‘coerce’，则无效的解析将被设置为 NaN。  
* 如果为 ‘ignore’，则无效的解析将返回原值。  

***在版本 2.2 发生变更。***  
“ignore” 已被弃用。请改为显式捕获异常。  

```python
>>> df = pd.DataFrame({"股票简称": ["中国电信", "京东方A", "华润材料"], "holders": ["303.1684万", "141.0821万", 3]})
>>> df
   股票简称    holders
0  中国电信  303.1684万
1  京东方A  141.0821万
2  华润材料          3
>>> df.holders = df.holders.replace('万', 'E4', regex=True)
>>> df
   股票简称     holders
0  中国电信  303.1684E4
1  京东方A  141.0821E4
2  华润材料           3
>>> df.holders = pd.to_numeric(df.holders, downcast="integer")
>>> df
   股票简称  holders
0  中国电信  3031684
1  京东方A  1410821
2  华润材料        3
```

```py
>>> df = pd.DataFrame(data={"shipping": [70.5, np.nan, "重发"]})
>>> df.shipping               # dtype 为 object
0    70.5
1     NaN
2      重发
Name: shipping, dtype: object 
>>> df.shipping.fillna(0)
0    70.5
1       0
2      重发
Name: shipping, dtype: object
>>> try:
...     pd.to_numeric(df['shipping'], errors='raise')
... except ValueError as e:
...     print('ValueError:', e)
... 
ValueError: Unable to parse string "重发" at position 2
>>> pd.to_numeric(df['shipping'], errors='coerce')  # dtype 为 float64
0    70.5
1     NaN
2     NaN
Name: shipping, dtype: float64
>>> pd.to_numeric(df['shipping'], errors='coerce').fillna(0)
0    70.5
1     0.0
2     0.0
Name: shipping, dtype: float64
>>>
``` 

### Series
布尔类型的Series  

```py
In [163]: df
Out[163]:
                  原始单号   合计费用  Unnamed: 2
0  702-8460768-1662653  40.78         NaN
1  702-1656259-1266619  57.87         NaN

In [167]: df['合计费用'] == 57.87  # 判断'合计费用'列中的值是否等于 57.87，返回一个布尔类型的Series
Out[167]:
0    False
1     True
Name: 合计费用, dtype: bool

In [168]: type(df['合计费用'] == 57.87)
Out[168]: pandas.core.series.Series

In [170]: df[df['合计费用'] == 57.87]
Out[170]:
                  原始单号   合计费用  Unnamed: 2
1  702-1656259-1266619  57.87         NaN
```

df[boolean_Series] 表示返回 boolean_Series 列中所有值为 True 的行。
<br><br>

#### pandas.Series.abs  
**Series.abs()**  
返回具有每个元素的绝对数值的 Series/DataFrame。  

此函数仅适用于全是数字的元素。  

**Returns：** **abs**  
包含每个元素的绝对值的 Series/DataFrame。  

**示例**  
Series 中的绝对数值。  

```python
>>> s = pd.Series([-1.00, 2, -3.33, 4])
>>> s.abs()
0    1.00
1    2.00
2    3.33
3    4.00
dtype: float64
```

#### pandas.Series.all
**Series.all(*axis=0, bool_only=None, skipna=True, level=None, \*\*kwargs*)**  

返回是否所有元素都为真，可能在一个轴上。  


返回 True 除非在 Series 中或沿 Dataframe 轴至少有一个元素为 False 或等效（例如零或空）。  

**参数：**  
**axis： *{0 or ‘index’, 1 or ‘columns’, None}, 默认值 0***  
指示应减少哪个轴或哪些轴。  

* 0 / ‘index’ : 减少索引，返回一个索引为原始列标签的 Series。  
* 1 / ‘columns’ : 减少列，返回一个索引为原始索引的 Series。  
* None : 减少所有轴，返回一个标量。  

#### pandas.Series.astype  
**Series.astype(*dtype, copy=True, errors='raise')***  

将 pandas 对象转换为指定的 dtype ***dtype***。  

**参数：**  
**dtype： *data type, or dict of column name -> data type***  
使用 numpy.dtype 或 Python 类型将整个 pandas 对象转换为相同类型。或者，使用 {col: dtype, ...}，其中 col 是列标签，dtype 是 numpy.dtype 或 Python 类型，将 DataFrame 的一个或多个列转换为特定于列的类型。  

**Returns：**  
**casted： *与调用者相同的类型***  

```python
>>> df1
   id  sku name
0   1  NaN   aa
>>> df2
   id    sku name
0   1    NaN   aa
1   2    NaN   bb
2   3  HH-Y6   cc
3   4  HH-Y7   dd
>>> type(df1.sku)
<class 'pandas.core.series.Series'>
>>> type(df2.sku)
<class 'pandas.core.series.Series'>
>>> try:
...     df1['sku'] = df1.sku.str.extract(r'(\w+)')
... except AttributeError as e:
...     print(e)
...
Can only use .str accessor with string values!
>>> try:
...     df2['sku'] = df2.sku.str.extract(r'(\w+)')
... except AttributeError as e:
...     print(e)
...
>>> df2
   id  sku name
0   1  NaN   aa
1   2  NaN   bb
2   3   HH   cc
3   4   HH   dd
>>> try:
...     df1['sku'] = df1.sku.astype(str).str.extract(r'(\w+)')
... except AttributeError as e:
...     print(e)
...
>>> df1
   id  sku name
0   1  nan   aa
>>> type(df1.sku.astype(str))
<class 'pandas.core.series.Series'>
>>>
```

#### pandas.Series.fillna
**Series.fillna(_value=None, \*, method=None, axis=None, inplace=False, limit=None, downcast=None_)**  
使用指定方法填充 NA/NaN 值。  

**参数：**  
**value: _scalar, dict, Series, or DataFrame_**  
用于填充空缺的值（例如 0），或者一个 dict/Series/DataFrame 的值指定用于每个索引（对于 Series）或列（对于 DataFrame）的值。 不在 dict/Series/DataFrame 中的值将不会被填充。这个值不能是列表。  

**inplace：** ***bool, default False***  
如果 True, 就地填充。注意：这将修改此对象的任何其他视图（例如，DataFrame 中列的非复制切片）。  

**Returns：**  
**Series or None**  
填充了缺失值的对象或者 None，如果 **inplace=True**。  
<br />

#### pandas.Series.isin
Series.**isin**(*self, values*)  
Check whether *values* are contained in Series.

Return a boolean Series showing whether each element in the Series matches an element in the passed sequence of *values* exactly.

**参数：**  
**values：** *必须是集合或类列表*    
The sequence of values to test. 传递一个单字符串将抛出一个 TypeError. 将一个单字符串变成一个单元素的列表代替。

**返回值：** **Series**  
Series of booleans indicating if each element is in values.

```python
>>> df
  trade_date   ggt_ss   ggt_sz      hgt      sgt  north_money  south_money
0   20200515   871.53  1206.17  -111.53  1305.91      1194.38      2077.70
1   20200514  2471.56  1604.79 -1650.19   325.38     -1324.81      4076.35
2   20200513  1478.46  1915.81    26.09  -230.73      -204.64      3394.27
3   20200512   752.76  1075.14   561.87  1188.07      1749.94      1827.90
4   20200511 -2296.58   659.60  1071.89  1575.67      2647.56     -1636.98
>>> s = df['north_money']
>>> type(s)
<class 'pandas.core.series.Series'>
>>> s
0    1194.38
1   -1324.81
2    -204.64
3    1749.94
4    2647.56
Name: north_money, dtype: float64
>>> a = s.isin(['2647.56'])
>>> type(a)
<class 'pandas.core.series.Series'>
>>> a
0    False
1    False
2    False
3    False
4     True
Name: north_money, dtype: bool
>>> df[a]
  trade_date   ggt_ss  ggt_sz      hgt      sgt  north_money  south_money
4   20200511 -2296.58   659.6  1071.89  1575.67      2647.56     -1636.98
>>>
```

#### pandas.Series.isna
**Series.isna()**  

检测缺失值。

返回一个相同大小的布尔值对象，表明值是否为 NA。 NA 值，例如 None 或 **numpy.NaN**，被映射到 True 值。 其他所有内容都映射到 False 值。空字符串 '' 或 **numpy.inf** 等字符不被视为 NA 值（除非您设置 **pandas.options.mode.use_inf_as_na = True**）。  

**Returns：** **Series**  
Series 中每个元素的布尔值掩码，表明元素是否为 NA 值。  

#### pandas.Series.isnull
**Series.isnull()**  

Series.isnull 是 Series.isna 的别名。  

检测缺失值。

返回一个相同大小的布尔值对象，表明值是否为 NA。 NA 值，例如 None 或 **numpy.NaN**，被映射到 True 值。 其他所有内容都映射到 False 值。空字符串 '' 或 **numpy.inf** 等字符不被视为 NA 值（除非您设置 **pandas.options.mode.use_inf_as_na = True**）。  

**Returns：** **Series**  
Series 中每个元素的布尔值掩码，表明元素是否为 NA 值。
<br><br>

#### pandas.Series.item
**Series.item()**  
返回底层数据的第一个元素作为一个 Python 标量。  

**返回值：**  
**标量**  
Series 或 Index 的第一个元素。  

**抛出**  
**ValueError**  
如果数据的长度不是 1。  

只有确定数据的长度为 1 时，才能使用该方法。
<br><br>

#### pandas.Series.replace
Series.**replace**(*to_replace=None, value=None, inplace=False, limit=None, regex=False, method='pad'*)  

用 *value* 替换 *to_replace* 中给出的值。  

Series 的值被动态地替换为其它值。  

**参数：**  
**to_replace：** **_str, regex, list, dict, Series, int, float, or None_**  
如何找到将被替换的值。  
* 数值，字符串或正则表达式：  
    * 数值：等于 *to_replace* 的数值将被替换为 *value*  
    * 字符串：与 *to_replace* 完全匹配的字符串将被替换为 *value*  
    * 正则表达式：匹配 *to_replace* 的正则表达式将被替换为 *value*  

**value：** **_scalar, dict, list, str, regex, 默认值 None_**  
替换与 *to_replace* 匹配的任何值的值。对于 DataFrame，可以使用值的字典来指定每列使用哪个值（不在字典中的列将不会被填充）。 正则表达式、字符串和列表或此类对象的字典也是被允许的。  

**inplace：** **_bool, 默认值 False_**  
如果为 True，则就地执行操作并返回 None。  

**regex：** **_bool or same types as to_replace, 默认值 False_**  
是否将 *to_replace* 和/或 *value* 解释为正则表达式。如果这是 **True** 那么 *to_replace 必须*是一个字符串。 或者，这可以是正则表达式或正则表达式列表、字典或数组，在这种情况下 *to_replace* 必须为 **None**。  

**Returns：** **Series**  
替换后的对象。  

```python
>>> df = pd.DataFrame({"股票简称": ["中国电信", "京东方A", "华润材料"], "holders": ["303.1684万", "141.0821万", 3]})
>>> df
   股票简称    holders
0  中国电信  303.1684万
1  京东方A  141.0821万
2  华润材料          3
>>> df.holders.replace('万', 'E4', inplace=True, regex=True)
>>> df
   股票简称     holders
0  中国电信  303.1684E4
1  京东方A  141.0821E4
2  华润材料           3
```

#### pandas.Series.str.contains
```py
Series.str.contains(pat, case=True, flags=0, na=<no_default>, regex=True)
```

测试模式或正则表达式是否包含在 Series 或 Index 的字符串中。  

根据给定的模式或正则表达式是否包含在 Series 或 Index 的字符串中，返回对应的布尔型 Series 或 Index。

**参数：**  
**pat：** ***str***  
字符序列或正则表达式。  

**na：** ***标量，可选的***  
为缺失值填充的值。默认值依赖于数组的数据类型。对于对象数据类型，使用 `numpy.nan`。对于可为空的 `StringDtype`，使用 `pandas.NA`。对于 "str" dtype，则使用 `False`。  

**regex：** ***布尔，默认值 True***  
如果为 True，则认为 pat 是一个正则表达式。  

如果为 False，则将 pat 当做一个字面值字符串。  

**返回值：**  
**由布尔值组成的 Series 或 Index**  
一个由布尔值组成的 Series 或 Index，用于指示给定的模式是否包含在该 Series 或 Index 中每个元素的字符串内。  

```py
>>> df = pd.DataFrame(data={"c1": ["a1-b1", "a1-b2", np.nan, "a1-b3你", "a1-b4好"], "c2": [2, 4, 6, 8, 10]}, index=['a', 'b', 'c', 'd', 'e'])
>>> df
       c1  c2
a   a1-b1   2
b   a1-b2   4
c     NaN   6
d  a1-b3你   8
e  a1-b4好  10
>>> df.c1.str.contains(r'[^a-z0-9-]')
a    False
b    False
c      NaN
d     True
e     True
Name: c1, dtype: object  # 只要 Series 的值中有一个 NaN，则其 dtype 就不是 bool 类型
>>> df.c1.str.contains(r'[^a-z0-9-]', na=False)  # 如果不想让缺失值被视为匹配，则将 na 设为 False
a    False
b    False
c    False
d     True
e     True
Name: c1, dtype: bool    # bool 类型只有 2 个值，只有当 Series 的所有值都是 True 或 False，其 dtype 才是 bool 类型
>>> df[df.c1.str.contains(r'[^a-z0-9-]', na=False)]
       c1  c2
d  a1-b3你   8
e  a1-b4好  10
>>> df.c1.str.contains(r'[^a-z0-9-]', na=True)  # 如果想让缺失值视为匹配，则将 na 设为 True
a    False
b    False
c     True
d     True
e     True
Name: c1, dtype: bool
>>> df[df.c1.str.contains(r'[^a-z0-9-]', na=True)]
       c1  c2
c     NaN   6
d  a1-b3你   8
e  a1-b4好  10
>>>
```

当布尔 Series 中存在空值时，其数据类型将变为 object，这时如果使用布尔向量（bool Series）做筛选，则将抛出 `ValueError: Cannot mask with non-boolean array containing NA / NaN values`。  

```py
>>> df.c1.str.contains(r'[^a-z0-9-]')
a    False
b    False
c      NaN
d     True
e     True
Name: c1, dtype: object
>>> try:
...     df[df.c1.str.contains(r'[^a-z0-9-]')]
... except ValueError as e:
...     print(e)
... 
Cannot mask with non-boolean array containing NA / NaN values
>>> df.c1.str.contains(r'[^a-z0-9-]', na=True)
a    False
b    False
c     True
d     True
e     True
Name: c1, dtype: bool
>>> df[df.c1.str.contains(r'[^a-z0-9-]', na=True)]
       c1  c2
c     NaN   6
d  a1-b3你   8
e  a1-b4好  10
>>>
```

DataFrame 的索引运算符 `[]` 中使用的 boolean_Series 通常由条件表达式生成，只有当生成的 boolean_Series 中的值全是布尔类型（True 或 False）时，才能用来做筛选，否则将抛出 `ValueError: Cannot mask with non-boolean array containing NA / NaN values` 的错误。  

#### pandas.Series.str.extract  
**Series.str.extract(*pat, flags=0, expand=True*)**  

将正则表达式 *pat* 中的捕获组提取为 DataFrame 中的列。  

对于 Series 中的每个主题字符串，从正则表达式 *pat* 的第一个匹配项中提取组。  

**参数：**  
**pat：** ***str***  
带有捕获组的正则表达式模式。  

**Returns：** **DataFrame 或 Series 或 Index**  
一个 DataFrame，每个主题字符串一行，每组一列。正则表达式 pat 中的任何捕获组名称都将用于列名称；否则将使用捕获组编号。每个结果列的 dtype 始终是 object，即使没有找到匹配项。如果 **expand=False** 并且 pat 只有一个捕获组，则返回一个 Series （如果主题是系列）或索引（如果主题是索引）。  

```py
>>> df = pd.DataFrame(data=['a1-b1', 'a1-b2', np.nan, 'a1-b2好', '你好'], columns=['sku'])
>>> df
      sku
0   a1-b1
1   a1-b2
2     NaN
3  a1-b2好
4      你好
>>> df.sku.str.extract(r'([a-z1-9]+)')
     0
0   a1
1   a1
2  NaN
3   a1
4  NaN
>>> 
```

Series.str.extract 返回的数据长度始终与 Series 一致，空值返回 NaN，未匹配的值也返回 NaN。
<br><br>

#### pandas.Series.to_dict
**Series.to_dict(_into=<class 'dict'>_)**  
将 Series 转换为 {label -> value} 字典或类似字典的对象。  

**Returns：**  **collections.abc.Mapping**  
Series 的键-值表示。  

**示例**  

```python
>>> df = pd.read_excel("map.xlsx", sheet_name="汇率表CN")
>>> df
     汇率    CNY
0    US  6.330
1    UK  8.100
2    EU  6.800
3    JP  0.049
4    CA  4.900
5    AU  4.450
6    MX  0.290
7    BR  1.100
8   SEK  0.600
9    PL  1.430
10   TR  0.400
>>> df.set_index("汇率")
       CNY
汇率
US   6.330
UK   8.100
EU   6.800
JP   0.049
CA   4.900
AU   4.450
MX   0.290
BR   1.100
SEK  0.600
PL   1.430
TR   0.400
>>> df.set_index("汇率").CNY.to_dict()
{'US': 6.33, 'UK': 8.1, 'EU': 6.8, 'JP': 0.049, 'CA': 4.9, 'AU': 4.45, 'MX': 0.29, 'BR': 1.1, 'SEK': 0.6, 'PL': 1.43, 'TR': 0.4}
```

### DataFrame
**构造函数**  
[DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html#pandas.DataFrame)([data, index, columns, dtype, copy])

二维、大小可变、可能包含异构数据的表格型数据。

**属性及底层数据**  
坐标轴  

[DataFrame.index](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.index.html#pandas.DataFrame.index)

DataFrame 的索引（行标签）。

DataFrame.columns

The column labels of the DataFrame.

#### pandas.DataFrame
```py
class pandas.DataFrame(data=None, index=None, columns=None, dtype=None, copy=None)
```

二维的、尺寸可变的、潜在异构的表格数据。 

数据结构还包含有标签的轴（行和列）。算术运算会在行标签和列标签上进行对齐。可以将其视为一个类似于字典的容器，用于存储 Series 对象。这是 Pandas 的主要数据结构。 

**参数:** 
**data：_ndarray (结构化的或同质的), Iterable, dict, 或 DataFrame_** 
字典可以包含 Series、arrays、常量、dataclass或类列表对象。如果数据是一个字典，列顺序遵循插入顺序。如果字典包含已定义索引的 Series，则会根据其索引进行对齐。如果数据本身就是 Series 或 DataFrame，也会发生这种对齐。对齐是在 Series/DataFrame 输入上完成的。 

如果数据是一个字典列表，列的顺序遵循插入顺序。 

**index：** _**Index 或 array-like**_ 
用于结果框架（frame）的索引。如果输入数据中没有索引信息且未提供索引，则默认使用范围索引（RangeIndex）。 

**columns：** _**Index 或 array-like**_ 
当数据没有列标签时，用于结果框架（frame）的列标签，默认为范围索引（RangeIndex，例如 0, 1, 2, …, n）。如果数据中包含列标签，则会执行列选择。  
当 *data* 中的数据没有标签时，columns 的值用作列标签；当 *data* 中的数据含有标签时，columns 的值用于列的筛选及排序。  


**通过列表创建 DataFrame 实例**  
通过列表创建一个单列或单行的 DataFrame 实例  
如果未提供index参数，则索引（行标签）默认使用范围索引（RangeIndex）。  
如果未提供columns参数，则列标签默认使用范围索引（RangeIndex）。  

```py
>>> df = pd.DataFrame(data=[1, 3, 5, 7])
>>> df
   0
0  1
1  3
2  5
3  7
>>> df = pd.DataFrame(data=['a1-b1', 'a1-b2', np.nan, 'a1-b2好'],
                      columns=['sku'])  # 即使是单列，也必须使用数组的形式
>>> df
      sku
0   a1-b1
1   a1-b2
2     NaN
3  a1-b2好
>>> df = pd.DataFrame(data=[[1, 3, 5, 7]])
>>> df
   0  1  2  3
0  1  3  5  7
>>> df = pd.DataFrame(data=[[1, 3, 5, 7], [2, 4, 6, 8]])
>>> df
   0  1  2  3
0  1  3  5  7
1  2  4  6  8
>>>
```

当 *data* 参数为一个列表，且其构成元素不是列表时，创建的是一个单列 DataFrame 实例；如果其构成元素为列表时，每一个元素代表 DataFrame 的一行。

**通过字典创建 DataFrame 实例**  
通过字典创建 DataFrame 实例时，每一个键值对代表一列，其中键为列标签（列名）。  
如果指定 *index* 参数，*index* 的长度需与列（或DataFrame）的长度一致。  

```py
>>> df = pd.DataFrame(data={"c1": [1, 3, 5, 7], "c2": [2, 4, 6, 8]})
>>> df
   c1  c2
0   1   2
1   3   4
2   5   6
3   7   8
>>> df = pd.DataFrame(data={"c1": [1, 3, 5, 7], "c2": [2, 4, 6, 8]}, index=['a', 'b', 'c', 'd'])
>>> df
   c1  c2
a   1   2
b   3   4
c   5   6
d   7   8
>>>
```

#### pandas.DataFrame.all
DataFrame.all(*axis=0, bool_only=None, skipna=True, level=None, \*\*kwargs*)  
返回至少一个轴上的所有元素是否为真。  

返回真，如果在一个 series 中或者沿 Dataframe 的一个轴上至少有一个元素为假或等价（例如：0或者空）则返回假。

**参数：**  
**axis：** **_{0 or ‘index’, 1 or ‘columns’, None}, default 0_**  
表明哪一个轴（or axes）应该被缩减。

* 0/‘index’: 缩减索引，返回一个 Series，其索引是原来的列标签。  
* 1/‘columns’: 缩减列，返回一个 Series，其索引是原来的索引。  
* None: 缩减所有轴，返回一个标量。  

**返回值**  
**Series 或者 DataFrame**  
如果指定了 level 则返回 DataFrame；否则返回 Series。  

**例子**  
**DataFrames**  
通过字典构建一个 dataframe。

```python
>>> df = pd.DataFrame({'col1': [True, True, True], 'col2': [True, True, False], 'col3': [True, False, False]})
>>> df
   col1   col2   col3
0  True   True   True
1  True   True  False
2  True  False  False
```

默认行为检查列式的值是否都返回真。

```python
>>> df.all()
col1     True
col2    False
col3    False
dtype: bool
>>>
```

指定 axis='columns'（或者 axis=1）以检查是否行式的值都返回真。

```python
>>> df.all(axis='columns')
0     True
1    False
2    False
dtype: bool
>>> df.all(axis=1)
0     True
1    False
2    False
dtype: bool
```

或者指定 axis=None 以检查是否所有值都为真。

```python
>>> df.all(axis=None)
False
```
<br>

#### pandas.DataFrame.columns
**DataFrame.columns**  
DataFrame 的列标签。

```py
>>> df = pd.DataFrame({'A': [1, 2], 'B': [3, 4]})
>>> df
   A  B
0  1  3
1  2  4
>>> df.columns
Index(['A', 'B'], dtype='object')
>>> type(df.columns)
<class 'pandas.core.indexes.base.Index'>
>>> pd.Index
<class 'pandas.core.indexes.base.Index'>
>>> pd.Index is pd.core.indexes.base.Index
True
>>> df.columns = ['a', 'c']  # 修改 DataFrame 的列标签
>>> df
   a  c
0  1  3
1  2  4
>>> df.columns = ['x'] + df.columns[1:].to_list()
>>> df
   x  c
0  1  3
1  2  4
>>>
```

通过给 `df.columns` 赋值的形式来修改列名时，需使用列表的形式。  

如果要修改完整的列标签名称，建议使用 `df.columns` 赋值的形式来修改列名，如果是部分修改（比如修改指定列的标签名称），建议使用 `df.rename(columns={'old_label': 'new_label'})` 的形式来修改指定列的列名。
<br><br>

#### pandas.DataFrame.copy
**DataFrame.copy**(_**deep**=True_)  
复制该对象的索引及数据。

当 `deep=True`（默认值），将创建一个复制了调用对象的数据和索引的新对象。修改副本的数据或索引将不会影响原来的对象，反之亦然（参见下面的备注）。  

当 `deep=False` 时，将创建一个没有复制调用对象的数据和索引（仅复制指向数据和索引的引用）的新对象。对原始数据的任何修改都将影响浅拷贝（反之亦然）。

**备注**  
上面描述的 `deep=False` 的行为将在 pandas 3.0 中发生改变。“写时复制”（Copy-on-Write）机制将被设为默认启用。这意味着，当设置 `deep=False` 返回“浅”拷贝时，将不再进行实际的数据复制。但与传统的浅拷贝不同，对原始数据的更改将不再反映在浅拷贝中（反之亦然）。相反，它利用了一种惰性（或称延迟）拷贝机制，仅在原始对象或浅拷贝中的任一者发生修改时，才会真正复制数据。

你可以通过启用写时复制 `pd.options.mode.copy_on_write = True` 来获得这种未来的行为和改进。

**参数：**  
**deep：** ***bool，默认值 True***  
创建一个深拷贝，包含一份数据和索引的副本。当 `deep=False` 时，既不复制索引也不复制数据。

**返回值：**  
**Series 或 DataFrame**  
匹配调用者的对象类型。

```py
>>> fba = {}
>>> df
  shipping
0     70.5
1      NaN
2       重发
>>> fba['BR01'] = df.copy()   # 将 df 的深拷贝赋值给字典的键 'BR01'
>>> fba['BR01']
  shipping
0     70.5
1      NaN
2       重发
>>> df.drop(1, inplace=True)  # 删除原始对象 df 中索引为 1 的行
>>> df
  shipping
0     70.5
2       重发
>>> fba['BR01']    # 深拷贝副本内容未变
  shipping
0     70.5
1      NaN
2       重发
>>> fba['BR01'].drop(2, inplace=True)  # 修改深拷贝副本的内容
>>> fba['BR01']
  shipping
0     70.5
1      NaN
>>> df         # 原对象内容不变
  shipping
0     70.5
2       重发
>>>
```
<br>

#### pandas.DataFrame.div
**DataFrame.div(_other, axis='columns', level=None, fill_value=None_)**  
以元素的方式获取 dataframe 和 other 的浮点数除法结果（二进制运算符 *truediv*）。  

等同于 `dataframe / other`，但支持用 fill_value 替换其中一个输入中的缺失数据。使用反向版本，*rtruediv*。
<br><br>

#### pandas.DataFrame.drop
```py
DataFrame.drop(labels=None, *, axis=0, index=None, columns=None, level=None, inplace=False, errors='raise')
```  

从行或列中删除指定的标签。默认是从 index 轴删除标签，即若未指定轴，默认从索引中查找标签并删除。    
从 pandas 1.5 版本开始，*labels* 之后的所有参数都是仅关键字参数。使用位置参数的方式传递仅关键字参数会抛出 TypeError。  

通过指定标签名称和相应的轴，或直接指定索引或列名称来删除行或列。使用多索引时，可以通过指定级别来移除不同级别的标签。 有关现在未使用的级别的更多信息，请参阅*用户指南 <advanced.shown_levels>*。  

**参数：**  
**labels： *single label or list-like***  
要删除的索引（即行标签）或列标签。 元组将用作单个标签，而不被视为一个类似列表。  

**axis： *{0 or ‘index’, 1 or ‘columns’}, 默认值 0***  
是否从索引（0 或“index”）或列（1 或“columns”）中删除标签。默认删除行。  

**index： *single label or list-like***  
替代指定轴（labels，axis=0 相当于 index=labels）。  

**columns： *single label or list-like***  
替代指定轴（labels，axis=1 相当于 columns=labels）。  

**inplace： *bool, 默认值 False***  
如果为 False，则返回一个副本。 否则，就地执行操作并返回 None。  

**Returns： DataFrame or None**  
无已删除索引或列标签的 DataFrame，如果 `inplace=True`，则为 None。  

**Raises： KeyError**  
如果在所选轴中有任何标签未找到。  

**删除行**  
根据索引（行标签）删除指定行  

```py
In [145]: df
Out[145]:
                       原始单号   合计费用  Unnamed: 2
0       702-8460768-1662653  40.78         NaN
1       702-1656259-1266619  57.87         NaN
2  5cc719211cb55e42691dea14  36.98         NaN
3  5cc73780feb248784b49ed32  36.62         NaN
4       111-3184685-6900237  28.33         NaN

In [146]: df.drop(2)
Out[146]:
                       原始单号   合计费用  Unnamed: 2
0       702-8460768-1662653  40.78         NaN
1       702-1656259-1266619  57.87         NaN
3  5cc73780feb248784b49ed32  36.62         NaN
4       111-3184685-6900237  28.33         NaN

In [161]: df.drop(index=2)  # (index=2) 相当于 (2, axis=0)
Out[161]:
                       原始单号   合计费用  Unnamed: 2
0       702-8460768-1662653  40.78         NaN
1       702-1656259-1266619  57.87         NaN
3  5cc73780feb248784b49ed32  36.62         NaN
4       111-3184685-6900237  28.33         NaN
```

Pandas 默认使用的索引类型是 RangeIndex。

**删除列**  
通过列标签与指定轴删除指定列。  
通过 *columns* 参数删除指定列，删除列时推荐通过 *columns* 参数来删除，使用 *columns* 参数可以避免指定轴的问题。  

```py
In [156]: df
Out[156]:
                  原始单号   合计费用  Unnamed: 2
0  702-8460768-1662653  40.78         NaN
1  702-1656259-1266619  57.87         NaN

In [157]: df.drop('Unnamed: 2', axis=1)  # axis=1 表示从列标签中查找并删除列名为 'Unnamed: 2' 的列
Out[157]:
                  原始单号   合计费用
0  702-8460768-1662653  40.78
1  702-1656259-1266619  57.87

In [158]: df.drop(columns='Unnamed: 2')  # 删除指定的列（列名为'Unnamed: 2'）
Out[158]:
                  原始单号   合计费用
0  702-8460768-1662653  40.78
1  702-1656259-1266619  57.87

In [198]: try:
     ...:     df.drop('Unnamed: 2', 1)
     ...: except TypeError as e:
     ...:     print("TypeError:", e)
     ...:
TypeError: DataFrame.drop() takes from 1 to 2 positional arguments but 3 were given
```

Python 中，当函数调用时传入了错误数量或类型的参数，会抛出 TypeError。  
DataFrame.drop() 只接受最多 2 个位置参数（self 和 labels），但上面的代码中传了 3 个（self, 'Unnamed: 2', 1），所以是典型的 TypeError。
<br><br>

#### pandas.DataFrame.index
DataFrame.**index**: *Index*  
返回 DataFrame 的索引（行标签）。  

```python
In [1435]: df                                  
Out[1435]: 
       ts_code     name         management    fund_type list_date invest_type
905  163801.SZ     中银中国       中银基金       混合型  20050223         稳定型
906  510050.SH    上证50ETF       华夏基金       股票型  20050223       被动指数型
907  160105.SZ     南方积配       南方基金       混合型  20041220         混合型

In [1436]: df[df['ts_code'] == '510050.SH']    
Out[1436]: 
       ts_code     name          management   fund_type list_date invest_type
906  510050.SH    上证50ETF       华夏基金       股票型  20050223       被动指数型

In [1437]: df[df['ts_code'] == '510050.SH'].index                                              
Out[1437]: Int64Index([906], dtype='int64')
```

查询符合指定条件的行的索引  

```py
In [163]: df
Out[163]:
                  原始单号   合计费用  Unnamed: 2
0  702-8460768-1662653  40.78         NaN
1  702-1656259-1266619  57.87         NaN

In [164]: df.index
Out[164]: RangeIndex(start=0, stop=2, step=1)

In [165]: df[df['合计费用'] == 57.87].index
Out[165]: Index([1], dtype='int64')
```
<br><br>

#### pandas.DataFrame.loc
***property*** **DataFrame.loc**  
Access a group of rows and columns 通过标签或一个布尔数组访问一组行和列。

`.loc[]` 主要基于标签，但也可以与一个布尔数组一起使用。

允许的输入是：

* 一个单独的标签，例如 `5` 或 `'a'`（注意：`5` 被解释为索引的标签（即 `5` 被解释为行标签），而**永远**不会被解释为索引中的整数位置）。  
* 一个列表或标签数组，例如 `['a', 'b', 'c']`。  
* 一个带有标签的切片对象，例如 `'a':'f'`。（**警告：** 注意与常规的 Python 切片不同，这里的起始和结束标签均包含在内。）  
* 一个与被切片的轴长度相同的布尔数组，例如 `[True, False, True]`。  
* 一个可对齐的布尔型 Series。在进行掩码操作之前，该键（key）的索引会先与目标对象的索引对齐。(就是带有索引的布尔型 Series，键指的是传递给 `.loc` 的那个布尔型 Series)  
* 一个可对齐的 Index。返回的选取结果的索引将与输入的 Index 一致。  
* 一个接受单个参数（调用该方法的 Series 或 DataFrame）的可调用函数，并且该函数返回可用于索引的有效输出（即上述任意一种形式）。  

更多信息请参考 [按标签选择](https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#indexing-label)。

**抛出：**  
**KeyError**  
如果有任意一项未找到。  

**IndexingError**  
如果传入了一个带索引的键（indexed key），但其索引无法与 DataFrame 的索引对齐。  

单标签。返回行作为一个 Series。  
df.loc[2]  
返回索引为 2 的行，返回的类型为 Series。  

```py
>>> df = pd.DataFrame(data={"c1": [1, 3, 5], "c2": [2, 4, 6]})
>>> df
   c1  c2
0   1   2
1   3   4
2   5   6
>>> df.loc[2]  # 返回索引为 2 的行，返回类型为 Series
c1    5
c2    6
Name: 2, dtype: int64
>>> type(df.loc[2])
<class 'pandas.core.series.Series'>
>>> df.loc[2, 'c1']         # 返回索引为 2，列标签为 'c1' 的数据
np.int64(5)
>>> print(df.loc[2, 'c1'])
5
>>> type(df.loc[2, 'c1'])
<class 'numpy.int64'>
```

`df.loc[2, 'c1']` 可以理解为先取 df 中索引为 `2` 的行，再在该行中取 'c1' 列的数据，后面的几种 `df.loc[]` 的用法只要有列标签的都可以这么理解。  

注意：np.int64(5) 只是在交互式环境中为了调试方便而显示的“repr”形式，实际存储、传输、打印时都是纯数值 5。  

标签列表。使用 `[[]]` 返回一个 DataFrame。  
df.loc[['a', 'b']]  
选取索引为 'a' 和 'b' 的行，`.loc[]` 操作的永远是行，而 `[]` 操作的有可能是行，也有可能是列  


```py
>>> df = pd.DataFrame(data=[[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]],
...                   columns=list("abc"), index=list("abcd"))
>>> df
    a   b   c
a   1   2   3
b   4   5   6
c   7   8   9
d  10  11  12
>>> df.loc[['a', 'b']]  # 选择行标签（索引）为 'a' 和 'b' 的两行
   a  b  c
a  1  2  3
b  4  5  6
>>> df[['a', 'b']]      # 选择列标签为 'a' 和 'b' 的两列
    a   b
a   1   2
b   4   5
c   7   8
d  10  11
>>> 
```

df.loc['b':'d']  
从行标签（索引）为 'b' 的行开始选取，一直选到行标签为 'd' 的行，包含 'b' 和 'd' 行。  

```py
>>> df.loc['b':'d']
    a   b   c
b   4   5   6
c   7   8   9
d  10  11  12
```

df[[True, False, True, False]]  
布尔数组的长度需与被切片的轴（即行标签所在的轴）的长度相同  

```py
>>> df[[True, False, True, False]]  # 按位置（数字索引位置）匹配
   a  b  c
a  1  2  3
c  7  8  9
```

**可对齐的布尔型 Series**  
df.loc[df['a'] > 5]  
筛选出 'a' 列中的值大于 5 的行  

```py
>>> mask = df['a'] > 5
>>> type(mask)
<class 'pandas.core.series.Series'>
>>> mask    # mask 是一个带有索引（'a', 'b', 'c', 'd'）的布尔 Series。
a    False
b    False
c     True
d     True
Name: a, dtype: bool
>>> df.loc[mask]
    a   b   c
c   7   8   9
d  10  11  12
>>> df.loc[df['a'] > 8, 'c']
d    12
Name: c, dtype: int64
>>> type(df.loc[df['a'] > 8, 'c'])
<class 'pandas.core.series.Series'>
>>> df.loc['d', 'c']
np.int64(12)
>>> type(df.loc['d', 'c'])
<class 'numpy.int64'>
```

上文中的键指的就是 mask，而键的索引指的是 mask 的索引（'a', 'b', 'c', 'd'）。  
可以看到当单标签与列标签联合使用时，返回的是数据本身的类型（pandas中的数据类型是采用的Numpy的数据类型，而非标准的Python数据类型）。  
当可对齐的布尔型 Series 与列标签结合使用时，返回的数据类型是 Series。  

```py
>>> other_mask = pd.Series(data=[True, False, True, False], index=['c', 'b', 'd', 'a'])
>>> other_mask
c     True
b    False
d     True
a    False
dtype: bool
>>> df.loc[other_mask]  # 在进行掩码操作前，other_mask 的索引会先与 df 的索引对齐
    a   b   c
c   7   8   9
d  10  11  12
```

#### pandas.DataFrame.merge  
```py
DataFrame.merge(right, how='inner', on=None, left_on=None, right_on=None, left_index=False, right_index=False, sort=False, suffixes=('_x', '_y'), copy=None, indicator=False, validate=None)
``` 

用数据库风格的 join 将 DataFrame 或命名 Series 对象合并。  

一个命名的 Series 对象被视为具有单个命名列的 DataFrame。  

连接是在列或索引上完成的。 如果在列上连接列，则 DataFrame 索引*将被忽略*。否则，如果合并索引上的索引或列上的索引，则索引将被传递。 执行交叉合并时，不允许指定任何用于连接的列。  

**警告**  
如果两个键列中都包含键值为 null 的行，则这些行会相互匹配。这与常规的 SQL 连接行为不同，可能导致意外的结果。  

```py
>>> df1 = pd.DataFrame({'key': [np.nan, 'A'], 'val1': [1, 2]})
>>> df1
   key  val1
0  NaN     1
1    A     2
>>> df2 = pd.DataFrame({'key': [np.nan, 'B'], 'val2': [10, 20]})
>>> df2
   key  val2
0  NaN    10
1    B    20
>>> df1.merge(df2, how="inner")
   key  val1  val2
0  NaN     1    10
>>>
```

Pandas 在 merge 操作中对 null 值做了特殊处理：显式地让 null 与 null 匹配。  

**参数：**  
**right： *DataFrame or named Series***  
要合并的对象。  

**how： *{‘left’, ‘right’, ‘outer’, ‘inner’, ‘cross’}, 默认值 ‘inner’***  
要执行的合并类型。  

* left: 仅使用左帧中的键，类似于 SQL 左外连接；保留键的顺序。  
* right: 仅使用右帧中的键，类似于 SQL 右外连接；保留键的顺序。  
* outer: 使用两个帧中键的并集，类似于 SQL 全外连接；按字典顺序对键进行排序。  
* inner: 使用来自两个帧的键的交集，类似于 SQL 内连接；保留左键的顺序。  
* cross: 从两个帧创建笛卡尔积，保留左键的顺序。  

**on：** ***标签或列表***  
用于连接的列名或索引层级名称。这些名称必须在两个 DataFrame 中都存在。如果 on 为 None，且不是基于索引进行合并，则默认使用两个 DataFrame 列名的交集。  

**返回值： DataFrame**  
两个对象合并后的 DataFrame。  

```py
>>> df1 = pd.DataFrame({"sku": ['A', 'B', 'C'], "fulfill": ['Amazon', 'Amazon', 'Amazon']})
>>> df2 = pd.DataFrame({"sku": ['A', 'B', 'D'], "成本": [10, 20, 30]})
>>> df1
  sku fulfill
0   A  Amazon
1   B  Amazon
2   C  Amazon
>>> df2
  sku  成本
0   A  10
1   B  20
2   D  30
>>> df1.merge(df2, on='sku', how="inner")
  sku fulfill  成本
0   A  Amazon  10
1   B  Amazon  20
>>> df1.merge(df2, on='sku', how="left")
  sku fulfill    成本
0   A  Amazon  10.0
1   B  Amazon  20.0
2   C  Amazon   NaN
>>> df1.loc[1, 'sku'] = np.nan
>>> df1
   sku fulfill
0    A  Amazon
1  NaN  Amazon
2    C  Amazon
>>> df1.merge(df2, on='sku', how='inner')
  sku fulfill  成本
0   A  Amazon  10
>>> df1.merge(df2, on='sku', how='left')
   sku fulfill    成本
0    A  Amazon  10.0
1  NaN  Amazon   NaN
2    C  Amazon   NaN
>>> df3 = pd.DataFrame({"sku": [], "fulfill": []})
>>> df3
Empty DataFrame
Columns: [sku, fulfill]
Index: []
>>> df3.merge(df2, on='sku', how='inner')
Empty DataFrame
Columns: [sku, fulfill, 成本]
Index: []
>>> df3.merge(df2, on='sku', how='left')
Empty DataFrame
Columns: [sku, fulfill, 成本]
Index: []
>>>
```

当合并类型为 `inner` 时，使用两者的交集，只有当要连接的列（上例中为 'sku' 列）或索引层级中的值在两边都具有时（即两边要连接的列中值的交集），才会保留该值所在的行，其余的行将被直接删除。  
当合并类型为 `left` 时，将始终保留左侧的行及其索引顺序。对于左侧 `sku` 中没有匹配的值，其合并列中的值将为空（即NaN）。  
如果左侧的 DataFrame 无数据，则不管是 `inner` 还是 `left` 合并类型，都只增加右侧的列，而不增加数据。

能够使用 df.merge() 完成的工作绝不可使用 for 循环，两者的速度差距是数量级的。
<br><br>

#### pandas.DataFrame.rename
```py
DataFrame.rename(mapper=None, *, index=None, columns=None, axis=None, copy=None, inplace=False, level=None, errors='ignore')
```

重命名列标签或索引标签。

函数 / 字典的值必须是唯一的（一一对应）。不包含在字典 / Series 中的标签将保持不变。列出的额外标签不会引发错误。

更多信息请参考 [用户指南](https://pandas.pydata.org/pandas-docs/stable/user_guide/basics.html#basics-rename)。

**参数：**  
**mapper：** ***类字典或函数***  
应用到该轴的值上的类字典型或函数型转换。使用 `mapper` 和 `axis` 来指定要应用 `mapper` 的目标轴，或者直接使用 `index` 和 `columns`。

**index：** ***类字典或函数***  
指定轴的替代方式（`mapper, axis=0` 等同于 `index=mapper`）。

**columns：** ***类字典或函数***  
指定轴的替代方式（`mapper, axis=1` 等同于 `columns=mapper`）。

**axis：** ***{0 或 ‘index’, 1 或 ‘columns’}, 默认值 0***  
应用 `mapper` 的目标轴。可以是轴的名称 (‘index’, ‘columns’) 或数字 (0, 1)。默认值是 ‘index’。

**copy：** ***bool, 默认值 True***  
同时也复制底层数据。

**备注**  
*copy* 参数在 Pandas 3.0 版本中将改变其行为。写时复制将被默认启用，这意味着所有带有 *copy* 关键字的方法都将使用一种惰性复制机制来推迟实际的复制操作，并忽略 *copy* 关键字。在未来版本的 Pandas 中，*copy* 关键字将被彻底移除。  
您现在就可以通过开启“写时复制”功能来体验未来的行为及改进：
`pd.options.mode.copy_on_write = True`

**inplace：** ***bool, 默认值 False***  
是否修改 DataFrame 本身，而不是创建一个新的 DataFrame。如果为 True，则 copy 参数的值将被忽略。

**返回值：**  
**DataFrame 或 None**  
带有被重命名的轴标签的 DataFrame 或 None 如果 `inplace=True` 的话。

我们强烈推荐使用关键字参数以阐明你的目的。

使用一个映射来重命名列：

```py
>>> df = pd.DataFrame({"A": [1, 2], "B": [3, 4]})
>>> df
   A  B
0  1  3
1  2  4
>>> df.rename(columns={"A": "a", "B": "c"})
   a  c
0  1  3
1  2  4
>>>
```
<br>

#### **pandas.DataFrame.reset_index**  
**DataFrame.reset_index(*level=None, drop=False, inplace=False, col_level=0, col_fill=''*)**  
重置索引，或它的一个级别。  

重置 DataFrame 的索引，并使用默认索引。 如果 DataFrame 有 MultiIndex，则此方法可以删除一个或多个级别。  

**参数：**  
**level：** ***int, str, tuple, or list, default None***  
仅从索引中删除给定的级别。 默认情况下删除所有级别。  

**drop：**  ***bool, 默认值 False***  
不要试图将索引插入 dataframe 列。 这会将索引重置为默认整数索引。（默认会将索引插入到 dataframe 的第一列，列标签为“index”）  

**inplace：** ***bool, 默认值 False***  
就地修改 DataFrame（不要创建新对象）。  

**Returns： DataFrame or None**  
具有新索引的 DataFrame，如果 `inplace=True`，则为 `None`。  

**例子**  

```python
>>> df = pd.DataFrame([('bird', 389.0),     
...                    ('bird', 24.0),   
...                    ('mammal', 80.5),
...                    ('mammal', np.nan)],
...                   index=['falcon', 'parrot', 'lion', 'monkey'],
...                   columns=('class', 'max_speed'))
>>> df
         class  max_speed
falcon    bird      389.0
parrot    bird       24.0
lion    mammal       80.5
monkey  mammal        NaN
```

当我们重置索引时，旧索引被作为列添加，并使用新的顺序索引：  

```python
>>> df.reset_index()
    index   class  max_speed
0  falcon    bird      389.0
1  parrot    bird       24.0
2    lion  mammal       80.5
3  monkey  mammal        NaN
```

我们可以使用 *drop* 参数来避免将旧索引添加为列：  

```python
>>> df.reset_index(drop=True)
    class  max_speed
0    bird      389.0
1    bird       24.0
2  mammal       80.5
3  mammal        NaN
```

#### pandas.DataFrame.sort_values
DataFrame.**sort_values**(*by, axis=0, ascending=True, inplace=False, kind='quicksort', na_position='last', ignore_index=False, key=None*)  
沿任一轴按值排序。

**参数：**  
**by：** *__字符串或字符串列表__*

**axis：** *__{0 or ‘index’, 1 or ‘columns’}, default 0__*  
按指定轴排序。

**ascending：** *__布尔值或布尔值列表，默认为真__*  
按升序或降序排序。多重排序请使用列表。如果这是一个布尔值列表，则它必须匹配 *by* 参数的长度。

**inplace：** *__布尔值，默认为假__*  
如果为真，则就地执行。

**na_position：** *__{‘first’, ‘last’}, default ‘last’__*  
如果为 *first* 则将 NaNs 放在开头；如果为 *last* 则将 NaNs 放在末尾。

**例子**

```python
>>> df = pd.DataFrame({
...     'col1': ['A', 'A', 'B', np.nan, 'D', 'C'],
...     'col2': [2, 1, 9, 8, 7, 4],
...     'col3': [0, 1, 9, 4, 2, 3],
...     'col4': ['a', 'B', 'c', 'D', 'e', 'F']
... })
>>> df
  col1  col2  col3 col4
0    A     2     0    a
1    A     1     1    B
2    B     9     9    c
3  NaN     8     4    D
4    D     7     2    e
5    C     4     3    F
>>>
```

按 col1 列排序

```python
>>> df.sort_values(by=['col1'])
  col1  col2  col3 col4
0    A     2     0    a
1    A     1     1    B
2    B     9     9    c
5    C     4     3    F
4    D     7     2    e
3  NaN     8     4    D
>>>
```

按多列排序

```python
>>> df.sort_values(by=['col1', 'col2'])
  col1  col2  col3 col4
1    A     1     1    B
0    A     2     0    a
2    B     9     9    c
5    C     4     3    F
4    D     7     2    e
3  NaN     8     4    D
>>>
```

降序排列

```python
>>> df.sort_values(by='col1', ascending=False)
  col1  col2  col3 col4
4    D     7     2    e
5    C     4     3    F
2    B     9     9    c
0    A     2     0    a
1    A     1     1    B
3  NaN     8     4    D
>>>
```

将 NAs 放在最前面

```python
>>> df.sort_values(by='col1', ascending=False, na_position='first')
  col1  col2  col3 col4
3  NaN     8     4    D
4    D     7     2    e
5    C     4     3    F
2    B     9     9    c
0    A     2     0    a
1    A     1     1    B
>>>
```  
<br/>

参考链接：  
[https://pandas.pydata.org/docs/reference/frame.html](https://pandas.pydata.org/docs/reference/frame.html)
<br><br>

### 索引对象
**索引**  
这些方法中的许多（或其变体）在包含索引的对象（Series/DataFrame）上均有提供；在直接调用这些方法之前，您大概率应该优先使用那些（对象上的）方法。

[Index](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Index.html#pandas.Index)([data, dtype, copy, name, tupleize_cols])  
用于索引和对齐的不可变序列。  

#### pandas.Index
```py
class pandas.Index(data=None, dtype=None, copy=False, name=None, tupleize_cols=True)
```  
用于索引和对齐的不可变序列。

为所有 pandas 对象存储轴标签的基础对象。

***在 2.0.0 版本中发生变更：*** Index 可以容纳所有 Numpy 数值型数据类型（float16 除外）。此前仅支持 int64、uint64 和 float64 数据类型。
<br><br>

#### pandas.Index.values
***property*** **Index.values**  
返回一个代表索引中的数据的数组。

**警告**  
我们推荐使用 `Index.array` 或 `Index.to_numpy()`，具体取决于您是需要对底层数据的引用，还是需要一个 Numpy 数组。

**返回值：**  
**数组： numpy.ndarray 或 ExtensionArray**

#### pandas 修改列名
修改所有列名  

```python
>>> df = pd.DataFrame({"A1": [1, 2], "B2": [3, 4], "C3": [5, 6], "D4": [7, 8]})
>>> df
   A1  B2  C3  D4
0   1   3   5   7
1   2   4   6   8
>>> df.columns = ["A", "B", "C", "D"]
>>> df
   A  B  C  D
0  1  3  5  7
1  2  4  6  8
```

修改指定列列名  

```python
>>> df.rename(columns={"C": "c", "D": "d"}, inplace=True)
>>> df
   A  B  c  d
0  1  3  5  7
1  2  4  6  8
```
<br>

### pandas例子
pandas 示例   
1.选择DateFrame中的特定行及列  

```python
>>> import tushare as ts
>>> pro = ts.pro_api()
>>> df = pro.moneyflow_hsgt(start_date='20200511', end_date='20205015')
>>> df
  trade_date   ggt_ss   ggt_sz      hgt      sgt  north_money  south_money
0   20200515   871.53  1206.17  -111.53  1305.91      1194.38      2077.70
1   20200514  2471.56  1604.79 -1650.19   325.38     -1324.81      4076.35
2   20200513  1478.46  1915.81    26.09  -230.73      -204.64      3394.27
3   20200512   752.76  1075.14   561.87  1188.07      1749.94      1827.90
4   20200511 -2296.58   659.60  1071.89  1575.67      2647.56     -1636.98
>>> df['hgt']    # 选择'hgt'列，使用类字典属性，返回的是Series类型
0    -111.53
1   -1650.19
2      26.09
3     561.87
4    1071.89
Name: hgt, dtype: float64
>>> type(df['hgt'])
<class 'pandas.core.series.Series'>
>>> df.hgt       # 选择'hgt'列，使用点属性，返回的是Series类型
0    -111.53
1   -1650.19
2      26.09
3     561.87
4    1071.89
Name: hgt, dtype: float64
>>> type(df.hgt)
<class 'pandas.core.series.Series'>
>>> df[['hgt']]  # 选择'hgt'列，返回的是DataFrame类型
       hgt
0  -111.53
1 -1650.19
2    26.09
3   561.87
4  1071.89
>>> type(df[['hgt']])
<class 'pandas.core.frame.DataFrame'>
>>> df[['hgt', 'sgt']]  # 选择'hgt'和'sgt'列
       hgt      sgt
0  -111.53  1305.91
1 -1650.19   325.38
2    26.09  -230.73
3   561.87  1188.07
4  1071.89  1575.67
>>> df[0:2]             # 返回前两行
  trade_date   ggt_ss   ggt_sz      hgt      sgt  north_money  south_money
0   20200515   871.53  1206.17  -111.53  1305.91      1194.38      2077.70
1   20200514  2471.56  1604.79 -1650.19   325.38     -1324.81      4076.35
>>> df[1:2]             # 返回第2行，返回的是单行，如果使用 df[1] 则报错
  trade_date   ggt_ss   ggt_sz      hgt     sgt  north_money  south_money
1   20200514  2471.56  1604.79 -1650.19  325.38     -1324.81      4076.35
>>> 
```

2.查询DataFrame的总行数  

```python
>>> df = pro.income(ts_code='600031.SH', period='20191231', fields='ts_code, end_date, n_income_attr_p, update_flag')
>>> df
     ts_code  end_date  n_income_attr_p update_flag
0  600031.SH  20191231     1.120666e+10           0
1  600031.SH  20191231     1.120666e+10           1
>>> len(df)
2
>>> len(df.index)
2
>>>
```

```python
In [125]: df = pro.income(ts_code='600031.SH', start_date='20160101', end_date='20200531', 
     ...:                fields='ts_code, ann_date, end_date, n_income_attr_p, update_flag')                   

In [126]: df1 = df[df['end_date'].isin(['20161231', '20171231', '20181231', '20191231'])]                      

In [127]: df1              
Out[127]: 
      ts_code  ann_date  end_date  n_income_attr_p update_flag
1   600031.SH  20200424  20191231     1.120666e+10           1
2   600031.SH  20200424  20191231     1.120666e+10           0
9   600031.SH  20190401  20181231     6.116288e+09           1
13  600031.SH  20180417  20171231     2.092253e+09           1
17  600031.SH  20170428  20161231     2.034570e+08           0

In [128]: timeit df1.shape 
1.49 µs ± 483 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)

In [129]: timeit len(df1)  
738 ns ± 91.8 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)

In [130]: timeit len(df1.index)                        
548 ns ± 91.3 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
```

可以看到，在效率上 len(df1.index) > len(df1) > df1.shape ，如果要计算DataFrame的总行数，df.index 是更好的选择。  

3. 计算 DataFrame 指定列的列值之和  
计算前三行 north_money 列的列值之和

```python
>>> df
  trade_date      hgt       sgt  north_money
0   20200716 -2371.68  -4548.68     -6920.36
1   20200715 -1474.22  -1231.40     -2705.62
2   20200714 -4995.06 -12389.09    -17384.15
3   20200713  3342.22   3508.13      6850.35
4   20200710 -1703.96  -2689.16     -4393.12
5   20200709  3327.99   4623.42      7951.41
>>> df.north_money[0:3].sum()
-27010.13
>>>
```

### pandas 常见用法
p1. 除数列中含有0的情况

当两列（Series）相除时，如果除数为0，则结果为inf，如果除数和被除数同时为0，则结果为NaN。  

方法一：  
使用 Series.div().replace()  

```python
In [11]: df = pd.DataFrame({'a': [0, 0, 1], 'b': [0, 1, 2]})               
                                           
In [12]: df                                              
Out[12]:         
   a  b                            
0  0  0
1  0  1                    
2  1  2

In [13]: df['c'] = df['b'] / df['a']

In [14]: df
Out[14]: 
   a  b    c
0  0  0  NaN
1  0  1  inf
2  1  2  2.0

In [17]: df['d'] = df['b'].div(df['a']).replace(np.inf, 0)

In [18]: df
Out[18]: 
   a  b    c    d
0  0  0  NaN  NaN
1  0  1  inf  0.0
2  1  2  2.0  2.0

In [19]: df['d'].fillna(0, inplace=True)

In [20]: df
Out[20]: 
   a  b    c    d
0  0  0  NaN  0.0
1  0  1  inf  0.0
2  1  2  2.0  2.0
```

方法二：  
使用 np.where(condition, result, else)，np.where() 的第一个参数表示条件，第二个参数表示结果，第三个参数表示不符合条件时采用的结果。  

```python
In [21]: df = pd.DataFrame({'a': [0, 0, 1], 'b': [0, 1, 2]})

In [22]: df['c'] = df['b'] / df['a']

In [23]: df
Out[23]: 
   a  b    c
0  0  0  NaN
1  0  1  inf
2  1  2  2.0

In [24]: df['d'] = np.where(df['a'] != 0, df['b'] / df['a'], 0)

In [25]: df
Out[25]: 
   a  b    c    d
0  0  0  NaN  0.0
1  0  1  inf  0.0
2  1  2  2.0  2.0
```

## pdfplumber
pdfplumber 主要用于探测PDF文档的每一个字符、单元格和行的详细信息。将结构清晰的PDF文档转换成Excel效果很好。 

安装pdfplumber 
pip install pdfplumber 

```python
import pdfplumber
import pandas as pd


with pdfplumber.open('documents/2024-2025学年深圳市罗湖区幼儿园办学基本信息表.pdf') as pdf:
    table_data = []
    for page in pdf.pages:
        tables = page.extract_tables()
        for table in tables:
            df = pd.DataFrame(table[1:], columns=table[0])
            table_data.append(df)


final_df = pd.concat(table_data, ignore_index=True)
final_df.to_excel('documents/幼儿园pdfplumber.xlsx', index=False)

```

## pillow
PIL - Pillow (Fork of the Python Imaging Library) 
pillow安装时的包名叫pillow，导入时的包名叫PIL。 

pillow 官方文档：[https://pillow.readthedocs.io/en/stable/index.html](https://pillow.readthedocs.io/en/stable/index.html) 

安装 pillow 
pip install pillow 

```python
import PIL
```

## pip
## 安装
### 我需要安装pip吗？
pip is already installed if you are using Python 2 >=2.7.9 or Python 3 >=3.4 downloaded from [python.org](https://www.python.org/) or if you are working in a [Virtual Environment](https://packaging.python.org/tutorials/installing-packages/#creating-and-using-virtual-environments) created by [virtualenv](https://packaging.python.org/key_projects/#virtualenv) or [pyvenv](https://packaging.python.org/key_projects/#venv). Just make sure to [upgrade pip](https://pip.pypa.io/en/latest/installing/#upgrading-pip).

### 升级pip
On Linux or macOS:  
`pip install -U pip`

On Windows:  
`python -m pip install -U pip`

## 参考指南
### pip install
#### 描述
Install packages from:

* PyPI (and other indexes) using requirement specifiers.
* VCS project urls.
* Local project directories.
* Local or remote source archives.

pip also supports installing from “requirements files”, which provide an easy way to specify a whole environment to be installed.

##### 概述
Pip 安装有几个阶段：

1. Identify the base requirements. The user supplied arguments are processed here.
2. 解决依赖。什么将被安装是在这里决定的。
3. 构建 wheels. All the dependencies that can be are built into wheels.
4. 安装指定的包 (and uninstall anything being upgraded/replaced).

##### VCS 支持
pip 支持从 Git, Mercurial, Subversion 和 Bazaar 安装，并使用 URL 前缀：`git+`, `hg+`, `svn+`, 和 `bzr+` 来检测 VCS 的类型。

pip 要求你的路径中存在一个有效的 VCS 命令： `git`, `hg`, `svn`, 或 `bzr`。

VCS 项目可以在 [可编辑模式](https://pip.pypa.io/en/stable/reference/pip_install/#editable-installs) (使用 [--editable](https://pip.pypa.io/en/stable/reference/pip_install/#install-editable) 选项) 下被安装，也可以不使用可编辑模式。

* 对于可编辑模式安装，在虚拟环境下默认的克隆位置是 `<venv path>/src/SomeProject`，而全局安装的默认克隆位置是 `<cwd>/src/SomeProject`。[--src](https://pip.pypa.io/en/stable/reference/pip_install/#install-src) 选项可以被用来修改这个位置。  
* 对于非可编辑模式安装，项目在本地的一个临时目录中构建，然后被正常地安装。注意如果一个符合要求的包的版本已经被安装了，没有一个 `--upgrade` 标志 VCS 源将不会覆盖它。VCS requirements pin the package version (specified in the `setup.py` file) of the target commit, not necessarily the commit itself.  
* 当且仅当使用可编辑选项安装完成时，[pip freeze](https://pip.pypa.io/en/stable/reference/pip_freeze/#pip-freeze) 子命令将记录 VCS 要求说明符 (引用一个特定的提交)。

URL 后缀的 “project name” 组件 `egg=<project name>` 被 pip 用于它的依赖逻辑以在 pip 下载及分析元数据前确认项目。对于 `setup.py` 不在项目根目录的项目，“subdirectory” 组件被使用。“subdirectory” 组件的值应该是一个从项目的根目录开始到 `setup.py` 所在位置的一个路径。

所以如果你的仓库布局是：

* pkg_dir/  
    * setup.py # 包 `pkg` 的 setup.py  
    * some_module.py  
* other_dir/  
    * some_file  
* some_other_file  

你必须使用 `pip install -e vcs+protocol://repo_url/#egg=pkg&subdirectory=pkg_dir`.

**Git**  
pip 现在支持通过 `git`, `git+http`, `git+https`, `git+ssh`, `git+git` 和 `git+file` 进行克隆：

下面是支持的形式：

```sh
[-e] git://git.example.com/MyProject#egg=MyProject  
[-e] git+http://git.example.com/MyProject#egg=MyProject  
[-e] git+https://git.example.com/MyProject#egg=MyProject  
[-e] git+ssh://git.example.com/MyProject#egg=MyProject  
[-e] git+git://git.example.com/MyProject#egg=MyProject  
[-e] git+file:///home/user/projects/MyProject#egg=MyProject  
-e git+git@git.example.com:MyProject#egg=MyProject  
```

传递一个分支名称，一个提交哈希值，a tag name or a git ref is possible like so:

```sh
[-e] git://git.example.com/MyProject.git@master#egg=MyProject  
[-e] git://git.example.com/MyProject.git@da39a3ee5e6b4b0d3255bfef95601890afd80709#egg=MyProject  
[-e] git://git.example.com/MyProject.git@v1.0#egg=MyProject  
[-e] git://git.example.com/MyProject.git@refs/pull/123/head#egg=MyProject  
```

当传递一个提交哈希值时，指定一个完整的哈希值比一个部分的哈希值更好，因为一个完整的哈希值允许 pip 更高效地操作 (例如： 通过创建更少的网络调用)。

#### 选项
--user  
Install to the Python user install directory for your platform. 通常是 `~/.local/`，或者 Windows 平台的 %APPDATA%\Python 。 (See the Python documentation for site.USER\_BASE for full details.)

-U, --upgrade  
升级所有指定的包到最新的可用版本。依赖的处理依赖于使用的升级策略。

## PyMongo
pymongo – 用于 MongoDB 的 Python 驱动程序  
GitHub：[https://github.com/mongodb/mongo-python-driver](https://github.com/mongodb/mongo-python-driver)  
官方文档：[https://pymongo.readthedocs.io/en/stable/api/pymongo/index.html](https://pymongo.readthedocs.io/en/stable/api/pymongo/index.html)  

安装PyMongo  

```sh
$ pip3 install pymongo
```

pymongo.**version**    
PyMongo 的当前版本。  

在MongoDB中可以被执行的最基本的查询类型是 [find_one()](http://api.mongodb.com/python/current/api/pymongo/collection.html#pymongo.collection.Collection.find_one)。这个方法返回一个匹配查询的单一的文档 (或者 `None` 如果没有文档被匹配)。这很有用当你知道那里仅有一个匹配文档，或者仅对第一个匹配有兴趣。  

**子模块：**  

* collection – 集合级操作  

### collection – 集合级操作  
Mongo 的集合级实用程序。  

*class* pymongo.collection.**Collection(**_database, name, create=False, \*\*kwargs_**)**  
获取/创建 一个 Mongo 集合。  

*在版本 4.0 中发生变化：* 删除了 reindex, map_reduce, inline_map_reduce, parallel_scan, initialize_unordered_bulk_op, initialize_ordered_bulk_op, group, count, insert, save, update, remove, find_and_modify, 以及 ensure_index 方法。参阅 [PyMongo 4 迁移指南](https://pymongo.readthedocs.io/en/stable/migrate-to-pymongo4.html#pymongo4-migration-guide)。  

**count_documents(**_filter: Mapping[str, Any], session: Optional[ClientSession] = None, comment: Optional[Any] = None, \*\*kwargs: Any_**)** → int  
计算此集合中的文档数。  

**注意：** 快速计算集合中的文档总数请参阅 [estimated_document_count()](https://pymongo.readthedocs.io/en/stable/api/pymongo/collection.html#pymongo.collection.Collection.estimated_document_count)。  

事务中支持 [count_documents()](https://pymongo.readthedocs.io/en/stable/api/pymongo/collection.html#pymongo.collection.Collection.count_documents) 方法。  

**参数：**  
* _filter_ (必需的): 一个查询文档，用于选择要在集合中计数的文档。 可以是一个空文档来统计所有文档。  

*在版本 3.7 中新增。*  

查询 collection 集合中的文档总数。  

```python
collection.count_documents({})
```

**find_one(**_filter=None, \*args, \*\*kwargs_**)**  
从数据库获取一个单一的文档。  

**insert_many(**_documents: Iterable[Union[MutableMapping[str, Any], RawBSONDocument]], ordered: bool = True, bypass_document_validation: bool = False, session: Optional[ClientSession] = None, comment: Optional[Any] = None_**)** → pymongo.results.InsertManyResult  
Insert an iterable of documents.  

**insert_one(**_document: Union[MutableMapping[str, Any], RawBSONDocument], bypass_document_validation: bool = False, session: Optional[ClientSession] = None, comment: Optional[Any] = None_**)** → pymongo.results.InsertOneResult  
插入一个单一的文档。  

**update_one(**_filter: Mapping[str, Any], update: Union[Mapping[str, Any], Sequence[Mapping[str, Any]]], upsert: bool = False, bypass_document_validation: bool = False, collation: Optional[Union[Mapping[str, Any], Collation]] = None, array_filters: Optional[Sequence[Mapping[str, Any]]] = None, hint: Optional[Union[str, Sequence[Tuple[str, Union[int, str, Mapping[str, Any]]]]]] = None, session: Optional[ClientSession] = None, let: Optional[Mapping[str, Any]] = None, comment: Optional[Any] = None_**)** → pymongo.results.UpdateResult  
更新一个与过滤器匹配的单个文档。  

```python
collection.update_one({'name': 'Mike'}, {'$set': student})
```

**参数：**  
* *filter:* 与要更新的文档匹配的查询。  
* *update:* 要应用的修改，*update* 参数必须是 $ 开头的操作符。  

**返回值：**  
一个 [UpdateResult](https://pymongo.readthedocs.io/en/stable/api/pymongo/results.html#pymongo.results.UpdateResult) 的实例。  

### PyMySQL
GitHub：[https://github.com/PyMySQL/PyMySQL](https://github.com/PyMySQL/PyMySQL)  
官方文档：[https://pymysql.readthedocs.io/en/latest/](https://pymysql.readthedocs.io/en/latest/)  

安装PyMySQL  

```sh
$ pip3 install pymysql
```

## pyquery
GitHub：[https://github.com/gawel/pyquery](https://github.com/gawel/pyquery)  
官方文档：[https://pyquery.readthedocs.io/en/latest/](https://pyquery.readthedocs.io/en/latest/)  

**安装pyquery**  

```sh
$ pip3 install pyquery
```

```python
from pyquery import PyQuery as pq
```

pyquery.PyQuery 实际上引用的是 pyquery.pyquery.PyQuery。    

```sh
➜  site-packages git:(master) tree pyquery
pyquery
├── cssselectpatch.py
├── __init__.py
├── openers.py
├── __pycache__
│   ├── cssselectpatch.cpython-39.pyc
│   ├── __init__.cpython-39.pyc
│   ├── openers.cpython-39.pyc
│   ├── pyquery.cpython-39.pyc
│   └── text.cpython-39.pyc
├── pyquery.py
└── text.py

1 directory, 10 files
➜  site-packages git:(master) cat pyquery/__init__.py |grep -v ^# |grep -v ^$
from .pyquery import PyQuery  # NOQA
➜  site-packages git:(master) cat pyquery/pyquery.py |grep -A 2 'class PyQuery'
class PyQuery(list):
    """The main class
    """
➜  site-packages git:(master) 
```

通过上面的输出可以看到，pyquery 包下的 \_\_init\_\_.py 文件只有一行代码行，其内容是从 pyquery 包的 pyquery.py 模块中导入 PyQuery 类。  

```python
>>> import pyquery
>>> pyquery.PyQuery == pyquery.pyquery.PyQuery
True
>>>
```

### 使用伪类  
**:gt()**  
匹配索引超过给定索引的所有元素（**索引是从 0 开始的**）：  

```python
>>> from pyquery import PyQuery
>>> d = PyQuery('<div><h1 class="first"/><h1 class="last"/></div>')
>>> d('h1:gt(0)')
[<h1.last>]
>>>
```

### pyquery – PyQuery 完整 API
*class* pyquery.pyquery.**PyQuery(**_\*args, \*\*kwargs_)  
主类  

获取属性  

```python
>>> html = '''<a href="https://www.baidu.com">百度</a>'''
>>> doc = pq(html)
>>> type(doc)   
<class 'pyquery.pyquery.PyQuery'>
>>> doc.attr('href')
'https://www.baidu.com'
>>> doc.attr['href'] 
'https://www.baidu.com'
>>> doc.attr.href
'https://www.baidu.com'
>>>
```

**items(**_selector=None_**)**  
遍历元素。返回由 PyQuery 对象构成的生成器：  

```python
>>> d = PyQuery('<div><span>foo</span><span>bar</span></div>')
>>> [i.text() for i in d.items('span')]
['foo', 'bar']
>>> [i.text() for i in d('span').items()]
['foo', 'bar']
>>> list(d.items('span')) == list(d('span').items())  
True
>>> for i in d.items('span'):
...     print(type(i))
... 
<class 'pyquery.pyquery.PyQuery'>
<class 'pyquery.pyquery.PyQuery'>
>>> type(d.items('span'))
<class 'generator'>
>>>
```

**text(**_value=<NoDefault>, \*\*kwargs_)  
获取或设置子节点的文本形式。  

获取文本值：  

```python
>>> doc = PyQuery('<div><span>toto</span><span>tata</span></div>')
>>> print(doc.text())
tototata
>>> doc = PyQuery('''<div><span>toto</span> 
...               <span>tata</span></div>''')
>>> print(doc.text())
toto tata
```
<br>  

### pyspider
官方文档：[http://docs.pyspider.org/en/latest/](http://docs.pyspider.org/en/latest/)  
GitHub：[https://github.com/binux/pyspider](https://github.com/binux/pyspider)  
官方教程：[http://docs.pyspider.org/en/latest/tutorial/](http://docs.pyspider.org/en/latest/tutorial/)  

pyspider需要用到PhantomJS，所以在安装pyspider前，需要先安装好PhantomJS。  
pyspider还依赖于pycurl、WsgiDAV以及其它第三方Python库，且不支持最新版的WsgiDAV 3.0.0，需要安装2.4.1版本的WsgiDAV（因为3.0.0版本的WsgiDAV改变了一些选项的名称，而pyspider中引用的依旧是老版本中的选项名称）。    

pycurl PyPI：[https://pypi.org/project/pycurl/](https://pypi.org/project/pycurl/)  
pycurl 下载地址：[https://pypi.org/project/pycurl/#files](https://pypi.org/project/pycurl/#files)  

pycurl支持的Python版本：  
Python2： 2.7  
Python3： 3.4-3.6  

**Windows平台**  
Windows平台建议直接到 [https://pypi.org/project/pycurl/#files](https://pypi.org/project/pycurl/#files) 下载Wheel文件安装（如 pycurl-7.43.0.2-cp36-cp36m-win_amd64.whl）。  

```
C:\Users\Administrator\Downloads>pip3 install pycurl-7.43.0.2-cp36-cp36m-win_amd64.whl
```

如果此处直接使用 `pip3 install pycurl` 编译安装pycurl，通常会出现类似下面的报错信息：

```
Command "python setup.py egg_info" failed with error code 10 in C:\Users\YWH\AppData\Local\Temp\pip-install-v7jh2bj2\pycurl\
```

安装WsgiDAV 2.4.1和pyspider

```
C:\Users\Administrator\Downloads>pip3 install wsgidav==2.4.1
C:\Users\Administrator\Downloads>pip3 install pyspider
```

运行pyspider

```
C:\Users\Administrator\Downloads>pyspider all
```

**Linux平台安装pyspider**  
Ubuntu 18.04.1 LTS  

安装PhantomJS  

```sh
# apt install libfontconfig1
# wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2
# tar jxvf phantomjs-2.1.1-linux-x86_64.tar.bz2
# cp phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/bin
```

安装pip3

```sh
# apt install python3-pip
```

安装编译pycurl需要的包  
libcurl4-openssl-dev包提供/usr/bin/curl-config文件  
libssl-dev包提供/usr/include/openssl/ssl.h文件

```sh
# apt install libcurl4-openssl-dev
# apt install libssl-dev
```

安装pycurl

```sh
# pip3 install pycurl
```

安装WsgiDAV 2.4.1  

```sh
# pip3 install wsgidav==2.4.1
```

如果不指定版本，会安装最新版的WsgiDAV 3.0.0，如果安装最新版的WsgiDAV，启动pyspider会报下面的错误：

```
ValueError: Invalid configuration:
  - Deprecated option 'domaincontroller': use 'http_authenticator.domain_controller' instead.
```

这是因为3.0.0版的WsgiDAV重命名了之前版本中的某些选项名，而pyspider中引用的仍旧是之前的选项名。

安装pyspider

```sh
# pip3 install pyspider
```

运行pyspider

```sh
# pyspider all
```

**CentOS Linux release 7.6.1810 (Core)**  
**安装pycurl**  
1. 安装libcurl-devel  

```sh
# yum install libcurl-devel  
```

libcurl-devel包提供/usr/bin/curl-config文件，若不安装此包，安装pycurl时会出现下面的错误提示：

```
FileNotFoundError: [Errno 2] No such file or directory: 'curl-config': 'curl-config'
```

2. 指定编译pycurl时所使用的SSL后端

```sh
export PYCURL_SSL_LIBRARY=nss
```

若不指定编译pycurl时所使用的SSL后端，则安装pycurl时会出现下面的错误提示：

```
__main__.ConfigurationError: Curl is configured to use SSL, but we have not been able to determine w
hich SSL backend it is using. Please see PycURL documentation for how to specify the SSL backend manuall
y.
```

3. 安装pycurl

```sh
# pip3 install pycurl
```

**安装2.4.1版本的WsgiDAV**  

```sh
# pip3 install wsgidav==2.4.1
```

**安装pyspider**

```sh
# pip3 install pyspider
```

**启动pyspider**

```sh
# pyspider all
```

**注意：**  
如果为pycurl指定了错误的SSL后端（`export PYCURL_SSL_LIBRARY=openssl`），则在运行pyspider时，会出现下面的错误提示：

```py
ImportError: pycurl: libcurl link-time ssl backend (nss) is different from compile-time ssl backend (ope
nssl)
```

**macOS平台安装pyspider**  
安装pycurl  

```sh
export PYCURL_SSL_LIBRARY=openssl
export LDFLAGS="-L/usr/local/opt/openssl/lib”
export CPPFLAGS="-I/usr/local/opt/openssl/include"
python3.6 -m pip install pycurl
```

安装WsgiDAV 2.4.1  

```sh
python3.6 -m pip install wsgidav==2.4.1
```

安装pyspider，之后启动pyspider  

```sh
python3.6 -m pip install pyspider
pyspider
```

通过Homebrew安装openssl时，在安装完成之后会有一个类似下面的提示：

```
For compilers to find openssl you may need to set:
  export LDFLAGS="-L/usr/local/opt/openssl/lib"
  export CPPFLAGS="-I/usr/local/opt/openssl/include”
```

### redis-py
GitHub：[https://github.com/andymccurdy/redis-py](https://github.com/andymccurdy/redis-py)  
官方文档：[https://redis-py.readthedocs.io/en/latest/](https://redis-py.readthedocs.io/en/latest/)  

安装redis-py  

```sh
$ pip3 install redis
```

## Requests
GitHub地址：[https://github.com/psf/requests](https://github.com/psf/requests)  
Pypi地址：[https://pypi.org/project/requests/](https://pypi.org/project/requests/)  
官方文档：[https://requests.readthedocs.io/en/latest/](https://requests.readthedocs.io/en/latest/)  

**安装requests**  

```sh
$ pip3 install requests
```

### 快速上手
#### 定制请求头
如果你想为请求添加 HTTP 头部，只要简单地传递一个 `dict` 给 `headers` 参数就可以了。

```python
>>> url = 'https://api.github.com/some/endpoint'
>>> headers = {'user-agent': 'my-app/0.0.1'}
>>> r = requests.get(url, headers=headers)
>>>
```

#### 重定向与历史
默认情况下，Requests 将对除 HEAD 之外的所有动作执行位置重定向。

我们可以使用 Response 对象的 `history` 属性来跟踪重定向。

**Response.history** 列表包含为完成请求而创建的 **Response** 对象。 该列表按从最早到最近的响应排序。

例如，GitHub 将所有 HTTP 请求重定向到 HTTPS：

```python
>>> r = requests.get('http://github.com/')
>>> r.url
'https://github.com/'
>>> r.status_code
200
>>> r.history
[<Response [301]>]
>>> r.history[0].url
'http://github.com/'
>>> r.history[0].headers['Location']
'https://github.com/'
>>> 
```

如果您使用 GET、OPTIONS、POST、PUT、PATCH 或 DELETE，您可以使用 `allow_redirects` 参数禁用重定向处理：

```python
>>> r = requests.get('http://github.com/', allow_redirects=False)
>>> r.status_code
301
>>> r.history
[]
>>> r.url
'http://github.com/'
>>> 
```

### 高级用法
#### 代理
##### SOCKS
版本 2.10.0 中新增。

除了基本的 HTTP 代理，Requests 也支持使用 SOCKS 协议的代理。这是一个可选的特性，在使用以前它要求已安装额外的第三方库。

这个特性的相关依赖你可以通过 `pip` 获取：

```sh
$ pip install requests[socks]
```

一旦你安装好那些依赖，使用一个 SOCKS 代理和使用一个 HTTP 代理一样简单：

```python
proxies = {
    'http': 'socks5://user:pass@host:port',
    'https': 'socks5://user:pass@host:port'
}
```

使用 `socks5` 方案会导致 DNS 解析发生在客户端，而不是在代理服务器上。这和 curl 是一致的，curl 使用协议方案来决定是在客户端还是在代理上做 DNS 解析。如果你想在代理服务器上做域名解析，使用 `socks5h` 作为协议方案。

### API 参考
### 开发者接口
这部分文档涵盖了 Requests 的所有接口。 对于 Requests 依赖于外部库的部分，我们在此处记录最重要的部分并提供指向权威文档的链接。  

#### 主要接口
Requests 的所有功能都可以通过这 7 种方法访问。 它们都返回 **Response** 对象的一个实例。  

requests.**get(**_url, params=None, \*\*kwargs_**)**  
发送一个 GET 请求。  

**参数：**  
* **url** – 新请求对象的 URL。  
* **params** – (可选的) Dictionary, list of tuples or bytes to send in the query string for the **Request**.  
* **\*\*kwargs** – `request` 接受的可选参数。  

**Returns：** **Response** 对象  
**返回类型：** [requests.Response](https://requests.readthedocs.io/en/stable/api/#requests.Response)  

#### 异常
*exception* requests.**ConnectionError(**_\*args, \*\*kwargs_**)**  
发生一个连接错误。  

#### Lower-Level Classes
*class* requests.**Response**  
**Response** 对象，其中包含服务器对一个 HTTP 请求的响应。  

*property* **content**  
响应的内容，以字节为单位。  
适用于下载二进制文件，如图片等。  

**headers**  
不区分大小写的响应头字典。 例如，`headers['content-encoding']` 将返回 `'Content-Encoding'` 响应头的值。  

**history**  
来自请求历史的**响应**对象列表。 任何重定向响应都将在这里结束。 该列表按从最早到最近的请求排序。  

```python
>>> headers = {                                                                                                                            
...            'cookie': '_S_DPR=1; _S_IPAD=0; MONITOR_WEB_ID=7115666978783053319; tt_webid=7115666978783053319; _S_WIN_WH=1030_610; ttwid=1%7CU2NhjByOr-FVpLkJZJzTqU0Dras7Mzm7WEVeZqPnc-s%7C1658052873%7C876ce7aaf73ab38bc2e1139e7f6fc87669f5f686dfcea4e4177a88a88b286265',
...            'referer': 'https://so.toutiao.com/search?dvpf=pc&source=input&keyword=%E8%A1%97%E6%8B%8D&page_num=0&pd=synthesis',
...            'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/102.0.5005.136 Safari/537.36',}
>>> r = requests.get("https://so.toutiao.com/search/jump?url=http%3A%2F%2Fwww.toutiao.com%2Fa6979943668211974670%2F%3Fchannel%3D%26source%3Dsearch_tab&aid=undefined&jtoken=e5cb68446a79ba5d6b844e3a2da048e75aa9087eab6f16081202cdc7da59130f5243a8404145a59e05411cf028cb417134c55ec200e5a2581d14943c74341e1e", headers=headers)
>>> r.url       
'https://www.toutiao.com/article/6979943668211974670/?channel=&source=search_tab'
>>> r.history
[<Response [302]>, <Response [301]>, <Response [301]>]
>>> r.history[0].url
'https://so.toutiao.com/search/jump?url=http%3A%2F%2Fwww.toutiao.com%2Fa6979943668211974670%2F%3Fchannel%3D%26source%3Dsearch_tab&aid=undefined&jtoken=e5cb68446a79ba5d6b844e3a2da048e75aa9087eab6f16081202cdc7da59130f5243a8404145a59e05411cf028cb417134c55ec200e5a2581d14943c74341e1e'
>>> r.history[0].headers['Location']
'http://www.toutiao.com/a6979943668211974670/?channel=&source=search_tab'
>>> r.history[1].url
'http://www.toutiao.com/a6979943668211974670/?channel=&source=search_tab'
>>> r.history[1].headers['Location']
'https://www.toutiao.com/a6979943668211974670/?channel=&source=search_tab'
>>> r.history[2].url
'https://www.toutiao.com/a6979943668211974670/?channel=&source=search_tab'
>>> r.history[2].headers['Location']
'https://www.toutiao.com/article/6979943668211974670/?channel=&source=search_tab'
>>>
```

**json(**_\*\*kwargs_**)**  
返回响应的 json 编码的内容，如果有的话。  

**参数：** **\*\*kwargs** – `json.loads` 接受的可选参数。  
**Raises：** **requests.exceptions.JSONDecodeError** – 如果响应正文不包含有效的 json。  

**status_code**  
响应的 HTTP 状态的整数代码，例如 404 或 200。  

*property* **text**  
响应的内容，以 unicode 表示。  

如果 Response.encoding 是 None, 将使用 `charset_normalizer` 或 `chardet` 猜测编码。  

响应内容的编码仅根据 HTTP 头信息确定，严格遵循 RFC 2616。 如果您可以利用非 HTTP 的知识更好地猜测编码，则您应在访问此属性之前适当地设置 `r.encoding`。    

**url**  
Final URL location of Response.

```python
>>> r.url == r.history[len(r.history) - 1].headers['Location']
True
>>>
```

r.history 有为空列表的情况（如当 allow_redirects=False时，访问一个会重定向的网址就会出现 r.history 为空列表），而 r.url 不会出现空串的情况。  

requests.Response 实际上指向的是 requests.models.Response 。  

```python
>>> import requests
>>> requests.Response == requests.models.Response
True
>>>
```

```sh
➜  requests git:(master) tree -L 1
.
├── adapters.py
├── api.py
├── auth.py
├── certs.py
├── compat.py
├── cookies.py
├── exceptions.py
├── help.py
├── hooks.py
├── __init__.py
├── _internal_utils.py
├── models.py
├── packages.py
├── __pycache__
├── sessions.py
├── status_codes.py
├── structures.py
├── utils.py
└── __version__.py

1 directory, 18 files
➜  requests git:(master) cat __init__.py |grep Response
from .models import Request, Response, PreparedRequest
➜  requests git:(master) cat models.py |grep -A 2 'class Response'
class Response(object):
    """The :class:`Response <Response>` object, which contains a
    server's response to an HTTP request.
➜  requests git:(master) 
```  

<br>  

## SciPy 
官方网站：[https://scipy.org](https://scipy.org)  

SciPy 是一个基于 Python 的用于数学，科学以及工程学的开源软件生态系统。特别地，这些是一些核心包：  
* **NumPy** 基于N维数组的包  
* **SciPy 库** 用于科学计算的基础库  
* **Matplotlib** 全面的 2-D 绘图库  
* **IPython** 增强的交互式控制台  
* **SymPy** 符号数学  
* **pandas** 数据结构与分析  

### Scrapy
官方网站：[https://scrapy.org](https://scrapy.org)  
官方文档：[https://docs.scrapy.org/en/latest/](https://docs.scrapy.org/en/latest/)  
PyPI：[https://pypi.org/project/Scrapy](https://pypi.org/project/Scrapy/)  
GitHub：[https://github.com/scrapy/scrapy](https://github.com/scrapy/scrapy)  
中文文档：[http://scrapy-chs.readthedocs.io](http://scrapy-chs.readthedocs.io)  

**Windows平台**  
1. 安装好Visual Studio Community 2017（需要安装编译器及Windows SDK组件）；
2. 通过 `pip3 install scrapy` 命令安装。

**Linux及macOS平台**  

```sh
$ pip3 install scrapy
```

#### scrapy命令用法
用法：

```
  scrapy <command> [options] [args]
```

可用命令：

```
  runspider     运行一个自包含的蜘蛛 (不创建项目)
```

关于一个命令的更详细信息请使用 "scrapy <command> -h" 查看

##### scrapy crawl
用法  

```
  scrapy crawl [options] <spider>
```

运行一个蜘蛛

选项  

```
-a NAME=VALUE           设置蜘蛛参数 (可以重复)
```

##### scrapy runspider
用法  

```
  scrapy runspider [options] <spider_file>
```

选项    

```
--output=FILE, -o FILE  转储爬取的元素到 FILE 中 (标准输出使用 - )
```

设置一个新的Scrapy项目  

```
scrapy startproject tutorial
```

### Scrapy-Redis
GitHub：[https://github.com/rmax/scrapy-redis](https://github.com/rmax/scrapy-redis)  
PyPI：[https://pypi.org/project/scrapy-redis](https://pypi.org/project/scrapy-redis)  
官方文档：[https://scrapy-redis.readthedocs.io/en/stable/](https://scrapy-redis.readthedocs.io/en/stable/)  
**安装Scrapy-Redis**  

```sh
pip3 install scrapy-redis
```

### Scrapy-Splash
GitHub：[https://github.com/scrapy-plugins/scrapy-splash](https://github.com/scrapy-plugins/scrapy-splash)  
PyPI：[https://pypi.org/project/scrapy-splash](https://pypi.org/project/scrapy-splash/)  
使用说明：[https://github.com/scrapy-plugins/scrapy-splash#configuration](https://github.com/scrapy-plugins/scrapy-splash#configuration)  
Splash官方文档：[https://splash.readthedocs.io/en/stable/](https://splash.readthedocs.io/en/stable/)  

**安装Splash**  
建议直接通过Docker安装并启动。

```sh
docker run --name splash -p 8050:8050 scrapinghub/splash
```

或者以后台运行的方式启动容器

```sh
docker run --name splash -d -p 8050:8050 scrapinghub/splash
```

Splash 官方 Docker 镜像 scrapinghub/splash 仅支持 AMD64 平台，不支持 ARM64 平台。 

**安装Scrapy-Splash**  

```sh
pip3 install scrapy-splash
```

### Scrapyd
GitHub：[https://github.com/scrapy/scrapyd](https://github.com/scrapy/scrapyd)  
PyPI：[https://pypi.org/project/scrapyd](https://pypi.org/project/scrapyd)  
官方文档：[https://scrapyd.readthedocs.io/en/stable/](https://scrapyd.readthedocs.io/en/stable/)  

**安装Scrapyd**  

```sh
pip3 install scrapyd
```

**配置Scrapyd**  
配置文件  
Scrapyd 在下列位置搜索配置文件，并按顺序分析它们，最上面的优先级最高：

* `/etc/scrapyd/scrapyd.conf` (Unix)  
* `c:\scrapyd\scrapyd.conf` (Windows)  
* `/etc/scrapyd/conf.d/*` (按字母顺序，Unix)  
* `scrapyd.conf`  
* `~/.scrapyd.conf` (用户Home目录)  

配置文件支持下面的选项 (默认值参见示例配置)。

**示例配置文件**  
这是一个带所有默认值的示例配置文件：

```
[scrapyd]
eggs_dir    = eggs
logs_dir    = logs
items_dir   =
jobs_to_keep = 5
dbs_dir     = dbs
max_proc    = 0
max_proc_per_cpu = 4
finished_to_keep = 100
poll_interval = 5.0
bind_address = 127.0.0.1
http_port   = 6800
debug       = off
runner      = scrapyd.runner
application = scrapyd.app.application
launcher    = scrapyd.launcher.Launcher
webroot     = scrapyd.website.Root

[services]
schedule.json     = scrapyd.webservice.Schedule
cancel.json       = scrapyd.webservice.Cancel
addversion.json   = scrapyd.webservice.AddVersion
listprojects.json = scrapyd.webservice.ListProjects
listversions.json = scrapyd.webservice.ListVersions
listspiders.json  = scrapyd.webservice.ListSpiders
delproject.json   = scrapyd.webservice.DeleteProject
delversion.json   = scrapyd.webservice.DeleteVersion
listjobs.json     = scrapyd.webservice.ListJobs
daemonstatus.json = scrapyd.webservice.DaemonStatus
```

CentOS 7配置Scrapyd  

```sh
# mkdir /etc/scrapyd
# cp /usr/local/lib/python3.6/site-packages/scrapyd/default_scrapyd.conf /etc/scrapyd/scrapyd.conf
# vim /etc/scrapyd/scrapyd.conf
```

修改 `/etc/scrapyd/scrapyd.conf` 文件，将 `max_proc_per_cpu` 和 `bind_address` 的值修改为如下即可：

```
max_proc_per_cpu = 10
bind_address = 0.0.0.0
```

配置访问认证  

1. 安装nginx

```sh
# yum install nginx
```

2. 修改 `/etc/nginx/nginx.conf` 文件，在 `http` 块下面添加一个 `server` 块，内容如下：

```
    server {
        listen 6801;
        location / {
            proxy_pass    http://127.0.0.1:6800/;
            auth_basic    "Restricted";
            auth_basic_user_file    /etc/nginx/conf.d/.htpasswd;
        }
    }
```

3. 为Scrapyd创建一个名为admin的认证用户，并将 `.htpasswd` 文件放在 `/etc/nginx/conf.d` 目录下；

```sh
# cd /etc/nginx/conf.d
# htpasswd -c .htpasswd admin
```

4. 允许Nginx绑定到6801端口

```sh
# semanage port -a -t http_port_t -p tcp 6801
```

5. 允许Nginx连接到网络端口6800

```sh
# semanage port -a -t http_port_t -p tcp 6800
```

6. 启动nginx

```sh
# systemctl start nginx
```

### Scrapyd API
GitHub：[https://github.com/djm/python-scrapyd-api](https://github.com/djm/python-scrapyd-api)  
PyPI：[https://pypi.org/project/python-scrapyd-api](https://pypi.org/project/python-scrapyd-api)  
官方文档：[http://python-scrapyd-api.readthedocs.io/en/latest/usage.html](https://python-scrapyd-api.readthedocs.io/en/latest/usage.html)  

**安装Scrapyd API**  

```sh
pip3 install python-scrapyd-api
```

### Scrapyd-Client
GitHub：[https://github.com/scrapy/scrapyd-client](https://github.com/scrapy/scrapyd-client)  
PyPI：[https://pypi.org/project/scrapyd-client](https://pypi.org/project/scrapyd-client)  
使用说明：[https://github.com/scrapy/scrapyd-client#scrapyd-deploy](https://github.com/scrapy/scrapyd-client#scrapyd-deploy)  

**安装Scrapyd-Client**  

```sh
pip3 install scrapyd-client
```

### Scrapyrt
GitHub：[https://github.com/scrapinghub/scrapyrt](https://github.com/scrapinghub/scrapyrt)  
PyPI：[https://pypi.org/project/scrapyrt](https://pypi.org/project/scrapyrt/)  
官方文档：[https://scrapyrt.readthedocs.io/en/latest/](https://scrapyrt.readthedocs.io/en/latest/)  

**安装Scrapyrt**  

```sh
pip3 install scrapyrt
```

### Selenium
官方网站：[https://www.seleniumhq.org](https://www.seleniumhq.org)  
GitHub地址：[https://github.com/SeleniumHQ/selenium/tree/master/py](https://github.com/SeleniumHQ/selenium/tree/master/py)  
PyPI：[https://pypi.org/project/selenium/](https://pypi.org/project/selenium/)  
官方文档：[https://selenium-python.readthedocs.io](https://selenium-python.readthedocs.io)  
中文文档：[https://selenium-python-zh.readthedocs.io/en/latest/](https://selenium-python-zh.readthedocs.io/en/latest/)  

**安装selenium**  

```sh
$ pip3 install selenium  
```

### tesserocr
tesserocr 是 Python 的一个 OCR 识别库，但其实它是对 tesseract 做的一层 Python API 封装，所以它的核心是 tesseract。因此，在安装 tesserocr 之前，我们需要先安装 tesseract。

tesserocr GitHub：[https://github.com/sirfz/tesserocr](https://github.com/sirfz/tesserocr)  
tesserocr PyPI：[https://pypi.org/project/tesserocr/](#https://pypi.org/project/tesserocr/)  
tesseract 下载地址：[https://digi.bib.uni-mannheim.de/tesseract/](https://digi.bib.uni-mannheim.de/tesseract/)  
tesseract GitHub：[https://github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)  
tesseract 语言包：[https://github.com/tesseract-ocr/tessdata](https://github.com/tesseract-ocr/tessdata)  
tesseract 文档：[https://github.com/tesseract-ocr/tesseract/wiki/Documentation](https://github.com/tesseract-ocr/tesseract/wiki/Documentation)  

**Windows平台**  
安装tesseract  

1. 到 [https://digi.bib.uni-mannheim.de/tesseract/](https://digi.bib.uni-mannheim.de/tesseract/) 页面下载 tesseract-ocr-w64-setup-v4.0.0.20181030.exe 文件；
2. 双击下载的 tesseract-ocr-w64-setup-v4.0.0.20181030.exe 文件，在安装的过程中可以勾选“Additional language data (download)”选项来安装 OCR 识别支持的语言包，这样 OCR 便可以识别多国语言。
3. 安装完成后需要把tesseract安装目录下的tessdata目录复制到Python的安装目录下，否则调用时会出现类似下面的错误提示：

```python
RuntimeError: Failed to init API, possibly an invalid tessdata path: d:\program files\python37\/tessdata/
```

安装tesserocr  
通过pip安装  
从 [simonflueckiger/tesserocr-windows_build/releases](https://github.com/simonflueckiger/tesserocr-windows_build/releases) 下载对应你的Windows平台和Python版本的 wheel 文件，并通过下面的方式安装：

```
> pip install <package_name>.whl
```

tesserocr 的安装方法请参考：[tesserocr 的PyPI主页](https://pypi.org/project/tesserocr/)

**Linux平台**  
CentOS和Red Hat  
安装tesseract  

```sh
# yum install tesseract -y
```

列出支持的语言列表  

```sh
$ tesseract --list-langs  
List of available languages (1):
```

如果想要支持多国语言，还需要安装语言包，官方叫作 tessdata。

```sh
$ git clone https://github.com/tesseract-ocr/tessdata.git
# mv tessdata/* /usr/share/tesseract/tessdata/
```

再次查看tesseract支持的语言列表

```sh
$ tesseract --list-langs
List of available languages (129):
```

安装tesserocr  
安装必要的依赖包  

```sh
# yum install python36-devel leptonica-devel tesseract-devel
```

安装tesserocr  

```sh
$ pip3 install tesserocr
```

**macOS平台**  
系统环境：  
macOS High Sierra (10.13.6)  
Python 3.7.2  
Python 2.7.10  

通过Homebrew安装tesseract  

```sh
$ brew install tesseract
$ brew install tesseract-lang
```

默认安装的是tesseract的最新版，版本是4.0.0。

安装tesserocr  
通过pip3安装tesserocr  

```sh
$ pip3 install tesserocr
```

安装tesseract 4.0.0后，在Python 3.7.2中导入tesserocr模块时会出现如下错误（Python 2.7.10中可以正常导入）：

```python
>>> import tesserocr
!strcmp(locale, "C"):Error:Assert failed:in file baseapi.cpp, line 209
[1]    5249 illegal hardware instruction  python3
```

解决办法一  
导入tesserocr前，将LC_ALL的值设为'C'。

```python
>>> import locale
>>> locale.setlocale(locale.LC_ALL,'C')
'C'
>>> import tesserocr
```

解决办法二  
安装tesseract 3.05.02  

1. 从 [https://raw.githubusercontent.com/Homebrew/homebrew-core/5df6eb919506a097b2efb1df34a16e3a147c8731/Formula/tesseract.rb](https://raw.githubusercontent.com/Homebrew/homebrew-core/5df6eb919506a097b2efb1df34a16e3a147c8731/Formula/tesseract.rb) 下载 tesseract.rb 文件，之后修改 tesseract.rb 文件，将文件中第65行的 “needs :cxx11” 删掉，之后保存，如果不修改 tesseract.rb 文件，安装时会报如下错误：

```
Error: tesseract: "cxx11" is not a recognized standard
```

2. 切换到刚才下载的 tesseract.rb 文件所在的目录，执行如下命令：

```sh
$ brew install tesseract.rb --with-all-languages
$ pip3 install tesserocr
$ pip3 install pillow
```

### Tornado
GitHub：[https://github.com/tornadoweb/tornado](https://github.com/tornadoweb/tornado)  
官方文档：[http://www.tornadoweb.org/en/stable/](http://www.tornadoweb.org/en/stable/)  

安装Tornado

```sh
$ pip3 install tornado
```

## tushare
Tushare官方网站：[https://tushare.pro](https://tushare.pro)  
Tushare官方文档：[http://tushare.org](http://tushare.org)  

### 安装tushare  
tushare依赖于lxml、requests

```sh
$ pip3 install --user lxml requests tushare
```

### 初始化pro接口
**导入tushare**

```python
import tushare as ts
```

**设置token**

```python
ts.set_token('your token here')
```

以上方法只需要在第一次或者token失效后调用，完成调取tushare数据凭证的设置，正常情况下不需要重复设置。也可以忽略此步骤，直接用pro_api('your token')完成初始化

**初始化pro接口**

```python
pro = ts.pro_api()
```

如果上一步骤ts.set_token('your token')无效或不想保存token到本地，也可以在初始化接口里直接设置token:

```python
pro = ts.pro_api('your token')
```

### 利润表
接口：income  
权限：用户需要至少800积分才可以调取  

income 接口可以查询股票的净利润

**输入参数**  

名称         |类型  |必选  |描述
------------|------|------|-----
ts_code     |str   |Y     |TS股票代码  
start_date  |str   |N     |公告开始日期  
end_date    |str   |N     |公告结束日期  
period      |str   |N     |报告期(每个季度最后一天的日期，比如20171231表示年报)  

**输出参数**  

名称             |类型    |默认显示  |描述
-----------------|-------|---------|-----
ts_code          |str    |Y        |TS代码  
ann_date         |str    |Y        |公告日期  
end_date         |str    |Y        |报告期  
n_income_attr_p  |float  |Y        |净利润(不含少数股东损益)  
update_flag      |str    |N        |更新标识，0未修改1更正过  

n_income_attr_p 对应的就是同花顺财务报表中的净利润  

获取三一重工2016 ~ 2019年度的年报中的净利润数据  

```python
>>> df = pro.income(ts_code='600031.SH', start_date='20160101', end_date='20200531', fields='ts_code, ann_date, end_date, n_income_attr_p, update_flag')
>>> df_year = df[df['end_date'].isin(['20161231', '20171231', '20181231', '20191231'])]
>>> df_year_dup = df_year.drop_duplicates(subset=['end_date'])  # subset 参数表示仅考虑 end_date 列
>>> df_year_dup
      ts_code  ann_date  end_date  n_income_attr_p update_flag
1   600031.SH  20200424  20191231     1.120666e+10           1
9   600031.SH  20190401  20181231     6.116288e+09           1
13  600031.SH  20180417  20171231     2.092253e+09           1
17  600031.SH  20170428  20161231     2.034570e+08           0
>>>
```

### 财务指标数据
#### 资产负债表
接口：balancesheet  
权限：每分钟最多访问200次  

**输出参数**  

名称                        |类型    |默认显示  |描述  
----------------------------|-------|----------|----
ts_code                     |str    |Y         |TS股票代码  
ann_date                    |str    |Y         |公告日期  
end_date                    |str    |Y         |报告期  
total_cur_assets            |float  |Y         |流动资产合计  
goodwill                    |str    |Y         |商誉  
total_nca                   |float  |Y         |非流动资产合计  
total_assets                |float  |Y         |资产总计  
total_liab                  |float  |Y         |负债合计  
total_hldr_eqy_exc_min_int  |float  |Y         |股东权益合计（不含少数股东权益）  
update_flag                 |str    |N         |更新标识  

total_assets 对应同花顺中的“资产合计”。  
total_hldr_eqy_exc_min_int 对应的即是同花顺中的“净资产”概念。  
资产负债率 = 负债合计/资产合计 * 100%  

#### 财务指标数据
接口： fina_indicator  
权限： 用户需要至少800积分才可以调取，每分钟最多可访问该接口200次  

fina_indicator 接口可以查询股票的ROE  
fina_indicator 不包括“业绩预告”  

**输入参数**  

名称         |类型  |必选  |描述
------------|------|------|-----
ts_code     |str   |Y     |TS股票代码,e.g. 600001.SH/000001.SZ  
start_date  |str   |N     |报告期开始日期  
end_date    |str   |N     |报告期结束日期  

**输出参数**

名称               |类型  |默认显示  |描述
-------------------|------|---------|-------
ts_code            |str   |Y        |TS代码  
ann_date           |str   |Y        |公告日期  
end_date           |str   |Y        |报告期  
extra_item         |float |Y        |非经常性损益  
profit_dedt        |float |Y        |扣除非经常性损益后的净利润  
netprofit_margin   |float |Y        |销售净利率  
grossprofit_margin |float |Y        |销售毛利率  
profit_to_gr       |float |Y        |净利润/营业总收入  
roe                |float |Y        |净资产收益率  
netprofit_yoy      |float |Y        |归属母公司股东的净利润同比增长率(%)  
update_flag        |str   |N        |更新标识  

净利润（同花顺中的净利润） = 非经常性损益（extra_item） + 扣除非经常性损益后的净利润（profit_dedt）  
netprofit_yoy 对应的是同花顺财务板块中的净利润同比增幅；  
netprofit_margin 和 profit_to_gr 对应的都是净利率；  

**常见用法**  
1.根据股票代码获取单个股票的历史交易数据  

```python
>>> import tushare as ts
>>> ts.get_hist_data('600568')
```

2.设定历史数据的时间

```python
>>> import tushare as ts
>>> ts.get_hist_data('600568', start='2019-12-18', end='2020-01-19')
```

## wand
安装 wand 
pip install wand  

**将 PDF 文档转换为图片：** 
1.安装 [ImageMagick](https://imagemagick.org/archive/binaries/ImageMagick-7.1.2-7-Q16-HDRI-x64-dll.exe)；【ImageMagick 依赖于 Ghostscript，如果电脑上没有，也需要安装。】 
2.找到 ImageMagick 的安装目录（如：`D:\Program Files\ImageMagick`），把该目录下的 magick.exe 复制一份，并重命名为 convert.exe（同一目录）。【ImageMagick 7.x 默认把“传统”的 convert.exe、magick.exe 等命令行工具都改成了 magick.exe 一个入口，而 Wand 0.6.x 目前只认旧名称 convert.exe。】 
3.安装 wand，`pip install wand`；
4.Python 代码如下： 

```py
>>> from wand.image import Image
>>> with Image(filename='照相机封面成长档案.pdf', resolution=96) as img:
...     img.compression_quality = 95
...     img.save(filename='照相机封面成长档案_%d.jpg')  # 自动按页编号
...
>>>
```

resolution 的值最好不要超过200，否则 CPU 使用率可能会比较高，速度也较慢。 

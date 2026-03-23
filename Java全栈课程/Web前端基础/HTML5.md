# HTML5

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# Web前端简介

## 为什么要学习Web前端

目前软件的形式分两种：一种是C/S架构，另一种是B/S架构

* C/S架构（Client/Server，客户端/服务器模式）
* B/S架构（Browser/Server，浏览器/服务器模式）

那么，要想在浏览器中展示数据，必然涉及到Web前端的知识。因此，Web前端也成为目前软件工程师必须要掌握的基本技能！

## Web前端需要学习那些知识

一个网站由多个网页组成，每个网页又由HTML、CSS、JavaScript组成

* HTML ：结构， 决定网页的结构和内容(“骨架”)
* CSS ：表现(样式) ， 设定网页的表现样式(“皮肤”)
* JavaScript ：行为， 实现交互(“肌肉【有肌肉才能动】”)

开发一个网页，就如同修建一个房子。先把房子的结构建好（HTML），例如房子有几层高、每层有几间房间。房子建好之后给房子装修（CSS），例如给窗户安装窗帘、往地板铺设漂亮的瓷砖。装修完毕之后，当夜幕降临的时候，我们要开灯（JavaScript），这样屋子就能够看得见了。

## 常见浏览器介绍

以下是世界主流浏览器及其使用的内核（渲染引擎 + JavaScript 引擎）的详细列表

### 主流浏览器内核

| **浏览器名称** | **内核（渲染引擎）** | **JavaScript 引擎** | **内核简写** |
| :---: | :---: | :---: | :---: |
| **Google Chrome** | Blink | V8 | Blink/V8 |
| **Microsoft Edge** | Blink | V8 | Blink/V8 |
| **Mozilla Firefox** | Gecko | SpiderMonkey | Gecko |
| **Safari (Apple)** | WebKit | JavaScriptCore | WebKit/JSC |
| **Opera** | Blink | V8 | Blink/V8 |

**内核（渲染引擎）**：<font style="color:rgb(64, 64, 64);">解析 HTML/CSS，渲染页面视觉内容</font>

<font style="color:rgb(64, 64, 64);"></font>

**JavaScript引擎**：<font style="color:rgb(64, 64, 64);">解析和执行 JavaScript 代码逻辑</font>

### **内核简写说明**

1. **Blink**
   * 由 Google 主导开发，Chromium 项目核心。
2. **Gecko**
   * Mozilla 开发的独立内核，支持现代 Web 标准。
3. **WebKit**
   * Apple 主导的开源引擎，Safari 的默认内核。

### 市场份额参考（2023年）

1. **Blink 系**：Chrome + Edge + Opera ≈ **85%+**
2. **Gecko (Firefox)**：≈ **3-5%**
3. **WebKit (Safari)**：≈ **8-10%**（主要来自 iOS/macOS 用户）

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

## 互联网三大基石

互联网的三大基石通常被认为是 **TCP/IP**、**HTTP** 和 **HTML**

### TCP/IP

#### TCP/IP模型

![1693659586415-bde85e4f-288e-4e09-b001-83d3ae01ba40.png](./img/0Rzt0YwAiB5uq6ck/1693659586415-bde85e4f-288e-4e09-b001-83d3ae01ba40-368359.png)

**<font style="color:rgb(15, 17, 21);">TCP/IP模型是一个四层的实用网络通信架构：</font>**

1. **<font style="color:rgb(15, 17, 21);">网络接口层：</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">负责在本地网络中通过物理信号（如网线、Wi-Fi）传输数据帧。</font>
2. **<font style="color:rgb(15, 17, 21);">网络层：</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">核心协议是IP，负责给数据包写上发送和接收的IP地址，并进行路由选择，让它能穿越整个网络找到目标。</font>
3. **<font style="color:rgb(15, 17, 21);">传输层：</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">核心协议是TCP和UDP，负责端到端的通信控制。</font>**<font style="color:rgb(15, 17, 21);">TCP</font>**<font style="color:rgb(15, 17, 21);">像“可靠快递”，保证数据不丢不乱；</font>**<font style="color:rgb(15, 17, 21);">UDP</font>**<font style="color:rgb(15, 17, 21);">像“快速邮筒”，只管发送不求可靠。</font>
4. **<font style="color:rgb(15, 17, 21);">应用层：</font>**<font style="color:rgb(15, 17, 21);"> 包含了所有面向用户的具体协议，如HTTP（网页）、SMTP（邮件）、DNS（域名解析）等。</font>

#### <font style="color:rgb(15, 17, 21);">TCP/IP 协议族</font>

**<font style="color:rgb(15, 17, 21);">TCP/IP模型</font>**<font style="color:rgb(15, 17, 21);"> 就像一栋建筑的</font>**<font style="color:rgb(15, 17, 21);">建筑设计图纸</font>**<font style="color:rgb(15, 17, 21);">。</font>

**<font style="color:rgb(15, 17, 21);">TCP/IP协议族</font>**<font style="color:rgb(15, 17, 21);"> 则是按照这张图纸</font>**<font style="color:rgb(15, 17, 21);">施工时用到的具体材料和规范</font>**<font style="color:rgb(15, 17, 21);">。</font>

<font style="color:rgb(15, 17, 21);">模型中的每一层，都由协议族中的具体协议来“实现”：</font>

* **<font style="color:rgb(15, 17, 21);">应用层</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">←→</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">HTTP</font>**<font style="color:rgb(15, 17, 21);">（网页）、</font>**<font style="color:rgb(15, 17, 21);">FTP</font>**<font style="color:rgb(15, 17, 21);">（文件传输）、</font>**<font style="color:rgb(15, 17, 21);">DNS</font>**<font style="color:rgb(15, 17, 21);">（域名解析）、</font>**<font style="color:rgb(15, 17, 21);">SMTP</font>**<font style="color:rgb(15, 17, 21);">（邮件）等。</font>
* **<font style="color:rgb(15, 17, 21);">传输层</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">←→</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">TCP</font>**<font style="color:rgb(15, 17, 21);">（可靠传输）、</font>**<font style="color:rgb(15, 17, 21);">UDP</font>**<font style="color:rgb(15, 17, 21);">（高效传输）等。</font>
* **<font style="color:rgb(15, 17, 21);">网络层</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">←→</font><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">IP</font>**<font style="color:rgb(15, 17, 21);">（寻址和路由）、</font>**<font style="color:rgb(15, 17, 21);">ICMP</font>**<font style="color:rgb(15, 17, 21);">（错误控制，如ping）等。</font>
* **<font style="color:rgb(15, 17, 21);">网络接口层</font>**<font style="color:rgb(15, 17, 21);"> ←→ </font>**<font style="color:rgb(15, 17, 21);">以太网</font>**<font style="color:rgb(15, 17, 21);">、</font>**<font style="color:rgb(15, 17, 21);">Wi-Fi</font>**<font style="color:rgb(15, 17, 21);"> 等底层技术。</font>

### HTTP

<font style="color:rgb(64, 64, 64);">定义客户端（浏览器）与服务器之间的通信规则，用于传输网页、图片等资源。</font>

### HTML

<font style="color:rgb(64, 64, 64);">定义网页的结构和内容，是浏览器渲染页面的基础。</font>

### **三大基石的协作流程**

1. **TCP/IP**：建立设备间的物理连接（如你的电脑 → 服务器）。
2. **HTTP**：浏览器通过 HTTP 请求服务器上的 HTML 文件。
3. **HTML**：服务器返回 HTML，浏览器解析并渲染页面。

![1746519289488-a6766da1-9e55-4550-82ac-c911bbe6182f.png](./img/0Rzt0YwAiB5uq6ck/1746519289488-a6766da1-9e55-4550-82ac-c911bbe6182f-795166.png)

 

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# HTML发展史

## HTML的简介

HTML(Hyper Text Markup Language)中文译为“超文本标记语言”，主要是通过HTML标记对网页中的文本、图片、声音等内容进行描述。

HTML不是一种编程语言，而是一种标记语言，它提供了许多标记，如段落标记、标题标记、超链接标记、图片标记等，网页中需要定义什么内容，就用相应的HTML标记描述即可。

HTML之所以称为超文本标记语言，不仅是因为他通过标记描述网页内容，同时也由于文本中包含了所谓的“超级链接”点。通过超链接将网站与网页以及各种网页元素链接起来，构成了丰富多彩的Web页面。

## HTML语言的开发和标准化

HTML 语言的开发和标准化主要由以下三个核心组织负责，它们各自在不同阶段推动 HTML 的发展：

### W3C（万维网联盟，World Wide Web Consortium）

* **成立时间**：1994 年
* **创始人**：蒂姆·伯纳斯-李（Tim Berners-Lee，HTML 发明者）
* **角色**：  主导 HTML 标准的制定与发布（如 HTML4、XHTML 1.0）。  推动 Web 技术标准化（CSS、XML 等）。
* **争议**：因 XHTML 2.0 过于严格且脱离开发者需求，导致部分成员退出并成立 **WHATWG**。

### WHATWG（Web 超文本应用技术工作组，Web Hypertext Application Technology Working Group）

* **成立时间**：2004 年
* **成立背景**：由 Apple、Mozilla、Opera 等浏览器厂商因反对 W3C 的 XHTML 2.0 方向而组建。
* **贡献**：提出 **HTML5** 草案（成为现代 Web 标准的基础）。

### IETF（互联网工程任务组，Internet Engineering Task Force）

* **早期角色**：在 HTML 1.0~2.0 阶段参与标准化（如 RFC 1866）。
* **现状**：后续将 HTML 标准制定权移交 W3C，专注底层协议（如 HTTP、TCP/IP）。

### 总结

* **主导者**：W3C（早期） + WHATWG（现代）。
* **协作模式**：WHATWG 负责技术迭代，W3C 负责官方认证。
* **开发者影响**：浏览器厂商和社区反馈直接推动 HTML 功能的演进

## HTML发展历程

* HTML1.0
  * 超文本标记语言(第一版) 在1993年6月发为互联网工程工作小组(IETF)工作草案发布(并非标准)
* HTML2.0
  * 1995年11月作为RFC 1866发布，在RFC2854于2000年6月发布之后被宣布已经过时。
* HTML3.2
  * 1996年1月14日，W3C推荐标准。
* HTML4.0
  * 1997年12月18日，W3C推荐标准。
* HTML4.01
  * 1999年12月24日，W3C推荐标准。
* XHTML1.0
  * 发布于2000年1月26日，是W3C推荐标准，后经过修订于2002年8月1日重新发布。
* XHTML1.1
  * 于2001年5月31日发布。
* HTML5.0
  * 2014年10月28日，万维网联盟宣布，经过接近8年的努力，标准规范终于制定完成。

## XHTML和HTML的区别

* **<font style="color:rgb(64, 64, 64);">HTML</font>**<font style="color:rgb(64, 64, 64);">（超文本标记语言）：网页内容的“通用语言”，语法宽松（如标签可省略闭合），兼容性强，是互联网页面的基础。</font>
* **<font style="color:rgb(64, 64, 64);">XHTML</font>**<font style="color:rgb(64, 64, 64);">（可扩展超文本标记语言）：HTML 的严格 XML 版，语法必须严谨（如标签必须闭合、属性加引号），追求标准化，但已逐渐被 HTML5 取代。</font>

<font style="color:rgb(64, 64, 64);"></font>

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# HTML的开发工具

## HTML文件扩展名

HTML文件的扩展名`html`或`htm`。但通常是`html`。

## HTML文件的开发

创建`xx.html`文件，使用任何一个文本编辑器打开即可开发，例如记事本。

## HTML文件的运行

直接使用浏览器打开`xx.html`文件即可渲染。

## 当下较为流行的HTML IDE

在国内的Web前端开发中，开发者常用的HTML集成开发环境（IDE）和编辑器主要包括以下工具，每个工具的特点和适用场景如下：

### Visual Studio Code (VS Code)

* **特点**：
  * **轻量级**、免费开源，由微软开发，插件生态丰富。
  * 内置对HTML、CSS、JavaScript的智能提示（IntelliSense）和调试支持。
  * 支持Emmet快速编写HTML标签，集成终端和Git。
* **适用场景**：
  * 个人开发者、团队协作，适合中小型到大型项目。
  * 插件扩展（如 **Live Server**、**Prettier**）可增强HTML开发体验。

### WebStorm

* **特点**：
  * JetBrains旗下的**专业前端IDE**，功能强大但付费（学生可免费）。
  * 深度支持HTML/CSS/JavaScript框架（Vue、React等），智能重构和代码分析。
  * 内置调试工具、版本控制（Git）和终端。
* **适用场景**：
  * 企业级复杂项目，需要高代码质量和工程化支持。
* **提示**：
  * WebStorm 的功能实际上是 IntelliJ IDEA 的子集。

### HBuilder / HBuilderX

* **特点**：
  * 国产IDE（DCloud开发），**专注中文开发者**，内置浏览器内核预览。
  * 对HTML5+、Vue、UniApp等有深度优化，适合跨平台开发。
  * 提供云打包和真机调试功能。
* **适用场景**：
  * 国内移动端开发（尤其微信小程序、混合App）。

### **总结推荐**

| **工具** | **推荐指数** | **适合人群** |
| --- | --- | --- |
| VS Code | ⭐⭐⭐⭐⭐ | 所有前端开发者（首选） |
| WebStorm | ⭐⭐⭐⭐ | 专业团队/复杂项目 |
| HBuilderX | ⭐⭐⭐⭐ | 国内小程序/UniApp开发者 |

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

## VS Code开发HTML

### 开发步骤

第一步：在任意位置创建一个文件夹，例如`code`，用于存放HTML文件。

第二步：打开VS Code。

第三步：在VS Code中 File 菜单，`Open Folder...`打开第一步中创建的目录。

第四步：新建`html`文件，并编写代码。

### VS Code部分快捷键

1. 复制一行：alt + shift + 向下键
2. 删除一行：shift + delete
3. 编辑窗口最大化：ctrl + b
4. 窗口切换：alt + 左方向/右方向
5. 格式化：alt + shift + f（不需要了，因为安装了插件之后，ctrl + s 组合之后，会自动格式化。）
6. 多行编辑：按 alt 键，然后鼠标点击多个位置可实现多行编辑。
7. 设置字体：左下角齿轮-setting-输入font-输入数字设置字体大小
8. 直接将html文件用浏览器打开：安装 open in browser 插件，然后在html编辑窗口右键，Open In Default Browser。如果打不开，需要将windows上的xx.html文件的默认打开方式设置为默认的浏览器。
9. 也可以安装一个插件 open with live server，这样可以让 HTML 文件放到 web 服务器中，然后通过浏览器访问 web 服务器来访问这个 html 页面。这种方式更加接近生产环境。
10. 创建html文件后，直接输入一个感叹号`!`，直接生成HTML文件的基本结构。
11. 快速注释：ctrl + /
12. 在 JS 代码中多行注释：shift + alt + a
13. VS Code 支持自动保存：点击**文件**菜单，然后点击**自动保存**

### 强烈建议安装的 vscode 插件

\`ctrl+\`\`组合键，打开控制面板（dos 命令窗口）。

然后直接将以下命令全部执行一遍，安装插件：

```shell
code --install-extension formulahendry.auto-rename-tag
code --install-extension formulahendry.auto-close-tag
code --install-extension christian-kohler.path-intellisense
code --install-extension pranaygp.vscode-css-peek
code --install-extension ecmel.vscode-html-css
code --install-extension rangav.vscode-thunder-client
code --install-extension dsznajder.es7-react-js-snippets
code --install-extension Vue.volar
code --install-extension pmneo.tsimporter
code --install-extension bradlc.vscode-tailwindcss
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension EditorConfig.EditorConfig
code --install-extension PKief.material-icon-theme
code --install-extension vscode-icons-team.vscode-icons
code --install-extension kisstkondoros.vscode-gutter-preview
code --install-extension ritwickdey.liveserver
code --install-extension eamodio.gitlens
code --install-extension usernamehw.errorlens
code --install-extension streetsidesoftware.code-spell-checker
```

安装完之后需要简单设置一下：`ctrl + ,`打开设置。然后在 vscode 界面上看右上角

![1761638904984-1018bbe1-e7df-42b5-b9cf-a4e1adef00dc.png](./img/0Rzt0YwAiB5uq6ck/1761638904984-1018bbe1-e7df-42b5-b9cf-a4e1adef00dc-216243.png)

打开一个配置文件：

![1761638927721-4eac68da-18ce-42ee-b1b2-10aa25178da7.png](./img/0Rzt0YwAiB5uq6ck/1761638927721-4eac68da-18ce-42ee-b1b2-10aa25178da7-766317.png)

然后将以下配置全部覆盖到这个文件上：

```json
{
  "workbench.iconTheme": "vscode-icons",
  "editor.fontSize": 22,

  // 保存时自动格式化
  "editor.formatOnSave": true,

  // 保存时自动修复
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },

  // 默认格式化工具选择 Prettier
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "files.autoSaveDelay": 1000,

  // 括号对着色
  "editor.bracketPairColorization.enabled": true,

  // 缩进参考线
  "editor.guides.bracketPairs": true,

  "git.decorations.enabled": false,
  "files.autoSave": "afterDelay"
}

```

### 建议安装简体中文包

1. 搜索简体中文的插件，并安装
2. 如果安装后，没有切换到简体中文环境，按照下面步骤操作：\
   a. 在 VSCode 中按下 Ctrl+Shift+P 打开命令面板。\
   b. 输入并执行命令：Configure Display Language\
   c. 选择简体中文

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# 第一个HTML程序

HTML 的学习可以参考官方文档：[**MDN Web Docs**](https://developer.mozilla.org/zh-CN/)

**MDN是由Mozilla维护的，集权威标准、详尽教程和实用参考于一体的Web开发文档库。**

**MDN为全球开发者提供了免费、开源、且紧跟官方标准的Web技术权威指南。**

**MDN是Web开发领域最值得信赖的官方文档和学习平台。**

**MDN是一个由开发者社区与专家共同构建的，内容严谨且始终更新的Web技术知识库。**

***

***

创建`index.html`文件，并编写如下代码：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>我的第一个HTML页面</title>
</head>
<body>
    <p>body元素的内容会显示在浏览器中。</p>
    <p>title元素的内容会显示在浏览器的标题栏中。</p>
</body>
</html>
```

## <head>标签

用于定义文档的头部，是所有头部元素的容器。

<head> 中的元素可以引用脚本、指示浏览器在哪里找到样式表。文档的头部描述了文档的各种属性和信息。绝大多数文档头部包含的数据都不会真正作为内容显示给用户。

在`<head>`标签中可以出现的子标签：<title>、<meta>、<link>、<script>、<style>等。

应该把 <head> 标签放在文档的开始处，紧跟在 <html> 后面，并处于 <body> 标签之前。

## <title>标签

```html
<head>
    <meta charset="UTF-8">
    <title>我的第一个HTML页面</title>
</head>
```

1. 定义文档的标题。
2. 显示在浏览器窗口的标题栏上。
3. 一个好的`title`有利于SEO优化。（SEO优化是通过优化网站内容和结构，提升其在搜索引擎中的自然排名，从而获取更多免费流量的技术手段。）

## <meta>标签

1. <meta>标签属于元信息标签，用来向浏览器或搜索引擎描述页面，比如文档的描述和关键字，只能放在`<head>`标签中。

2. 用<meta>标签告诉浏览器采用哪一种字符集打开当前页面

```html
<meta charset="UTF-8"/>
```

3. 用<meta>标签告诉搜索引擎你的网页的关键字是什么

```html
<meta name="keywords" content="关键字1,关键字2,关键字3......">
```

以前的SEO优化比较关注`keywords`，因为一个好的`keywords`可以影响搜索引擎的收录以及网站排名，现在已经不是这样了。

Google 官方声明：自 2009 年起，Google 完全忽略 keywords 元标签（因其易被滥用，如堆砌无关关键词）

因此现代做SEO优化的一般都会忽略`keywords`。

4. 用<meta>标签告诉搜索引擎你的网页的主要内容是什么

```html
<meta name="description" content="网页内容的简短描述">
```

对于现代的网站来说，SEO优化`description`不会提升排名，但优化它能提高点击率。

## <body>标签

body 元素定义文档的主体，所有用户可直接看到的元素都在这里。

### background属性

使用该属性设置背景图像

```html
<body background="img/bg.jpg">
    <!--别的标签-->
</body>
```

### bgcolor属性

使用该属性设置背景颜色

```html
<body bgcolor="yellow">
    <!--别的标签-->
</body>
```

## <!-- 注释 -->

注释用于在源代码中插入注释，注释不会显示在浏览器中。

```html
<body>
    <!--这是一段注释，注释不会在浏览器中显示-->
    <p>这是一段普通的段落。</p>
</body>
```

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# HTML基础标签

## 标题标签

<h1> 到 <h6> 标签可定义标题。

<h1> 定义最大的标题，<h6> 定义最小的标题。

```html
<body>
    <h1>This is heading 1</h1>
    <h2>This is heading 2</h2>
    <h3>This is heading 3</h3>
    <h4>This is heading 4</h4>
    <h5>This is heading 5</h5>
    <h6>This is heading 6</h6>
</body>
```

`h`标签都有一个`align`属性，用来设置标题字的对齐方式，`align`属性的值有以下4个：

| **属性值** | **说明** |
| --- | --- |
| left | 左对齐 |
| right | 右对齐 |
| center | 居中对齐 |
| justify | 两端对齐（需要多行文本才能看出效果） |

## 段落标签

`<p>`将一段文字设置为一个独立的段落。独占行。

```html
<body>
  <p>我是段落1</p>
  <p>我是段落2</p>
</body>
```

`<p>`标签也有`align`属性，块元素通用。

## 格式标签

### <b>标签

粗体字

```html
<body>
    <p>这是普通文本<b>这是粗体文本</b>这是普通文本</p>
</body>
```

### <del>标签

删除字

```html
<body>
    <del>这是以一段被删除的文本</del>
    <p>也可<del>嵌套</del>使用</p>
</body>
```

### <ins>标签

用于表示文档中新增或插入的内容

```html
<h1>商品价格更新</h1>
<p>
  原价：<del datetime="2024-05-20" cite="changelog.html#v2">$100</del>  
  现价：<ins datetime="2024-05-20" cite="changelog.html#v2">$80</ins>
  <span class="revision-note">（2024年5月20日促销调整）</span>
</p>
```

### <em>标签

用它包裹的内容是告诉浏览器要强调的内容，用em包裹的这段文字用斜体来显示

```html
<body>
    <p>我是一个<em>好人</em></p>
</body>
```

### <i>标签

斜体字，效果和`<em>`一样，不过`<i>`标签对于浏览器来说没有强调的含义。

```html
<body>
    <em>我想强调此处的文字</em>
    <i>虽然也是斜体字，但这里是i标签</i>
</body>
```

### <pre>标签

保留源码的格式到最终的浏览器上。

```html
<body>
  <pre>
    for(int i = 0; i < 10; i++){
      System.out.println("i = " + i);
    }
  </pre>
</body>
```

### <strong>标签

和`<em>`标签一样，用于强调文本，但它强调的程度更高一些。以粗体形式显示。和`<b>`标签的区别是：`<b>`标签对于浏览器来说没有强调的意思。

```html
<body>
    <p>我是一个 <strong>好人</strong></p>
</body>
```

### <small>标签

<small> 标签 是 HTML 中的一个语义化标签，用于表示小号字体文本，通常用于免责声明、注释、版权信息、法律条款等次要内容。

```html
<p>这是一个普通段落，<small>这是小号字体的附属信息</small>。</p>

<footer>
    <small>© 2024 公司名称。保留所有权利。</small>
</footer>
```

### <u>标签

下划线

```html
<body>
    <u>我自带下划线</u>
</body>
```

### <sup>和<sub>标签

<sup> 标签：定义上标文本。

<sub> 标签：定义下标文本。

```html
<body>
    <!--(a-b)²=a²-2ab+b²-->
    (a-b)<sup>2</sup>=a<sup>2</sup>-2ab+b<sup>2</sup>
    下标测试<sub>这是下标</sub>
</body>
```

### <abbr>标签

```html
<abbr title="中华人民共和国">中国</abbr> 的首都是北京。
```

<abbr> 标签用于表示缩写或缩略语，并通过 title 属性提供完整解释，帮助用户（尤其是屏幕阅读器和搜索引擎）理解缩写含义。

## <img>标签

向网页中嵌入图片。

```html
<body>
    <img src="img/cat.jpg" alt="图片加载失败" title="小猫咪" width="200px">
</body>
```

它的属性包括：

1. `src`：设置图片路径，可以是绝对路径，也可以是相对路径。
2. `alt`：设置图片加载失败后显示的信息。
3. `title`：设置鼠标悬停时显示的信息。
4. `width`：设置图片宽度，单位可以是px像素，也可以是百分比（相对于父容器的百分比）。只设置宽度时，高度会等比例缩放。
5. `height`：设置图片高度，单位可以是px像素，也可以是百分比。只设置高度时，宽度会等比例缩放。

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

## <a>标签

`<a>`标签可以定义超链接，超链接非常重要，用户通过点击超链接可以向服务器发送`GET`请求。最终达到页面跳转的效果。

### href属性

`href`属性是最核心的属性，是`hot reference`的缩写，翻译为`热引用`。

`href`属性用来设置浏览器向服务器发送的请求路径，多数是`URL`的形式。例如：

```html
<a href="http://www.baidu.com">百度一下</a>
```

超链接的默认样式通常是：鼠标移动到超链接上会变成小手、超链接下面会有一条横线。

### 初识URL

#### 什么是URL

URL（Uniform Resource Locator）被称为统一资源定位符，通过URL可以定位到网络当中的某个资源。例如`http://www.baidu.com`就是一个URL。

#### URL的组成部分

URL的组成部分通常包括：协议 + IP地址 + PORT端口号 + 资源路径

例如：`http://192.168.137.100:80/index.html`

`http://` ： 表示浏览器和服务器之间通信时采用的是`http`协议。（HTTP协议是超文本传输协议，W3C提前制定好的一种数据传送格式，只有提前知道数据的传送格式，才能更好的解析数据。）

`192.168.137.100` ： IP地址，这是浏览器要连接的远程主机的地址。

`80` ： 这是远程主机上一个软件的端口号。也就是`web服务器软件`的端口。

`index.html` ： 这是`web服务器软件`中的一个具体的资源路径。

#### 域名解析

`www.baidu.com`被称为域名。一个好的域名更容易被用户记住。

当我们发送`http://www.baidu.com`请求时，网络中的<code>**域名解析器**</code>会将域名解析为`http://110.242.69.21:80/index.html`。

实际上，在浏览器上输入以上两个地址都可以访问到百度。（提示：具体的百度服务器的IP地址可以通过ping命令查看：`ping www.baidu.com`）

### target属性

用来设置页面跳转后的显示位置。通常是以下5个值中的一个：

1. `_blank`：新窗口中显示
2. `_self`：当前窗口中显示（默认的）
3. `_top`：在当前窗口对应的顶级窗口中显示
4. `_parent`：在当前窗口对应的父窗口中显示
5. `具体的iframe名字`：在指定的窗体中显示

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

### iframe（内联框架）

`iframe`：内联框架（Inline Frame）。主要用途是在当前网页中创建一个内嵌的浏览器窗口，用于加载并显示另一个独立的网页。

典型应用场景：

1. 第三方内容嵌入：
   1. 视频（YouTube/Vimeo 的播放器）。
   2. 地图（Google Maps 的嵌入代码）。
   3. 社交媒体插件（Twitter 推文、Facebook 点赞按钮）。
2. 沙盒隔离：
   1. 运行不信任的代码（如用户提交的 HTML 预览）。
   2. 安全支付网关（如 PayPal 的支付按钮）。
3. 传统系统集成：
   1. 在现代化页面中嵌入旧系统模块（避免直接改造遗留代码）。

iframe标签的属性：

| **属性** | **作用** | **示例值** |
| --- | --- | --- |
| `src` | 指定内嵌页面的 URL（必填） | `src="https://example.com"` |
| `width` | 设置 iframe 的宽度（像素或百分比） | `width="600"` 或 `width="100%"` |
| `height` | 设置 iframe 的高度（像素或百分比） | `height="400"` |
| `name` | 为 iframe 命名，供超链接（`<a target="name">`）或脚本调用 | `name="myFrame"` |
| `title` | 提供无障碍访问的标题（屏幕阅读器使用） | `title="嵌入式地图"` |

### name属性

使用`name`属性可以在当前网页中设置锚点``。然后使用`href="#锚点名字"`跳转到锚点处。

### 图片超链接

超链接不一定是文字，图片也行。

```html
<a href="http://www.baidu.com">
  <img src="baidu_logo.jpg">
</a>
```

## <br>和<hr>标签

### <br>标签

换行标签，属于自闭和标签，应该这样写`<br>`，不能这样写`<br></br>`。

```html
<body>
    <p>
        春眠不觉晓，<br>
        处处闻啼鸟。<br>
        夜来风雨声，<br>
        花落知多少。<br>
    </p>
</body>
```

### <hr>标签

画一条水平线。

```html
<body>
    <p>我是一个段落</p>
    <hr align="center" size="3px" width="90%" color="red">
    <p>我又是一个段落</p>
</body>
```

1. size属性用来指定高度。
2. width属性指定宽度。
3. align指定对齐方式。
4. color指定颜色。

## <span>标签

```html
<body>
    <span>这是span标签</span>
    这不是span标签
</body>
```

1. 单纯只针对内容来说，加span标签和未加span标签两者并没差异。但加了它后写样式时选择器更方便选取。
2. <span>标签不是单独占一行，对于不是独占一行的元素，我们称之为行内元素。

## <div>标签

`div`是HTML中的图层（或者叫做盒子），主要应用与页面布局，后面学习`CSS`时就可以看到div的布局效果了。

```html
<body>
  <div>我是div1
    <div>我是div2
      <div>我是div3</div>
    </div>
  </div>
</body>
```

<div>标签单独占一行，对于独占一行的元素，我们称之为块元素。

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

## 列表

### 无序列表

```html
<body>
    <h1>国家列表:</h1>
    <ul type="disc">
        <li>中国
          <ul type="circle">
            <li>北京</li>
            <li>上海</li>
            <li>天津</li>
          </ul>
        </li>
        <li>美国</li>
        <li>日本</li>
        <li>俄罗斯</li>
    </ul>
</body>
```

改变项目符号，在ul上加type属性，值有以下4个可选择：

1. type="disc" 默认黑色圆点
2. type="circle" 空心圆点
3. type="square" 方块
4. type="none" 取消项目符号

### 有序列表

```html
<body>
    <h1>2025年手机销售排名:</h1>
    <ol>
        <li>三星</li>
        <li>苹果</li>
        <li>华为</li>
        <li>小米</li>
    </ol>
</body>
```

也有`type`属性，可选值包括：

1. type="A"
2. type="a"
3. type="I"
4. type="i"
5. type="1"

## <base>标签

<base> 标签用于为页面上的所有相对URL指定一个基准URL。这个标签必须放在文档的<head>部分，并且一个文档中只能有一个<base>标签。

```html
<head>
  <base href="https://www.example.com/images/">
</head>
<body>
  <!-- 实际会加载 https://www.example.com/images/pic.jpg -->
  <img src="pic.jpg">
  
  <!-- 实际会跳转到 https://www.example.com/images/page.html -->
  <a href="page.html">链接</a>
</body>
```

## <progress>进度条标签

HTML5 中的 <progress> 标签用于在网页中显示任务的进度条，例如文件上传、下载或任务完成度。以下是它的基本用法：

```html
<progress value="当前值" max="最大值"></progress>
```

* ‌value‌：当前进度值（数值，必填属性）。
* ‌max‌：总进度值（数值，可选，默认值为 1）。

使用示例：

1. 确定型进度条

```html
<!-- 显示 50% 进度 -->
<progress value="50" max="100"></progress>
```

2. 不确定型进度条（未知完成时间，无需设置 value）

```html
<!-- 动态滚动效果（表示进行中） -->
<progress max="100"></progress>
```

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# 播放音频视频标签

在 HTML5 中，用于播放音频和视频的标签主要有以下两个：

## `<audio>` 标签（音频播放）

**作用**：嵌入音频文件（如 MP3、WAV、OGG）。\
**基本属性**：

* `src`：音频文件路径（也可用 `<source>` 子标签替代）。
* `controls`：显示播放控件（播放/暂停、音量等）。
* `autoplay`：加载后自动播放（浏览器可能限制）。
* `loop`：循环播放。
* `muted`：静音。
* `preload`：预加载（`auto|metadata|none`）。

**示例**：

```html
<audio controls src="music.mp3">
  您的浏览器不支持音频播放，请升级浏览器。
</audio>
```

或使用多格式兼容（不同浏览器支持不同格式）：

```html
<audio controls>
  <source src="music.mp3" type="audio/mpeg">
  <source src="music.ogg" type="audio/ogg">
  您的浏览器不支持音频播放。
</audio>
```

## `<video>` 标签（视频播放）

**作用**：嵌入视频文件（如 MP4、WebM、OGG）。\
**基本属性**：

* `src`：视频文件路径（也可用 `<source>` 子标签）。
* `controls`：显示播放控件。
* `autoplay`：自动播放（通常需结合 `muted` 才能生效）。
* `loop`：循环播放。
* `muted`：静音。
* `poster`：视频封面图（未播放时显示）。
* `width`/`height`：设置显示尺寸。
* `preload`：预加载策略。

**示例**：

```html
<video controls width="600" poster="cover.jpg">
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  您的浏览器不支持视频播放。
</video>
```

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# HTML 实体字符

HTML 实体字符（HTML Entities）是用于在 HTML 文档中表示特殊字符的代码。

## 实体字符的格式

以 `&` 开头，以 `;` 结尾

## 常见的HTML实体字符

### 必须转义的字符

| **字符** | **实体名称** | **描述** |
| --- | --- | --- |
| **<font style="color:#DF2A3F;"><</font>** | <code>**<font style="color:#DF2A3F;">&lt;</font>**</code> | **<font style="color:#DF2A3F;">小于号</font>** |
| **<font style="color:#DF2A3F;">></font>** | <code>**<font style="color:#DF2A3F;">&gt;</font>**</code> | **<font style="color:#DF2A3F;">大于号</font>** |
| & | `&amp;` | 和号 |
| " | `&quot;` | 双引号 |
| ' | `&apos;` | 单引号 |

### 常用符号

| **字符** | **实体名称** | **描述** |
| --- | --- | --- |
| <font style="color:#DF2A3F;">©</font> | <code><font style="color:#DF2A3F;">&copy;</font></code> | <font style="color:#DF2A3F;">版权符号</font> |
| <font style="color:#DF2A3F;">®</font> | <code><font style="color:#DF2A3F;">&reg;</font></code> | <font style="color:#DF2A3F;">注册商标</font> |
| ™ | `&trade;` | 商标符号 |
| € | `&euro;` | 欧元符号 |
| £ | `&pound;` | 英镑符号 |
| <font style="color:#DF2A3F;">¥</font> | <code><font style="color:#DF2A3F;">&yen;</font></code> | <font style="color:#DF2A3F;">日元/人民币符号</font> |
| § | `&sect;` | 章节符号 |
| ¶ | `&para;` | 段落符号 |
| • | `&bull;` | 项目符号 |
| … | `&hellip;` | 省略号 |
| — | `&mdash;` | 长破折号 |
| – | `&ndash;` | 短破折号 |

### 空格相关

| **实体名称** | **描述** |
| --- | --- |
| <code>**<font style="color:#DF2A3F;">&nbsp;</font>**</code> | **<font style="color:#DF2A3F;">不换行空格</font>** |
| `&ensp;` | 半角空格 |
| `&emsp;` | 全角空格 |

### 数学符号

| **字符** | **实体名称** | **描述** |
| --- | --- | --- |
| × | `&times;` | 乘号 |
| ÷ | `&divide;` | 除号 |
| ± | `&plusmn;` | 加减号 |
| ≠ | `&ne;` | 不等于 |
| ≤ | `&le;` | 小于等于 |
| ≥ | `&ge;` | 大于等于 |
| ∞ | `&infin;` | 无穷大 |

### 箭头符号

| **字符** | **实体名称** |
| --- | --- |
| ← | `&larr;` |
| → | `&rarr;` |
| ↑ | `&uarr;` |
| ↓ | `&darr;` |
| ↔ | `&harr;` |

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# HTML表格

## 怎么实现一个表格

1. 表格用来组织数据的。
2. `<table>`标签定义表格。
3. `tr`标签定义表格的行。(table row)
4. `td`标签定义表格的单元格。(table data)

```html
<body>
    <table>
        <tr>
            <td>第1行-第1列</td>
            <td>第1行-第2列</td>
            <td>第1行-第3列</td>
        </tr>
        <tr>
            <td>第2行-第1列</td>
            <td>第2行-第2列</td>
            <td>第2行-第3列</td>
        </tr>
        <tr>
            <td>第3行-第1列</td>
            <td>第3行-第2列</td>
            <td>第3行-第3列</td>
        </tr>
    </table>
</body>
```

## <table>标签的属性

常用属性包括：

* `border`：指定表格边框的宽度（以像素为单位）。例如：border="1"。
* `cellpadding`：指定单元格内容与单元格边框之间的空白（以像素为单位）。例如：cellpadding="5"。
* `cellspacing`：指定单元格之间的空白（以像素为单位）。例如：cellspacing="0"。【设置为0时，表格默认的`双线边框`会变成`实线边框`】
* `width`：指定表格的宽度（以像素或百分比为单位）。例如：width="100%"。
* `align`：指定表格相对于周围元素的对齐方式（已废弃，建议使用CSS代替）。可选值：left、center、right。【该属性在`tr`和`td`中也能用。】

## <th>标签

1. <th> 标签用于定义表格中的 表头单元格
2. 浏览器通常会将 <th> 内容加粗并居中显示

```html
<body>
    <table align="center" border="1" cellspacing="0">
        <tr align="center" height="40px">
            <!--设置表格的表头-->
            <th width="70px">演员</th>
            <th width="90px">代表作</th>
        </tr>
        <tr align="center" height="40px">
            <td>成龙</td>
            <td>警察故事</td>
        </tr>
        <tr align="center" height="40px">
            <td>周星驰</td>
            <td>大话西游</td>
        </tr>
        <tr align="center" height="40px">
            <td>李连杰</td>
            <td>少林寺</td>
        </tr>
    </table>
</body>
```

## <caption>标签

在 HTML 中，<caption> 标签用于为 表格（<table>） 定义一个标题，通常显示在表格的顶部（默认位置），用于简要描述表格的内容或用途。

```html
<body>
    <table align="center" border="1" cellspacing="0">
        <!--给表格设置标题-->
        <caption>优秀男演员代表作</caption>
        <tr align="center" height="40px">
            <!--设置表格的表头-->
            <th width="70px">演员</th>
            <th width="90px">代表作</th>
        </tr>
        <tr align="center" height="40px">
            <td>成龙</td>
            <td>警察故事</td>
        </tr>
        <tr align="center" height="40px">
            <td>周星驰</td>
            <td>大话西游</td>
        </tr>
        <tr align="center" height="40px">
            <td>李连杰</td>
            <td>少林寺</td>
        </tr>
    </table>
</body>
```

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

## 单元格合并

* `rowspan`：行合并
* `colspan`：列合并

```html
<table border="1">
  <tr>
    <th colspan="2">学生信息</th>  <!-- 横跨两列 -->
  </tr>
  <tr>
    <th>姓名</th>
    <th>年龄</th>
  </tr>
</table>
```

```html
<table border="1">
  <tr>
    <th>姓名</th>
    <td>张三</td>
    <td rowspan="2">同一人</td> <!-- 这个单元格会跨 2 行 -->
  </tr>
  <tr>
    <th>年龄</th>
    <td>25</td>
    <!-- 这里不需要再写第三个单元格，因为已被上一行的 rowspan 合并 -->
  </tr>
</table>
```

## thead tbody tfoot

这几个标签用于 **结构化分组表格内容**，它们的主要作用是增强语义化、方便样式控制，并提升可访问性。

### `<thead>`（表头分组）

#### 作用

* 定义表格的 **表头部分**，通常包含列标题（`<th>`）。
* 浏览器会默认将 `<thead>` 内容 **置顶显示**，即使表格内容很长（如分页打印时）。

#### 示例

```html
<table>
  <thead>
    <tr>
      <th>姓名</th>
      <th>年龄</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>张三</td>
      <td>25</td>
    </tr>
  </tbody>
</table>

```

#### 特点

* 一个表格只能有一个 `<thead>`。
* 通常包含 `<th>` 标签（但非强制）。

### `<tbody>`（表格主体）

#### 作用

* 定义表格的 **主体内容**，包含主要数据（`<td>`）。
* 如果未显式定义 `<tbody>`，浏览器会自动将所有非 `<thead>`/`<tfoot>` 的内容包裹在 `<tbody>` 中。

#### 示例

```html
<table>
  <thead>...</thead>
  <tbody>
    <tr>
      <td>张三</td>
      <td>25</td>
    </tr>
    <tr>
      <td>李四</td>
      <td>30</td>
    </tr>
  </tbody>
</table>

```

#### 特点

* 一个表格可以有多个 `<tbody>`，用于逻辑分组（如按月份分块数据）。
* 默认情况下，`<tbody>` 内容在 `<thead>` 下方、`<tfoot>` 上方显示。

### `<tfoot>`（表尾分组）

#### 作用

* 定义表格的 **表尾部分**，通常用于汇总行（如合计、平均值）。
* 浏览器会默认将 `<tfoot>` 内容 **置底显示**（即使它在 HTML 中写在 `<tbody>` 之前）。

#### 示例

```html
<table>
  <thead>
    <tr>
      <th>项目</th>
      <th>金额</th>
    </tr>
  </thead>
  <tfoot>
    <tr>
      <td>总计</td>
      <td>¥5000</td>
    </tr>
  </tfoot>
  <tbody>
    <tr>
      <td>商品A</td>
      <td>¥2000</td>
    </tr>
    <tr>
      <td>商品B</td>
      <td>¥3000</td>
    </tr>
  </tbody>
</table>

```

#### 特点

* 一个表格只能有一个 `<tfoot>`。
* 在 HTML 中通常写在 `<tbody>` 前（但渲染时显示在底部）。

### 完整示例

```html
<table border="1">
  <caption>2023年销售报表</caption>
  <thead>
    <tr>
      <th>月份</th>
      <th>销售额</th>
    </tr>
  </thead>
  <tfoot>
    <tr>
      <td>总计</td>
      <td>¥50,000</td>
    </tr>
  </tfoot>
  <tbody>
    <tr>
      <td>1月</td>
      <td>¥10,000</td>
    </tr>
    <tr>
      <td>2月</td>
      <td>¥15,000</td>
    </tr>
  </tbody>
</table>

```

**效果：**

![1746799925355-86d33bde-1d9d-4637-9716-0385d85e65fc.png](./img/0Rzt0YwAiB5uq6ck/1746799925355-86d33bde-1d9d-4637-9716-0385d85e65fc-234206.png)

### 注意事项

1. \*\*\*\*HTML 规范要求 `<tfoot>` 必须放在 `<tbody>` 前（但渲染时显示在底部）。
2. 如果表格简单，可以省略 `<thead>`/`<tfoot>`，仅用 `<tbody>`。

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

# HTML表单

表单是用来收集用户信息的，如下图就是一个表单：

![1746868675034-9715268a-8674-405a-b6e5-ef4872eee0c1.png](./img/0Rzt0YwAiB5uq6ck/1746868675034-9715268a-8674-405a-b6e5-ef4872eee0c1-869904.png)

一个完整的表单包含三个基本组成部分：表单标签、表单域、表单按钮。

## 表单标签

表单标签是`<form>`标签

```html
<body>
    <form>
        form elements
    </form>
</body>
```

HTML 表单用于收集用户输入，表单使用<form> 标签创建。表单可包含文本字段、复选框、单选框、提交按钮等等。

注意：<form>元素是块级元素，独自占一行。

### <form>标签的属性

| **属性名** | **属性值** | **说明** |
| --- | --- | --- |
| action | url | action设置请求路径 |
| method | 1. get<br/>2. post | 设置请求方式，如果不设置，默认是get请求方式，get请求时提交的数据会显示到浏览器地址栏上，post不会。 |
| enctype | 1. application/x-www-form-urlencoded<br/>2. multipart/form-data | 设置表单提交时采用的编码类型，如果没有指定时，默认值是`application/x-www-form-urlencoded`，表示采用 普通字符串的方式提交。如果需要做文件上传，则要求请求方式必须是post，并且enctype必须是`multipart/form-data` |
| name |  | 给表单起名字。 |
| id |  | 设置表单的id。 |

总结：到目前为止，浏览器向服务器发送请求已经学习了三种方式：

1. 第一种方式：直接在浏览器地址栏上输入URL，回车。
2. 第二种方式：用户点击超链接。
3. 第三种方式：用户提交表单。

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

## 表单域

要提交数据的表单域必须加name属性。不然，该表单域的数据不会提交到服务器上。

HTTP协议是这样规定的，表单提交数据的格式为：**<font style="color:#DF2A3F;">name=value\&name=value\&name=value...</font>**

### <input>标签

#### type="text"

1. 这是一个文本框。
2. maxlength属性可以控制该文本框可以输入的最长的字符长度。
3. 程序员不需要指定value属性，用户填写的内容就是value。

#### type="password"

1. 这是一个密码框。
2. 程序员不需要指定value属性，用户填写的内容就是value。

#### type="radio"

1. 这是一个单选按钮。
2. 同一组的单选按钮才能达到单选效果，怎么保证复选框是同一组：只要name一致则表示同一组。
3. 添加`checked`会默认选中。
4. value需要程序员显示的设置。

#### type="checkbox"

1. 这是一个复选框。
2. 同一组的复选框的name也应该一致。
3. 添加`checked`会默认选中。
4. value需要程序员显示的设置。

#### type="file"

1. 这是一个文件上传组件 。
2. 文件上传时，要求method="post"，并且enctype="multipart/form-data"。
3. 添加`multiple`可以设置为支持多文件上传。

#### type="hidden"

1. 这是一个隐藏域。
2. 当数据不需要在页面中展示，但提交表单时需要提交。可以设置为隐藏域。

### <select> 下拉列表

```html
<body>
    <form action="https://www.baidu.com">
        选择您喜欢的水果：
        <select name="select">
            <option value="apple">苹果</option>
            <option value="banana">香蕉</option>
            <!--榴莲设置为选中状态-->
            <option selected value="durian">榴莲</option>
        </select>
    </form>
</body>
```

1. 添加selected属性，默认选中一项。
2. size属性用来设置显示几个下拉列表项。
3. multiple属性用来设置支持多选。（按住ctrl）。

### <textarea> 文本域

```html
<body>
    <form action="https://www.baidu.com">
        <textarea name="text" cols="50" rows="10"></textarea>
    </form>
</body>
```

cols：规定文本区内的可见宽度。

rows：规定文本区内的可见行数。

文本域可以添加placeholder属性，用于设置输入字段预期值的提示信息。

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/0Rzt0YwAiB5uq6ck/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-406402.jpeg)

## 表单按钮

### type="button"

普通按钮，默认不能提交表单，除非使用JS代码。

### type="submit"

提交表单按钮。

### type="reset"

重置表单按钮。

### type="image"

图片形式的提交表单按钮。现代网页开发中几乎不用。

### <button>标签

1. 具有更好的样式控制，现代网页中推荐使用。
2. `<button>提交</button>`和`<button type="submit">提交</button>`都具有提交表单的功能。
3. `<button type="button">普通按钮</button>`普通按钮，不会提交表单。
4. `<button type="reset">重置按钮</button>`重置按钮，可以重置表单。

## readonly和disabled

都是只读，不可修改。但readonly会提交。disabled不会提交。

## <label>标签

### <label>标签作用

<label> 标签的作用是关联表单控件（如 <input>、<select> 等），提升用户体验和可访问性

### <label>标签用法

两种关联方式：

方式1：包裹表单控件（隐式关联）

```html
<label>
  用户名：
  <input type="text" name="username">
</label>
```

方式2：通过for属性（显式关联）

```html
<label for="user-pwd">密码：</label>
<input type="password" id="user-pwd" name="password">
```

### <label>标签实际应用场景

复选框/单选框：扩大可点击区域（无需精准点击小方块）：

```html
<label>
  <input type="checkbox" name="agree"> 我同意协议
</label>
```

文件上传：美化上传按钮（将 <input type="file"> 隐藏，通过 <label> 触发）：

```html
<label for="file-upload" class="custom-button">选择文件</label>
<input type="file" id="file-upload" hidden>
```

## placeholder属性

placeholder 是 HTML 表单元素（如 <input> 或 <textarea>）的一个属性，用于在输入框为空时显示一段浅色的提示文本，引导用户输入正确的内容。 当用户开始输入时，提示文本会自动消失。

```html
<input type="text" placeholder="请输入用户名（3-10个字符）" name="username">
<textarea placeholder="请填写您的反馈..."></textarea>
```

## 实现用户注册表

![1746594787640-69577fd9-0c43-4f59-b47b-04400e0c2061.png](./img/0Rzt0YwAiB5uq6ck/1746594787640-69577fd9-0c43-4f59-b47b-04400e0c2061-085733.png)


> 更新: 2025-10-31 23:13:37  
> 原文: <https://www.yuque.com/dujubin/java/gr1diu>
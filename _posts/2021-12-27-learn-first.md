---
title: 每个网新人都应该掌握的markdown语法！
excerpt_separator: "<!--more-->"
categories: 
     - 学习笔记
tags:
     - 学习笔记
---

## 一个转专业网新人的吐血经历分享

<!--more-->

> 前言：网站的作者（我），其实是一个从商科跑路来秃头网新的转专业学生。
> 但在新专业的学习中，特别是涉及到网新第一学期的基础内容（例：gitee、GitHub的使用、markdown语法等），因为没学过，我会有“自卑、吃力”的感觉。
> 像大二“Python语言”课程需要在gitee上做笔记，刚开始做作业时我连建仓库、上传都不会😭；“网页制作与设计”课程需要上传笔记，我的笔记排版得乱七八糟。
> 本以为我在大二这一年，可以补修上我大一缺的那些基础课程及时追上同学步伐，但由于转专业学制存在问题，导致我大三或许才能修上基础课程“数字媒体技术”。
> 于是我就开始了自己的自学之路，先从学会markdown语法开始吧~

---
## 什么是markdown

我们先来了解一下markdown语法是什么吧。

Markdown 是一种轻量级的标记语言，可用于在纯文本文档中添加格式化元素。Markdown 由 John Gruber 于 2004 年创建，如今已成为世界上最受欢迎的标记语言之一。

+ 专注于文字内容；
+ 纯文本，易读易写，可以方便地纳入版本控制；
+ 语法简单，没有什么学习成本，能轻松在码字的同时做出美观大方的排版。

使用 Markdown 与使用 Word 类编辑器不同。在 Word 之类的应用程序中，单击按钮以设置单词和短语的格式，并且，更改立即可见。而 Markdown 与此不同，当你创建 Markdown 格式的文件时，可以在文本中添加 Markdown 语法，以指示哪些单词和短语看起来应该有所不同。

## markdown语法

### 一、标题语法

```
# 标题
## 标题
### 标题
#### 标题
##### 标题
###### 标题
```
# 一级标题
## 二级标题
### 三级标题
#### 四级标题
##### 五级标题
……

### 二、强调语法
总：请在单词或短语的前后各添加星号`*`（asterisks）或下划线`_`（underscores）
#### 粗体
```markdown
**b** 
```
**b** 
#### 斜体
```markdown
*i*  
```
*i* 
#### 粗斜体
```markdown
***ib***
```
***ib***

### 三、引用语法
要创建块引用，请在段落前添加一个`>`符号
```markdown
> Dorothy followed her through many of the beautiful rooms in her castle.
>> Dorothy followed her through many of the beautiful rooms in her castle.
>>> Dorothy followed her through many of the beautiful rooms in her castle.
```
> Dorothy followed her through many of the beautiful rooms in her castle.
>
> > Dorothy followed her through many of the beautiful rooms in her castle.
> > > Dorothy followed her through many of the beautiful rooms in her castle.

### 四、列表语法
#### 有序列表
要创建有序列表，请在每个列表项前添加数字并紧跟一个英文句点。数字不必按数学顺序排列，但是列表应当以数字 1 起始。

```
1. abcd
2. efg  
   1. 列表
   2. liebiao
```
1. abcd
2. efg 
   1. 列表
   2. liebiao

#### 无序列表
要创建无序列表，请在每个列表项前面添加破折号 (`-`)、星号 (`*`) 或加号 (`+`) 。缩进一个或多个列表项可创建嵌套列表。
```
- First item
- Second item
- Third item
```
```
+ First item
+ Second item
+ Third item
```
+ First item
+ Second item
+ Third item

### 五、代码语法
要将单词或短语表示为代码，请将其包裹在反引号 (`) 中
支持以下语言种类：
```
- bash
- clojure，cpp，cs，css
- dart，dockerfile, diff
- erlang
- go，gradle，groovy
- haskell
- java，javascript，json，julia
- kotlin
- lisp，lua
- makefile，markdown，matlab
- objectivec
- perl，php，python
- r，ruby，rust
- scala，shell，sql，swift
- tex，typescript
- verilog，vhdl
- xml
- yaml  
```
### 六、分隔线语法
要创建分隔线，请在单独一行上使用三个或多个星号 (`***`)、破折号 (`---`) 或下划线 (`___`) ，并且不能包含其他内容。**为了兼容性，请在分隔线的前后均添加空白行。**
```
---
***
```
---
***
<br/>
### 七、链接语法
### 链接文本放在中括号内，链接地址放在后面的括号中，链接title可选。
```
这是一个链接 [Markdown语法](https://markdown.com.cn)。
```
这是一个 [笔记](http://cai-simin.gitee.io/caisimin_personal_website/%E7%BD%91%E7%AB%99%E8%AE%BE%E8%AE%A1/2021/12/27/website-third.html)。
### 使用尖括号可以很方便地把URL或者email地址变成可点击的链接。
```
<https://markdown.com.cn>
<fake@example.com>
```
<https://markdown.com.cn>
<fake@example.com>

### 八、图片语法
要添加图像，请使用感叹号 (`!`), 然后在方括号增加替代文本，图片链接放在圆括号里，括号里的链接后可以增加一个可选的图片标题文本。
```markdown
![插图](https://gitee.com/cai-simin/CaiSimin_personal_website/raw/gh_page/assets/images/banner_ziwojieshao.jpg)
```
![插图](https://gitee.com/cai-simin/CaiSimin_personal_website/raw/gh_page/assets/images/banner_ziwojieshao.jpg)



### 九、表格语法

要添加表，请使用三个或多个连字符（`---`）创建每列的标题，并使用管道（`|`）分隔每列。您可以选择在表的任一端添加管道。
```markdown
| Syntax      | Description |
| :---------- | ----------: |
| Header      | Title       |
| Paragraph   | Text        |
```
| Syntax      | Description |
| :---------- | ----------: |
| Header      | Title       |
| Paragraph   | Text        |

### 十、任务列表语法
要创建任务列表，请在任务列表项之前添加破折号（`-`）和方括号，并[ ]在其前面加上空格。要选择一个复选框，请x在方括号（[x]）之间添加in 。
```
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media
```
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media

### 十一、使用 Emoji 表情
将表情符号复制并粘贴到Markdown格式的文本中，或者键入emoji shortcodes。
### 在大多数情况下，您可以简单地从[Emojipedia](https://emojipedia.org/)等来源复制表情符号并将其粘贴到文档中
### 使用表情符号简码
```markdown
去露营了！ 😉 很快回来。
真好笑！ 😄
```
去露营了！ 😉 很快回来。
真好笑！ 😄

### 十二、删除线语法
此功能使您可以指示某些单词是一个错误，并不表示要包含在文档中。若要删除单词，请`~~`在单词前后使用两个波浪号。
```
~~世界是平坦的。~~ 我们现在知道世界是圆的
```
~~世界是平坦的。~~ 我们现在知道世界是圆的

## 使用意义

Markdown 是做笔记、为网站创建内容以及生成可打印文档的快速、简便的方法。

学习 Markdown 语法并不需要很长时间，一旦你知道如何使用它，你就可以在几乎所有地方使用 Markdown 进行书写了。大多数人使用 Markdown 来为网站创建内容，但是 Markdown 也可以很好地格式化从电子邮件到购物清单的所有内容。

**作为一个网新人，你掌握了吗？**
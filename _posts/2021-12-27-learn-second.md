---
title: "快来和我一起学习CSS过渡变形和动画吧~"
excerpt_separator: "<!--more-->"
categories:
  - 学习笔记

---

---
## 我的学习笔记分享
<!--more-->

在这堂课中，我整理的学习笔记主要为以下几点：
## CSS3的三个主要代理
#### 1. 过渡(transition)
#### 2. 变形(transform)
#### 3. 动画(animation)
###### 事实上，只有过渡和动画是和运动相关的
###### 变形只是让我们去改变元素
###### 在制作优秀的动画效果时，它们三个都是不可或缺的

### 一、过渡（transition）
#### 问题1：什么是CSS3过渡？
###### ① CSS3过渡是元素从一种样式逐渐改变为另一种的效果。
###### ② 在CSS3中，我们为了添加某种效果可以从一种样式转变到另一个的时候，无需使用Flash动画或JavaScript。
#### 问题2：如何编写CSS3过渡以及它的简写语法？
##### CSS3过渡属性
1. ##### transition-property: 要 过 渡 的 CSS 属 性 的 名 字
 如 background-color 、 text-shadow或者all，all会过渡所有可以过渡的属性
2. ##### transition-duration: 定 义 过 渡 效 果 持 续 的 时 长， 用 秒 进 行 定 义
例如 .3s、2s 或 1.5s
3. ##### transition-timing-function: 定 义 过 渡 期 间 的 速 度 变 化
例如ease、linear、 ease-in、ease-out、ease-in-out或者cubic-bezier
4. ##### transition-delay: 可 选，用 于 定 义 过 渡 开 始 前 的 延 迟 时 间， 同 样 是 用 秒 进 行 定 义
例如 .3s、2s 或 2.5s 
##### CSS3过渡的简写语法
* transition-property: all; 
* transition-duration: 1s; 
* transition-timing-function: ease; 
* transition-delay: 0s; 
> 注意：可以把这些独自声明的属性组合成一个简写版: transition: all 1s ease 0s; 

---
### 二、变形(transform)
#### 问题1：什么是CSS3变形
###### ① Transform字面上就是变形，改变的意思。
###### ② 在CSS3中transform主要包括以下几种：旋转rotate、扭曲skew、缩放scale和移动translate以及矩阵变形matrix
#### 问题2：不同的2D变形代表什么？
##### （scale、rotate、skew、translate等）
1. ##### 缩放(scale)
使用rotate方法在参数中加入角度值，角度值后面跟表示角度单位的“deg”文字即可，旋转方向为顺时针方向。

[![stimNt.png](https://s3.ax1x.com/2021/01/13/stimNt.png)](https://imgchr.com/i/stimNt)

```
transform：rotate（45deg）；
```
2. ##### 旋转(rotate)
使用scale方法来实现文字或图像的缩放处理，在参数中指定缩放倍率。

[![stin4P.png](https://s3.ax1x.com/2021/01/13/stin4P.png)](https://imgchr.com/i/stin4P)
```
transform：scale（0.5）；//缩小一半
```
- 可以分别指定元素的水平方向的放大倍率与垂直方向的放大倍率
```
transform：scale（0.5，2）；//水平方向缩小一半，垂直方向放大一倍。
```
3. ##### 倾斜(skew)
使用skew方法实现文字或图像的倾斜处理，在参数中分别指定水平方向上的倾斜角度与垂直方向上的倾斜角度。

[![stiM38.png](https://s3.ax1x.com/2021/01/13/stiM38.png)](https://imgchr.com/i/stiM38)
```
transform：skew（30deg，30deg）；//水平方向上倾斜30度，垂直方向上倾斜30度。
```
- 只使用一个参数，省略另一个参数

这种情况下视为只在水平方向上进行倾斜，垂直方向上不倾斜。
```
transform：skew（30deg）；
```
4. ##### 移动(translate)
使用translate方法来移动文字或图像，在参数中分别指定水平方向上的移动距离与垂直方向上的移动距离。

[![stiK9f.png](https://s3.ax1x.com/2021/01/13/stiK9f.png)](https://imgchr.com/i/stiK9f)
```
transform：translate（50px，50px）；// 水平方向上移动50px，垂直方向上移动50px
```
- 只使用一个参数，省略另一个参数

这种情况下视为只在水平方向上移动，垂直方向上不移动。
```
transform：translate（50px）；
```
#### 问题3：3D变形可以实现什么效果？
##### 1. 旋转

分别使用rotateX方法、rotateY方法、rotateZ方法使元素围绕X轴、Y轴、Z轴旋转，在参数中加入角度值，角度值后面跟表示角度单位的deg文字即可，旋转方向为顺时针旋转。
```
transform：rotateX（45deg）；

transform：rotateY（45deg）；

transform：rotateZ（45deg）；

transform：rotateX（45deg） rotateY（45deg） rotateZ（45deg）；

transform：scale（0.5） rotateY（45deg） rotateZ（45deg）；
```
##### 2. 缩放

分别使用scaleX方法、scaleY方法、scaleZ方法使元素按X轴、Y轴、Z轴进行缩放，在参数中指定缩放倍率。
```
transform：scaleX（0.5）；

transform：scaleY（1）；

transform：scaleZ（2）；

transform：scaleX（0.5）scaleY（1）；

transform：scale（0.5） rotateY（45deg）；
```
##### 3.倾斜

分别使用skewX方法、skewY方法使元素在X轴、Y轴上进行顺时针方向倾斜（无skewZ方法），在参数中指定倾斜的角度
```
transform：skewX（45deg）；

transform：skewY（45deg）；
```
##### 4.移动

分别使用translateX方法、translateY方法、translateZ方法、使元素在X轴、Y轴、Z轴方向上进行移动，在参数中加入移动距离。
```
transform：translateX（50px）;

transform：translateY（50px）;

transform：translateZ（50px）;
```

---
### 三、动画(animation)
#### 如何使用keyframes（关键帧）制作动画效果？
CSS3的animation属性可以像Flash制作动画一样，通过控制关键帧来控制动画的每一步，实现更为复杂的动画效果。

ainimation实现动画效果主要由两部分组成：
```
① 通过类似Flash动画中的帧来声明一个动画；
② 在animation属性中调用关键帧声明的动画。
```

> 注：animation属性到目前位置得到了大多数浏览器的支持，但是，需要添加浏览器前缀哦！

#### 一张表格读懂animation动画属性
![stiYEn.png](https://s3.ax1x.com/2021/01/13/stiYEn.png)

#### @keyframes关键帧
CSS3的animation制作动画效果主要包括两部分
```
1.  用关键帧声明一个动画
2.  在animation调用关键帧声明的的动画。
```
一个@keyframes中的样式规则是由多个百分比构成的，可以在这个规则上创建多个百分比，从而达到一种不断变化的效果。

> 注意：@keyframes必须要加webkit前缀。

例如：
```
div:hover {
  -webkit-animation: 1s changeColor;
  animation: 1s changeColor;  
}

@-webkit-keyframes changeColor {
  0% { background: #c00; }
  50% { background: orange; }
  100% { background: yellowgreen; }
}
@keyframes changeColor {
  0% { background: #c00; }
  50% { background: orange; }
  100% { background: yellowgreen; }
}
```
上面代码中的0% 和 100%的百分号都不能省略，0%可以由from代替，100%可以由to代替。

要让changeColor动画有效果，就必须要通过CSS3animation属性来调用它。

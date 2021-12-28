---
title: "天啊！你家的时钟怎么转得那么快？？？"
excerpt_separator: <!--more-->
layout: page
categories:
  - SVG制作
tags:
  - SVG制作
---

---
## SVG旋转变色篇
<!--more-->

- 想知道如何实现的吗？
- 很简单！只需要找到时针和分针的路径path，设置旋转的动画样式，将外圈的圆设置为变色的动画，便可以达成这样的效果啦~

```html
	<style type="text/css">
		     .line-min{
	animation: rotate1 2s linear 1s 10 normal;
	transform-origin: 50% 50%;
}
             .line-hour{
	animation: rotate2 10s linear 1s 2 normal;
	transform-origin: 50% 50%;
}
     .circle{
     animation: color 2s linear 1s 1 forwards;
     }
         @keyframes rotate1{
	0%{transform:rotate(0deg);}
	25%{transform:rotate(90deg)}
	50%{transform:rotate(180deg);}
	75%{transform:rotate(270deg)}
	100%{transform:rotate(359deg)}
	}
	     @keyframes rotate2{
	0%{transform:rotate(0deg);}
	25%{transform:rotate(90deg)}
	50%{transform:rotate(180deg);}
	75%{transform:rotate(270deg)}
	100%{transform:rotate(359deg)}
	}
	@keyframes color{
	from {fill:#0b2137;}
    to {fill:#8a0100;}
}

```
- 快来试试吧！触碰时钟开启效果~

---
<svg t="1610522118241" class="clock" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg" p-id="2554" width="50%" height="50%">
	<style type="text/css">
		     .line-min{
	animation: rotate1 2s linear 1s 10 normal;
	transform-origin: 50% 50%;
}
             .line-hour{
	animation: rotate2 10s linear 1s 2 normal;
	transform-origin: 50% 50%;
}
     .circle{
     animation: color 2s linear 1s 1 forwards;
     }
         @keyframes rotate1{
	0%{transform:rotate(0deg);}
	25%{transform:rotate(90deg)}
	50%{transform:rotate(180deg);}
	75%{transform:rotate(270deg)}
	100%{transform:rotate(359deg)}
	}
	     @keyframes rotate2{
	0%{transform:rotate(0deg);}
	25%{transform:rotate(90deg)}
	50%{transform:rotate(180deg);}
	75%{transform:rotate(270deg)}
	100%{transform:rotate(359deg)}
	}
	@keyframes color{
	from {fill:#0b2137;}
    to {fill:#8a0100;}
}
	</style>
	<path class="circle" d="M514.048 954.368c-237.568 0-430.08-193.19466667-430.08-430.08 0-237.568 193.19466667-430.08 430.08-430.08 237.568 0 430.08 193.19466667 430.08 430.08s-193.19466667 430.08-430.08 430.08z m0-792.576c-199.33866667 0-361.81333333 162.47466667-361.81333333 361.81333333s162.47466667 361.81333333 361.81333333 361.81333334 361.81333333-162.47466667 361.81333333-361.81333334-162.47466667-361.81333333-361.81333333-361.81333333z" fill="#2c2c2c" p-id="2555"></path>
	<path class="line-min" d="M514.048 564.56533333c-19.11466667 0-34.13333333-15.01866667-34.13333333-34.13333333V260.096c0-19.11466667 15.01866667-34.13333333 34.13333333-34.13333333s34.13333333 15.01866667 34.13333333 34.13333333v269.65333333c0 19.11466667-15.01866667 34.816-34.13333333 34.816z" fill="#2c2c2c" p-id="2556"></path>
	<path class="line-hour" d="M731.136 712.02133333c-6.144 0-12.97066667-2.048-18.432-5.46133333l-211.62666667-137.216c-15.70133333-10.24-20.48-31.40266667-10.24-47.104 10.24-15.70133333 31.40266667-20.48 47.104-10.24l211.62666667 137.216c15.70133333 10.24 20.48 31.40266667 10.24 47.104-6.82666667 10.24-17.74933333 15.70133333-28.672 15.70133333z" fill="#2c2c2c" p-id="2557"></path>
</svg>


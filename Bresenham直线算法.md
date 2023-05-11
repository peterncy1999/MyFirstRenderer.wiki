# Bresenham直线算法
## 前提条件
起点（x0, y0）终点（x1, y1）<br/>
$\Delta x = x1 - x0 > 0$ <br/>
$\Delta y = y1 - y0 > 0$ <br/>
$m = \Delta y / \Delta x$ <br/>
m <= 1<br/>
## 算法内容
![image](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/1f26991b-bb8a-4db1-a97f-ad0efd52956c)<br/>
### 判断条件：
假设直线方程为f(x)=m*x+b<br/>
则 
$d1=m(x_k+1)+b-y_k$<br/>
$d2=y_k+1-m(x_k+1)-b$<br/>
$d1-d2=2m(x_k+1)+2b+2y_k-1$<br/>
d1-d2判断在何处draw，将上式左右乘Δx并设为 $p_k$ <br/>
$p_k=\Delta x(d1-d2)=2\Delta y(x_k+1)+2b\Delta x+2y_k\Delta x-\Delta x$<br/>
$=2\Delta y x_k+2b\Delta x+c (c=2\Delta y +2b\Delta x -\Delta x)$<br/>
可知：<br/>
若 $p_k$ <=0 $y_{k+1}=y_k$<br/>
若 $p_k$ >0 $y_{k+1}=y_k+1$<br/>
### $p_k$ 递推公式推导：<br/>
$p_{k+1}=2\Delta y x_{k+1} + 1-2 y_{k+1} \Delta x+c$<br/>
故 $p_{k+1} - p_{k} = (x_{k+1} - x_{k})2 \Delta y - (y_{k+1} - y_{k})2 \Delta x$<br/>
因为 $x_{k+1} = x_{k}+1$<br/>
$p_{k+1} - p_{k} = 2 \Delta y - 2(y_{k+1} - y_{k}) \Delta x$<br/>
将之前的结论代入<br/>
若 $p_k$ <=0 $y_{k+1}=y_k$ , $p_{k+1} = p_{k} + 2 \Delta y $<br/>
若 $p_k$ >0 $y_{k+1}=y_k+1$ , $p_{k+1} = p_{k} + 2 \Delta y -2 \Delta x$<br/>
### 初值 $p_0$ 推导：<br/>
$d1=m(x_0+1)+b-y_0 = m$<br/>
$d2=y_0+1-m(x_0+1)-b = 1-m$<br/>
$d1-d2=2m-1$<br/>
所以**初值** $p_0=2\Delta y-\Delta x$<br/>
## 算法demo实现
记得把绘制的起点终点转为符号算法的前提条件，方法有 **1、关于y=x对称 2、调换起点终点顺序 3、关于y=0对称**<br/>
````cpp
void line(int x0, int y0, int x1, int y1,HDC hdc, int r, int g, int b) {
	bool steep = false;
	bool xreverse = false;
	if (std::abs(x0 - x1) < std::abs(y0 - y1)) {
		std::swap(x0, y0);
		std::swap(x1, y1);
		steep = true;
	}
	if (x0 > x1) {
		std::swap(x0, x1);
		std::swap(y0, y1);
	}
	if (y1 < y0) {
		y0 = -y0;
		y1 = -y1;
		xreverse = true;
	}

	int dx = x1 - x0;
	int dy = y1 - y0;
	int p = 2 * dy - dx;
	int y = y0;

	if (steep && xreverse) {
		SetPixel(hdc, -y0, x0, RGB(r, g, b));
		SetPixel(hdc, -y1, x1, RGB(r, g, b));
	}
	else if (steep && !xreverse) {
		SetPixel(hdc, y0, x0, RGB(r, g, b));
		SetPixel(hdc, y1, x1, RGB(r, g, b));
	}
	else if (!steep && xreverse) {
		SetPixel(hdc, x0, -y0, RGB(r, g, b));
		SetPixel(hdc, x1, -y1, RGB(r, g, b));
	}
	else if (!steep && !xreverse) {
		SetPixel(hdc, x0, y0, RGB(r, g, b));
		SetPixel(hdc, x1, y1, RGB(r, g, b));
	}
	for (int x = x0; x < x1-1; ++x) {

		if (p <= 0) {
			if (steep && xreverse) {
				SetPixel(hdc, -y, x+1, RGB(r, g, b));
			}
			else if (steep && !xreverse) {
				SetPixel(hdc, y, x+1 , RGB(r, g, b));
			}
			else if (!steep && xreverse) {
				SetPixel(hdc, x+1, -y , RGB(r, g, b));
			}
			else if (!steep && !xreverse) {
				SetPixel(hdc, x+1, y , RGB(r, g, b));
			}
			p += 2 * dy;
		}
		else {
			y++;
			if (steep && xreverse) {
				SetPixel(hdc, -y, x + 1, RGB(r, g, b));
			}
			else if (steep && !xreverse) {
				SetPixel(hdc, y, x + 1, RGB(r, g, b));
			}
			else if (!steep && xreverse) {
				SetPixel(hdc, x + 1, -y, RGB(r, g, b));
			}
			else if (!steep && !xreverse) {
				SetPixel(hdc, x + 1, y, RGB(r, g, b));
			}
			p = p + 2 * dy - 2 * dx;
		}
	}

}
````
## 参考
https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm <br/>
https://github.com/ssloy/tinyrenderer/wiki/Lesson-1:-Bresenham%E2%80%99s-Line-Drawing-Algorithm <br/>
https://zhuanlan.zhihu.com/p/106155534 <br/>
https://blog.csdn.net/qq_41883085/article/details/102706471 <br/>
https://blog.csdn.net/ShenDW818/article/details/88669209 <br/>
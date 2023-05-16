之前的纹理插值都是直接用顶点的颜色插值 <br/>
现在通过屏幕坐标的重心坐标来在uv上进行插值（当然这是错误的），先看下效果<br/>
顶点插值：<br/>
![1684244686877](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/21b7b6e1-d826-4fd6-b72a-d140ecdb0e80)<br/>
UV插值：<br/>
![ed740bdefdf248ce8bcc2b2770a45fc](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/68e4b812-666a-4404-ab93-e292ca1558ac)<br/>
高下立判<br/>
虽然正面看没什么问题<br/>
![39ab73d28587f8b622feefa3c09d7ae](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/399141c3-1d5b-4e70-b298-d0a698f71eb9)<br/>
但是转下相机......<br/>
![1684246444321](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/f832afec-b6fd-4ea8-872c-2ed155531596)<br/>
明显不对，这是因为我们是在屏幕空间进行的插值<br/>
透视插值的相关分析在[这篇文章](https://zhuanlan.zhihu.com/p/403259571)里写的非常清晰<br/>
其中的z值我使用的是MV变换后的z<br/>
校正后效果：<br/>
![1684248683689](https://github.com/peterncy1999/MyFirstRenderer/assets/37617739/d98fdd7a-8ed7-4077-87cb-1157bb04c20e)

### 参考
https://zhuanlan.zhihu.com/p/403259571<br/>


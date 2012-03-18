### CTM  
---  
当前变换矩阵。用来定义用户空间到设备空间的坐标变换，例如可以用做PDF页面的缩放。  
CTM用一个3x3的矩阵表示：  
![CTM-1](http://photo2.bababian.com/upload6/20120318/026C13A665B1369A05AB3148B6BFD628.jpg)  
因为变换矩阵中只有6个变量，所以我们也可以表示成：[ a b c d e f ]。变换方程(*参见[[Mupdf源代码解读]]中的fz_matrix*)：  
![CTM-2](http://photo2.bababian.com/upload6/20120318/39D580E61B8FD54707B2E1B6990B3E60.jpg)  
(*来自：pdf_reference_1-7.pdf第201-209页*)  
### DPI  
---  
dots(pixels) per inch(每英寸的像素数目), PDF文件的默认分辨率为72dpi
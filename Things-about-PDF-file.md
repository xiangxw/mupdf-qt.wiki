### CTM  
---  
The transformation from user space to device space is defined by the current transformation matrix (CTM).  
The transformation between two coordinate systems is represented by a 3-by-3 transformation matrix written as follows:  
![CTM-1](http://photo2.bababian.com/upload6/20120318/026C13A665B1369A05AB3148B6BFD628.jpg)  
Because a transformation matrix has only six elements that can be changed, it is usually specified in PDF as the six-element array [ a b c d e f ]. Coordinate transformations are expressed as matrix multiplications(*see fz_matrix from [[Things about Mupdf source code]]*):  
![CTM-2](http://photo2.bababian.com/upload6/20120318/39D580E61B8FD54707B2E1B6990B3E60.jpg)  
(*From: pdf_reference_1-7.pdf P201-209*)  
### DPI  
---  
dots(pixels) per inch, the default resolution is 72 dpi  
### structs
* fz_pixmap
```C
/*
 * Pixmaps have n components per pixel. the last is always alpha.
 * premultiplied alpha when rendering, but non-premultiplied for colorspace
 * conversions and rescaling.
 */
struct fz_pixmap_s
{
	int refs;
	int x, y, w/* width */, h/* height */, n/* n components per pixel */;
	fz_pixmap *mask; /* explicit soft/image mask */
	int interpolate;
	int xres, yres;
	fz_colorspace *colorspace;
	unsigned char *samples; /* pixmap data */
	int free_samples;
};
```

### others
* CTM: 当前转换矩阵。用来定义用户空间到设备空间的转换，例如可以用做PDF页面的绽放。(取自pdf_reference_1-7.pdf第201页)

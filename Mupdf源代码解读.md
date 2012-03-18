### pdf_xref  
---  
```C
struct pdf_xref_s
{
	fz_stream *file;
	int version;
	int startxref;
	int file_size;
	pdf_crypt *crypt;
	fz_obj *trailer;

	int len;
	pdf_xref_entry *table;

	int page_len;
	int page_cap;
	fz_obj **page_objs;
	fz_obj **page_refs;

	struct pdf_store_s *store;

	char scratch[65536];
};
```

### fz_page  
---  
```C
struct pdf_page_s
{
	fz_rect mediabox;
	int rotate;
	int transparency;
	fz_obj *resources;
	fz_buffer *contents;
	pdf_link *links;
	pdf_annot *annots;
};
```

### fz_pixmap  
---  
```C
/*
 * Pixmaps have n components per pixel. the last is always alpha.
 * premultiplied alpha when rendering, but non-premultiplied for colorspace
 * conversions and rescaling.
 */
struct fz_pixmap_s
{
	int refs;
	int x, y, w/* 宽度 */, h/* 高度 */, n/* 通道数，rgba为4通道 */;
	fz_pixmap *mask; /* explicit soft/image mask */
	int interpolate;
	int xres, yres;
	fz_colorspace *colorspace;
	unsigned char *samples; /* 图像数据，大小为w * h * 4，格式为rgba */
	int free_samples;
};
```
(*参见：[Premultiplied Alpha](http://rintarou.dyndns.org/2010/04/27/premultiplied-alpha/)*)
### fz_matrix
---  
```C
struct fz_matrix_s
{
	float a, b, c, d, e, f;
};
```
(*参见[[PDF格式解读]]中的CTM*)
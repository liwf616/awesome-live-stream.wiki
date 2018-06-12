# 媒体文件格式分析之FMP4


MP4 中最基本的单元就是Box，它内部是通过一个一个独立的Box拼接而成的。所以，这里，我们先从 Box 的讲解开始,每个 Box 是由 Header 和 Data 组成的，FullBox 是 Box 的扩展，Box 结构的基础上在 Header 中增加 8bits version 和 24bits flags

## 1. 名词解释


## 2. 最小单元Box


## 3. Mp4文件整体结构

这里，我们按照 MP4 box 的划分来进行相关的阐述。先看一张 MP4 给出的结构图:

<img src="pic/box_structure.png" width = "100%" height = "100%" alt="box整体结构" />

### File Type Box (ftyp)

通常放在MP4文件的开头，告诉解码器基本的解码版本和兼容格式。

- 基本格式如下：

```
aligned(8) class FileTypeBox
   extends Box(‘ftyp’) {
   unsigned int(32)  major_brand;
   unsigned int(32)  minor_version;
   unsigned int(32) compatible_brands[];
}
```

- 字段说明:

| 字段 |   长度     |     说明  | 默认值 | 
| :--: | :-------: | :-----------: |:-----------: |
| major_brand | 4 |    推荐兼容性的版本    | iso6 |
| minor_version | 4 |    最低兼容性的版本    | 1 | 
| compatible_brands | 列表值 |    所有的兼容性的版本    | 'iso6' 'isom' 'dash'|  

- Nginx模块实现

```
ngx_int_t
ngx_rtmp_mp4_write_ftyp(ngx_buf_t *b)
{
    u_char  *pos;

    pos = ngx_rtmp_mp4_start_box(b, "ftyp");

    /* major brand */
    ngx_rtmp_mp4_box(b, "iso6");

    /* minor version */
    ngx_rtmp_mp4_field_32(b, 1);

    /* compatible brands */
    ngx_rtmp_mp4_box(b, "isom");
    ngx_rtmp_mp4_box(b, "iso6");
    ngx_rtmp_mp4_box(b, "dash");

    ngx_rtmp_mp4_update_box_size(b, pos);

    return NGX_OK;
}

```


### Movie Box (moov)

### Moof Box

### Sidxs Box
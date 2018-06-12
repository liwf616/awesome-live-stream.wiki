# 媒体文件格式分析之FMP4


MP4 中最基本的单元就是Box，它内部是通过一个一个独立的Box拼接而成的。所以，这里，我们先从 Box 的讲解开始,每个 Box 是由 Header 和 Data 组成的，FullBox 是 Box 的扩展，Box 结构的基础上在 Header 中增加 8bits version 和 24bits flags

## 1. 名词解释


## 2. 最小单元Box


## 3. Mp4文件整体结构

这里，我们按照 MP4 box 的划分来进行相关的阐述。先看一张 MP4 给出的结构图:

<img src="pic/box_structure.png" width = "100%" height = "100%" alt="box整体结构" />

### 3.1 File Type Box (ftyp)

通常放在MP4文件的开头，告诉解码器基本的解码版本和兼容格式。

- 基本格式如下:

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

### 3.2 Movie Box (moov)

作为容器盒子，存放相关的trak及meta信息.

- 基本格式如下:

```
aligned(8) class MovieExtendsBox extends Box(‘mvex’){ }

```

#### 3.2.1 Movie Header Box (mvhd)

mvhd 是 moov 下的第一个 box，用来描述 media 的相关信息:

- 基本格式如下:

```
aligned(8) class MovieHeaderBox extends FullBox(‘mvhd’, version, 0) { 
	 if (version==1) {
	   unsigned int(64)  creation_time;
	   unsigned int(64)  modification_time;
	   unsigned int(32)  timescale;
	   unsigned int(64)  duration;
	} else { // version==0
	   unsigned int(32)  creation_time;
	   unsigned int(32)  modification_time;
	   unsigned int(32)  timescale;
	   unsigned int(32)  duration;
	}
	
	template int(32)  rate = 0x00010000; // typically 1.0
	template int(16)  volume = 0x0100;   // typically, full volume
	const bit(16)  reserved = 0;
	const unsigned int(32)[2]  reserved = 0;
	template int(32)[9]  matrix =
	{ 0x00010000,0,0,0,0x00010000,0,0,0,0x40000000 };
	      // Unity matrix
	   bit(32)[6]  pre_defined = 0;
	   unsigned int(32)  next_track_ID;
}
```

- 字段说明:

| 字段 |   长度     |     说明  | 默认值 | 
| :--: | :-------: | :-----------: |:-----------: |
| version | 4 |    版本    | 0 or 1s |
| creation_time | 4 |    创建的UTC时间。从1904年开始算起, 用秒来表示  | 无 |
| modification_time | 4 |    最后一次修改时间    | 无 |
| timescale | 4 |    文件媒体在1秒时间内的刻度值，可以理解为1秒长度的时间单元数    | 无 |
| duration | 4 |     该track的时间长度，用duration和time scale值可以计算track时长s   | 实际时间为：duration/timescale = xx 秒|
| rate | 4 |     推荐播放速率    |  0x00010000   |
| volume | 2 |      音量大小   | 0x0100 为最大值 |
| reserved | 10 |      保留字段  | 0 |
| matrixs | 4 * 9 |       视频变换矩阵   |  { 0x00010000,0,0,0,0x00010000,0,0,0,0x40000000 } |
| next\_track\_ID | 4 | 下一个track使用的id号  ||

- Nginx模块实现

```
static ngx_int_t
ngx_rtmp_mp4_write_mvhd(ngx_buf_t *b)
{
    u_char  *pos;

    pos = ngx_rtmp_mp4_start_box(b, "mvhd");

    /* version */
    ngx_rtmp_mp4_field_32(b, 0);

    /* creation time */
    ngx_rtmp_mp4_field_32(b, 0);

    /* modification time */
    ngx_rtmp_mp4_field_32(b, 0);

    /* timescale */
    ngx_rtmp_mp4_field_32(b, 1000);

    /* duration */
    ngx_rtmp_mp4_field_32(b, 0);

    /* reserved */
    ngx_rtmp_mp4_field_32(b, 0x00010000);
    ngx_rtmp_mp4_field_16(b, 0x0100);
    ngx_rtmp_mp4_field_16(b, 0);
    ngx_rtmp_mp4_field_32(b, 0);
    ngx_rtmp_mp4_field_32(b, 0);

    ngx_rtmp_mp4_write_matrix(b, 1, 0, 0, 1, 0, 0);

    /* reserved */
    ngx_rtmp_mp4_field_32(b, 0);
    ngx_rtmp_mp4_field_32(b, 0);
    ngx_rtmp_mp4_field_32(b, 0);
    ngx_rtmp_mp4_field_32(b, 0);
    ngx_rtmp_mp4_field_32(b, 0);
    ngx_rtmp_mp4_field_32(b, 0);

    /* next track id */
    ngx_rtmp_mp4_field_32(b, 1);

    ngx_rtmp_mp4_update_box_size(b, pos);

    return NGX_OK;
}

```

#### 3.2.1 trak Box

##### 3.2.1.1 tkhd Box

### Moof Box

### Sidxs Box
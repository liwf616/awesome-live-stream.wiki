# 媒体文件格式分析之MP4


MP4 中最基本的单元就是Box，它内部是通过一个一个独立的Box拼接而成的。所以，这里，我们先从 Box 的讲解开始,每个 Box 是由 Header 和 Data 组成的，FullBox 是 Box 的扩展，Box 结构的基础上在 Header 中增加 8bits version 和 24bits flags

## 1. 名词解释


## 2. 最小单元Box


## 3. Mp4文件整体结构


### File Type Box (ftype)

### Movie Box (moov)

### Moof Box

### Sidxs Box
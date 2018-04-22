
<!-- vim-markdown-toc GFM -->

* [1 建议](#1-建议)
* [2 下载](#2-下载)
* [3 使用](#3-使用)
    * [3.1 Vim 检查文件类型](#31-vim-检查文件类型)
    * [3.2 Vim 查看文件编码](#32-vim-查看文件编码)
    * [3.3 格式化中文文档](#33-格式化中文文档)
* [4 其他](#4-其他)
    * [4.1 粘贴代码时](#41-粘贴代码时)
    * [4.2 Mac 升级 Vim](#42-mac-升级-vim)

<!-- vim-markdown-toc -->

## 1 建议

> * 建议升级到 Vim 7.4(Vim7.2 时添加 markdown 目录和 pangu 插件会有影响）
> * 君子性非异也 善假于物也

## 2 下载

```
curl -o vim.zip https://codeload.github.com/BillWang139967/Vim/zip/master
unzip vim.zip
cd Vim-master
bash start_vim.sh
```
## 3 使用

### 3.1 Vim 检查文件类型
```
:set filetype?
```
查看文件格式，:set fileformat=unix

### 3.2 Vim 查看文件编码
执行程序发现输出的中文乱码，可以看下文件的编码方式
```
:set fileencoding
```
在 Vim 中直接进行转换文件编码，比如将一个文件转换成 utf-8 格式
```
:set fileencoding=utf-8
```
### 3.3 格式化中文文档
```
:Pangu

手动执行该命令，将当前文件进行规范化。
```
功能

* 中英文字符间增加一个半角空白。
* 中文前后的半角标点转成全角标点。
* 全角英文、数字转成半角字符。
* 连续的句号自动转省略号。
* 感叹号、问号最多允许连续重复 3 次。
* 其他中文标点符号不允许重复出现。

## 4 其他
### 4.1 粘贴代码时

因为 Vim 开启了自动缩进，粘贴代码时会错位，粘贴代码时可以如下操作
```
# 要粘贴代码时
:set paste
# 粘贴完后
:set nopaste
```
### 4.2 Mac 升级 Vim
默认升级的 Vim 是 python3 支持，如果需要添加 python2 support
```
brew install vim --with-python@2
```
具体参数可以通过 `brew info vim`查看


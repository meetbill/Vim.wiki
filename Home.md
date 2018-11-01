
<!-- vim-markdown-toc GFM -->

* [1 建议](#1-建议)
* [2 下载](#2-下载)
* [3 使用](#3-使用)
    * [3.1 命令行模式](#31-命令行模式)
        * [匹配特定的行进行操作](#匹配特定的行进行操作)
        * [检查文件类型](#检查文件类型)
        * [Vim 查看文件编码](#vim-查看文件编码)
        * [格式化中文文档](#格式化中文文档)
        * [粘贴代码时](#粘贴代码时)
        * [空格和 TAB 转换](#空格和-tab-转换)
        * [多行注释](#多行注释)
        * [删除文件中的空行](#删除文件中的空行)
* [4 MAC 相关](#4-mac-相关)
    * [4.1 Mac 升级 Vim](#41-mac-升级-vim)
    * [4.2 MAC 上 Ctags 使用](#42-mac-上-ctags-使用)
        * [(1) 重新安装 ctags](#1-重新安装-ctags)
        * [(2) 修改配置文件](#2-修改配置文件)
* [5 常见问题](#5-常见问题)
    * [5.1 提示没有 git](#51-提示没有-git)
        * [错误提示](#错误提示)
        * [解决方法](#解决方法)
    * [5.2 中文乱码](#52-中文乱码)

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

### 3.1 命令行模式
#### 匹配特定的行进行操作

vim 匹配特定的行并删除它
`:g/pattern/d`
#### 检查文件类型
```
:set filetype?
```
查看文件格式，:set fileformat=unix

#### Vim 查看文件编码
执行程序发现输出的中文乱码，可以看下文件的编码方式
```
:set fileencoding
```
在 Vim 中直接进行转换文件编码，比如将一个文件转换成 utf-8 格式
```
:set fileencoding=utf-8
```
#### 格式化中文文档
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

#### 粘贴代码时

因为 Vim 开启了自动缩进，粘贴代码时会错位，粘贴代码时可以如下操作
```
# 要粘贴代码时
:set paste
# 粘贴完后
:set nopaste
```
#### 空格和 TAB 转换

在.vimrc 中添加以下代码后，重启 vim 即可实现按 TAB 产生 4 个空格 (Vim IDE 中已添加）
```
set ts=4  （注：ts 是 tabstop 的缩写，设 TAB 宽 4 个空格）
set expandtab
```
有一个场景是从网上下载个 python 程序，里面是 TAB 键进行缩进的，上面的配置只对新建的文件有用，那么如何进行修改尼

对于已保存的文件，可以使用下面的方法进行空格和 TAB 的替换：
```
TAB 替换为空格：
:set ts=4
:set expandtab
:%retab!

空格替换为 TAB：
:set ts=4
:set noexpandtab
:%retab!
```
注：加！是用于处理非空白字符之后的 TAB，即所有的 TAB，若不加！，则只处理行首的 TAB。

#### 多行注释

命令行模式下，注释掉 line1 与 line2 之间的行
```
line1,line2s/^/#/g
```

#### 删除文件中的空行
如果需要删除文章中的空行，可以使用一下语句：
```
:g/^\s*$/d
```

简单解释一下：
```
g ：全区命令
/ ：分隔符
^\s*$ ：匹配空行，其中^表示行首，\s表示空字符，包括空格和制表符，*重复0到n个前面的字符，$表示行尾。连起来就是匹配只有空字符的行，也就是空行。
/d ：删除该行
```
## 4 MAC 相关
### 4.1 Mac 升级 Vim
默认升级的 Vim 是 python3 支持，如果需要添加 python2 support
```
brew install vim --with-python@2
```
具体参数可以通过 `brew info vim`查看

### 4.2 MAC 上 Ctags 使用

Mac 上使用ctags时遇到报错：

`ctags: illegal option -- R`

问题在于Mac预装的Ctags是mac自己的版本，而我们通常所说的ctags是指Exuberant Ctags。上面这个-R的命令就是后者才能用的。

解决方案是重新安装Exuberant 版的ctags：

#### (1) 重新安装 ctags
```
brew install ctags
alias ctags="`brew --prefix`/bin/ctags"
# 测试
ctags -R
```
成功后将 alias ctags 信息写入到 shell 的配置文件中即可

#### (2) 修改配置文件

修改 `~/.vimrc`

```
let Tlist_Ctags_Cmd = 'ctags' 
```
将 Tlist_ctags_cmd 项修改为 'ctags'

## 5 常见问题
### 5.1 提示没有 git
#### 错误提示
```
vim-gitgutter: cannot find git. Please set g:gitgutter_git_executable.
Press ENTER or type command to continue
```
#### 解决方法
下列方法二选一
> * 在服务器上安装 git
> * 删除 ~/.vim/bundle/vim-gitgutter 目录

### 5.2 中文乱码
修改 ~/.vimrc 文件，增加如下内容
```
set encoding=utf-8
```


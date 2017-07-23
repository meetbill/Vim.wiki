Welcome to the Vim wiki!

## VIM检查文件类型
```
:set filetype?
```
查看文件格式，:set fileformat=unix

## VIM查看文件编码
执行程序发现输出的中文乱码，可以看下文件的编码方式
```
:set fileencoding
```
在Vim中直接进行转换文件编码,比如将一个文件转换成utf-8格式
```
:set fileencoding=utf-8
```
## 格式化中文文档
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

## 其他
### 修改下状态栏显示
```
set statusline=%F%m%r%h%w\ [FORMAT=%{&ff}]\ [TYPE=%Y]\ [POS=%l,%v][%p%%]\ %{strftime(\"%d/%m/%y\ -\ %H:%M\")}
```

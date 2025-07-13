# 1 安装
https://github.com/fatih/vim-go
# 2 使用
## 2.1 版本提示
```
vim-go requires at least Vim 8.1.2269 or Neovim 0.4.0, but you're using an older version.
Please update your Vim for the best vim-go experience.
If you really want to continue you can set this to make the error go away:
    let g:go_version_warning = 0
Note that some features may error out or behave incorrectly.
Please do not report bugs unless you're using at least Vim 8.1.2269 or Neovim 0.4.0.
```
在 .vimrc 添加
```
let g:go_version_warning = 0
```
## 2.2 函数提示
```
vim-go: could not find 'gopls'. Run :GoInstallBinaries to fix it
```
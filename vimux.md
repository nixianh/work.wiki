# vimux

1. 安装：
一般的插件安装

2. 使用：

先进入tmux
然后设置
:noremap <F5> <Esc>:w<CR>:call VimuxRunCommand(getline("."))<CR>

vim做好的使用python插件

设置：
:noremap <F4> <Esc>:w<CR>:execute getline(".")<CR>
let g:VimuxHeight = "40"
设置左右还是上下：
     let g:VimuxOrientation = "h"
     let g:VimuxOrientation = "v"




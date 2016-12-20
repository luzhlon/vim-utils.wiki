## 安装
- 使用vundle

  在vundle配置中加上`Plugin 'luzhlon/vim-utils'`，保存并重启vim，执行`:PluginInstall`

- 直接安装

  将文件直接解压到vim配置文件的目录里。一般是'~/.vim'

## 命令介绍
- UtilsToggleHeader

  切换头(.h)文件和C(.c .cpp .cc)文件。

- UtilsToggleComment

  切换当前行(或选中行)的注释状态，目前支持lua、python、vim、c、c++、java、javascript语言。

- UtilsQuitBuffer & UtilsQuitBuffer1

  退出当前的buffer(关闭当前打开的文件)但不关闭当前的窗口。UtilsQuitBuffer1强制退出。

- UtilsQuickRun

  快速保存并运行一个脚本文件，暂时支持lua、python脚本。对于vim脚本，将使用so命令加载。

- UtilsYouDao

  使用有道的网页翻译翻译光标下的单词

## 键盘映射
例子：

```vim
" 使用F4键快速切换.c和.h文件
nmap <F4> :UtilsToggleHeader<cr>
" 使用F4键快速运行一个脚本
nmap <F5> :UtilsQuickRun<cr>
```

需要使用哪个函数的功能就使用call命令调用哪个函数。

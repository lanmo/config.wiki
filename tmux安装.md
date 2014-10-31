####ubuntu环境下安装
首先从软件源下载安装:  
`sudo apt-get install tmux`  
`git clone git@github.com:lanmo/config.git`  
并将tmux.conf复制到home目录下  
`cp tmux.conf ~/.tmux.conf`  
然后重启tmux  

`control + q`激活控制台  
然后执行`%`进行水平切屏，`“`上下切屏  
然后`control + q`激活控制台，按下面的字母切换窗口  
h左 j下 k上 l左  
`control + d` 关闭当前窗口  
`control + c` 切换窗口  
`control + q + [` 进入查看模式,之后就像vim一样操作,此操作会阻断,正式环境最好别用

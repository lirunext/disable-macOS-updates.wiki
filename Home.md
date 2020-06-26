Welcome to the disable-macOS-updates wiki!

# 介绍
这个项目的主要作用是屏蔽macOS系统更新提醒（小红点）。原理是通过修改hosts文件来屏蔽macOS系统和Apple服务器的联系，达到不显示更新提醒的目的。  

目前仅在小范围内测试，可能有未知的副作用，生产环境和重要机器不建议修改。  

# 使用方法
以下任选一种即可。

一、[下载](https://github.com/lirunext/disable-macOS-updates/blob/master/hosts)hosts替换系统原有的hosts  
（此方法适用于之前未修改过hosts文件的情况）  

终端操作：  
1、建议替换前备份系统hosts文件，终端输入以下命令来备份：sudo cp /etc/hosts /etc/hosts.bak  
2、终端输入以下命令来替换hosts：sudo cp /Users/username/downloads/hosts /etc/  
(/Users/username/downloads/表示你的下载目录，如果不对请自行修改)  

图形操作：  

1、访达打开/etc/目录(可按快捷键组合 Shift+Command+G 三个组合按键，并输入/etc)，复制一份hosts并改名为hosts.bak  
2、复制hosts到此目录  

二、将hosts内容添加到系统hosts  
（此方法适用于之前已经修改过hosts文件的情况）  

1、使用文本编辑器打开系统当前hosts，将hosts从start到end的内容复制到hosts文件尾部  

# 适用系统版本
目前已在macOS 10.15.1测试通过。

# 已知问题
暂无。

# 副作用
未知。

# 恢复/卸载
之前是通过覆盖hosts方式：  
终端操作：输入sudo rm /etc/hosts，然后输入sudo mv /etc/hosts.bak /etc/hosts  
图形操作：访达打开/etc，删除hosts文件，并将之前备份的hosts.bak重命名为hosts即可。  

通过追加内容到hosts尾部方式：  
使用文本编辑器打开系统当前hosts，将hosts里关于本项目的内容删除即可。  

# 其它
1、如果修改hosts内容并重启系统后，程序坞/启动器的设置图标仍然有小红点，需要在终端输入以下命令即可  
defaults write com.apple.systempreferences AttentionPrefBundleIDs 0  
killall Dock  

2、服务器地址参考自苹果官网  
https://support.apple.com/zh-cn/HT210060  
https://support.apple.com/zh-cn/HT201999  
https://support.apple.com/zh-cn/HT200149  


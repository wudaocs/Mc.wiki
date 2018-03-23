解决方法

在cmd窗口中输入命令：

netstat -ano|findstr 8080  (示例：8080；指的是被占用的端口号)

然后在cmd窗口中输入命令：

taskkill -pid （上个命令得到的pid）  -f
1. 查询包名
adb shell pm list packages -s
2. 获取包名的地址
adb shell pm path com.xx.xx
3.挂载系统读写权限：
adb remount
4. 删除包：
adb shell rm /system/app/xx.apk
5. 最后adb reboot重启就OK

删除与包相关的所有数据，清除数据和缓存：adb shell pm clear

输出安装包的APK路径：adb shell pm path
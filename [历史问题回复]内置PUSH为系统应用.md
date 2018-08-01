关联issue [https://github.com/Trumeet/MiPushFramework/issues/169](https://github.com/Trumeet/MiPushFramework/issues/169)


很多人不知道如何正确的转换为系统应用，导致push无法运行
常见问题就是二进制lib位置错误，导致so加载不到，应用挂掉
我们这里push crash的用户中由于错误转为系统app的占到95%以上，所以强烈不建议放到系统应用中。
如果你遇到问题，请检查log4a的二进制库是不是位于 /system/lib, /vendor/lib 之一


另外附上
![image](https://user-images.githubusercontent.com/3147994/43458348-8d6ef308-94fc-11e8-82e4-b8266986a179.png)
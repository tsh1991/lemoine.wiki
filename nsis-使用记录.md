nsis是一个高效的安装软件。可通过样例修改或根据自己要求编写 NSI 脚本文件来定制自己的安装系统，可实现许可协议的显示、安装类型的选择、写入注册表、写入INI文件、连接程序外壳、语句跳转、提示信息显示、创建卸载程序、定制安装和卸载程序的图标、创建快捷方式等其他安装程序应有的功能，是一款操作简单、功能强大的高效率安装软件精品。支持windows。

我们通过编译后缀为nsi的文档生成安装程序，方式是右键点击文档选择compile nsis script。

### 常用的call function
```
Function .onInit//在安装正式开始前调用
   MessageBox MB_YESNO "This will install. Continue?" IDYES NoAbort
     Abort ; causes installer to quit.
   NoAbort:
FunctionEnd
```
```
Function .onInstFailed//安装失败后调用
    MessageBox MB_OK "Better luck next time."
FunctionEnd
```
```
Function .onInstSuccess//安装成功后调用
  MessageBox MB_YESNO "Congrats, it worked. View readme?" IDNO NoReadme
    Exec notepad.exe ; view readme or whatever, if you want.
  NoReadme:
FunctionEnd
```
```
Function un.onInit//在开始卸载前调用
    MessageBox MB_YESNO "This will uninstall. Continue?" IDYES NoAbort
      Abort ; causes uninstaller to quit.
    NoAbort:
FunctionEnd
```
```
Function un.onUninstFailed//在卸载失败后调用
    MessageBox MB_OK "Better luck next time."
FunctionEnd
```
```
Function un.onUninstSuccess//在卸载成功后调用
    MessageBox MB_OK "Congrats, it's gone."
FunctionEnd
```

### 有用的page
Page directory
Page instfiles
UninstPage instfiles

如果需要自定义页面是Page custom pagename
要定义对话框
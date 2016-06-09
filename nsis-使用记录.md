nsis是一个高效的安装软件。可通过样例修改或根据自己要求编写 NSI 脚本文件来定制自己的安装系统，可实现许可协议的显示、安装类型的选择、写入注册表、写入INI文件、连接程序外壳、语句跳转、提示信息显示、创建卸载程序、定制安装和卸载程序的图标、创建快捷方式等其他安装程序应有的功能，是一款操作简单、功能强大的高效率安装软件精品。支持windows。

我们通过编译后缀为nsi的文档生成安装程序，方式是右键点击文档选择compile nsis script。

### 典型的script结构
```
	; Properties
!define PACKAGE "xxxxx
!define VERSION "7.0"
!define DEPENDS "yyyy (= 7.0)"

; Plug-ins
!include LogicLib.nsh
!addplugindir "NSIS_Plugin\VersionInfoParser\Release"

; Variables
Var DBname
; The name of the installer
Name "${PACKAGE}"

; The file to write
OutFile "${PACKAGE}_${VERSION}.exe"

; The default installation directory
InstallDir "$PROGRAMFILES\zzzz"

; Registry key to check for directory (so if you install again, it will
; overwrite the old one automatically)
InstallDirRegKey HKLM "Software\xxxxx" "InstallDir"

; Request application privileges for Windows Vista
RequestExecutionLevel admin

; Use LZMA solid to compress
SetCompressor /SOLID lzma

;-------------------------------

; Pages
Page directory
Page instfiles
UninstPage instfiles

;-------------------------------
Function .onInit
  ; Check the requirements
  VersionInfoParser::checkDepends "${DEPENDS}"
  Pop $0
  ${If} $0 == 0
    MessageBox MB_OK|MB_ICONSTOP "The depends directive ${DEPENDS} is not checked. The program can't be installed"
    Abort "The depends directive ${DEPENDS} is not checked"
  ${EndIf}


  ; Uninstall any previous version first
  push $R0
  ReadRegStr $R0 HKLM "Software\Microsoft\Windows\CurrentVersion\Uninstall\${PACKAGE}" "UninstallString"
  StrCmp $R0 "" Uninstall_no
    MessageBox MB_YESNOCANCEL|MB_ICONQUESTION "A previous version of ${PACKAGE} was detected. $\nDo you want to uninstall it first ?" IDNO Uninstall_no IDYES Uninstall_yes
      Abort
  Uninstall_yes:
    ExecWait '$R0'
    MessageBox MB_OK|MB_ICONINFORMATION "Click OK to continue upgrading your version of ${PACKAGE}"
  Uninstall_no:
    pop $R0


Function .onInstSuccess

FunctionEnd

Function .onInstFailed

FunctionEnd


Section "Install"

  ; Set output path to the installation directory.
  SetOutPath $INSTDIR\iiii

  File  /r "oh\*.*"
  
SectionEnd

; The uninstaller section and its callback functions

Function un.onInit

FunctionEnd
 
Function un.onUninstSuccess

FunctionEnd

Function un.onUninstFailed

FunctionEnd

Section "Uninstall"

  ; Remove registry keys
  DeleteRegValue HKLM "Software\xxxx" "${PACKAGE}Version"
  DeleteRegKey HKLM "Software\Microsoft\Windows\CurrentVersion\Uninstall\${PACKAGE}"
  
  ; Remove files and uninstaller
  Delete $INSTDIR\${PACKAGE}Uninstall.exe

  ; Remove directories used
  RMDir /r "$INSTDIR\iii"
  
 SectionEnd 
```  

### 有用的page
Page directory

Page instfiles

UninstPage instfiles

如果需要自定义页面是Page custom pagename

### 堆栈的使用
NSIS除了提供了变量$0~$9,$r0~$r9来存放文字外,还有堆栈,
而通过Push和Pop这两个堆栈操作可以将一些数字或字符暂时存放到堆栈里面
下面是一个简单例子:
实现功能是保护某个变量的值
```  
SetCompressor /SOLID lzma
SetCompress force
XPStyle on
OutFile "aaa.EXE"
Name "aaa"
Section
StrCpy $0 10    ;将10赋给$0
MessageBox MB_OK '"$0-这是赋值得到的"'
Push $0            ;将10压入堆栈
StrCpy $0 5
MessageBox MB_OK '"$0-此时的值是"StrCpy $0 5"赋值得到的,刚才的存在变量$0的10已经覆盖了"'
Pop $0            ;将堆栈的数(刚才压进的10)弹出到$0
MessageBox MB_OK '"$0-这是堆栈弹出的"'
SectionEnd
```  
好,例子看完了,问什么说保护变量的值呢?
本来$0值是一个数X,X未知,设为原始状态,
不过某个时刻因为变量不够用,或者其他原因想使用$0这个变量,
但是$0的X或许以后还要使用,所以在开始使用$0前,将$0用Push $0放入堆栈
使用完后Pop $0,那样就能做到$0使用前后不变了，这点要注意。
### 用过的plugin

####LogicLib.nsh

这个plugin是nsis下载后安装包本来就有的。目前看来如果要使用if-else我们需要用到这个plugin。

####SimpleSC

可以用来启动停止一个service
```
SimpleSC::StartService ${TOMCATSERVICE}
SimpleSC::StopService ${TOMCATSERVICE}
```

####nsODBC

可以用来添加odbc数据库数据源
```
nsODBC::AddSysDSN "PostgreSQL Unicode" "DSN=" "Database=" "server=" "port=" "Username=" "Password="
nsODBC::RemoveSysDSN "PostgreSQL Unicode" "DSN="
 ```

####VersionInfoParser 

可以用来处理软件版本的问题

`VersionInfoParser::checkDepends "JavaJDK (>= 1.7)"`

####textreplace

文字替换
 ```
${textreplace::ReplaceInFile} "file1" "file2" "要替换的内容" "想替换成什么呢" "/S=1 /C=1 /AO=1" $6
${textreplace::Unload}
 ```

####nsdialog

在自定义页面上定义简单的对话框
```
Function nsdatabasePage
    nsDialogs::Create 1018
	Pop $DialogValue
	${If} $DialogValue == error
		Abort
	${EndIf}
	${NSD_CreateLabel} 0 0u 100% 10u "Pleasse input the parameters for the database LemoineGDB in your computer..."
	Pop $DialogValue
	${NSD_CreateText} 0 30u 50% -120u "pulsedb"
	Pop $server
Function nsdatabasePage	
Function nsdatabasePageLeave

	${NSD_GetText} $server $3
FunctionEnd
```
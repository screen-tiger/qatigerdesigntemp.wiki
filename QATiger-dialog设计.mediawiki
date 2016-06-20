==== 非主窗口设计 ====
a common dialog style should be exist for all kinds of dialog, these dialog not include the main windows, but are other dialogs, like settings, etc... 

===== dialog in QATiger =====
following dialog need to be designed. 

# "Catch bugs”
# "Take screen shot"
# "Settings"
# "About QATiger"

please note that  ""Playback screen video" is a separate program instead of a dialog. 
<br>

a common dialog design, using eclipse's dialog as UI design example :<br>

margin: 
*上部title area,高68 
** 最右边可选image 75x66 ,例如 [[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/rightpic_75x66.png]]
** image 的背景图片，新作image可以在此背景上做。 

*中间部分四周margin ， 左右16， 上部12 ， 下一般留 50没有任何东西
*底部。 高46 
** button上 11， 下 13 ，右13. 如多个button，中间为6 
** help button, 左13，下9，上5 大小 32x32

一个commondialog的例子：<br>
[[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/commonDialog2.png]]
<br>



===== 导出bug =====
上方文字：
* 粗体: Export screen videos to report bugs 
* 一般：Before export, select starting and ending frame potion 
* 图片：[[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/debug_wiz.png]]
* 下方button：   "Close"

contents:<br>
*row 1:    label "start:" , dropdownlist to select 
*row 2:    label "end:  " , dropdownlist to select
*row 3:    button "Export"

===== take screenshot =====
上方文字：
* 粗体: Take a snapshot at current screen   
* 一般：Choose one type of snapshot first  
* 图片：[[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/page.png]]
** this picture is just background with no detail, will create one later on 
* 下方button：  "OK" , "Close"
** once user click "OK" button, will add the screenshot. 
contents:<br>
*row 1:    label "Write description:(optional)" ,  
*row 2:    a big text area for input description. (with h and v scroll if user input a lot. )


===== Delete all recorded contents=====
A confirm dialog which opened, whether user will delete all contents in the recording directory.<br>
If user choose "OK",then delete all. if choose "Cancel" then do nothing 


===== Settings =====
Settings dialog will be based on common dialog . <br>

上方文字：
* 粗体: Change the settings    
* 一般： 
* 图片：[[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/page.png]]
** this picture is just background with no detail, will create one later on 
* 下方button： "Close"
contents:<br>
整个风格类似
* [[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/commonDialog.png]]
** 每个tab代表一类setting
** tabs： Recording ，File Storage 

Recording里面可以选择 录制速度<br>
<br>
file storage 里面可以选择recording 存储路径
<br>





===== About QATiger =====
"About QATiger" dialog will be based on common dialog . <br>

上方文字：
* 粗体: About this software    
* 一般：
* 图片：[[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/page.png]]
** this picture is just background with no detail, will create one later on 
* 下方button： "Close"
contents:<br>
整个风格类似
* [[https://github.com/screen-tiger/qatigerdesigntemp/blob/master/todo/commonDialog.png]]
** 每个tab代表一 个相关界面
** tabs： "About" ，"License", "Next Version", "QATiger Community"

"About" Tab, 显示QATiger图片，并且当前的license类型和日期 
<br>
其中 "License" 为现在的about窗口内容
<br>

其他设计中 
<br>




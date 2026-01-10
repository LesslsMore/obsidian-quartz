编程时经常需要通过 程序 打开文件夹，有时安装时没注意选上添加到右键菜单，又不想重新安装，有什么方法？

之前教程都是改注册表有点繁琐，这里利用开源的 windows 右键管理软件，可以快捷简单的添加。
### 右键菜单管理
下载这个 win开源的菜单管理软件

https://github.com/BluePointLilac/ContextMenuManager

![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/20250419105842.png)

打开选择 `文件夹` 或 `目录`，点击新建一个菜单项目，类型选择 shell，名称 `Open Folder as VSCode Project`

保存后，如图点击更改命令

![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/20250419110111.png)

查到 vscode exe 程序，按照如下格式填写

```js
"D:\Program Files\Microsoft VS Code\Code.exe" "%1"
```

idea、trae 也是类似

```js
"D:\Program Files\JetBrains\IntelliJ IDEA 2024.1\bin\idea64.exe" "%1"

"D:\Program Files\Trae\Trae.exe" "%1"
```
在菜单图标，选择更改图标，会自动匹配当前 exe 程序的图标

之后在文件夹右键，就有刚刚配置的菜单，点击便可打开项目
### regedit 右键菜单
这里附加一下安装过程中选上添加到右键菜单，和注册表添加方法

[右键菜单加入用VSCode打开文件和文件夹](https://zhuanlan.zhihu.com/p/428704111)

[如何把Open Folder as PyCharm Project添加到右键菜单](https://zhuanlan.zhihu.com/p/462550594)

Open Folder as Pycharm Project

```js
计算机\HKEY_CLASSES_ROOT\Directory\Background\shell
计算机\HKEY_CLASSES_ROOT\Directory\shell

D:\Program Files\JetBrains\PyCharm 2022.3.3\bin\pycharm64.exe



"D:\Program Files\JetBrains\PyCharm 2025.2.1.1\bin\pycharm64.exe" "%1"
```
### win11 右键菜单变 win10
https://www.sordum.org/14479/windows-11-classic-context-menu-v1-1/

## 赞赏

如果觉得有价值，赞赏当然最好了，转发分享也不错

![](https://raw.githubusercontent.com/LesslsMore/blog-img/master/picgo/%E8%B5%9E%E8%B5%8F.png)



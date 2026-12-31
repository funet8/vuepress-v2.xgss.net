我安装完Windows11系统之后的操作

# 前言

重装时间： 2026-11-28

系统配置：

最近公司的办公电脑越来越卡，系统也越来越慢，把原来的WIN11的系统重装了一下，现在就是一个完全干干净净的系统，

借着这个机会来记录一下我的 Window11 系统的 相关的一些配置。

# 一、系统激活

开源地址： https://github.com/massgravel/Microsoft-Activation-Scripts

PowerShell（推荐）

打开你的 Windows，右键单击 Windows 开始菜单并选择 PowerShell 或终端（不是 CMD）。复制并粘贴如下代码，然后按回车键。

```
irm https://get.activated.win | iex
```



## 遇到报错

![img](https://imgoss.xgss.net/picgo-tx2026/QQ_2026-11-28_16-46-28.png?tx)

## 关闭实时保护

```
临时关闭实时保护（最简单，推荐优先试这个）

1. Win+i 打开【设置】→【隐私和安全性】→【Windows 安全中心】→【病毒和威胁防护】
2. 点【管理设置】
3. 先关闭 **篡改保护（Tamper Protection）**（很关键，不开这个没法关掉实时保护）
4. 再把【实时保护】切换成关闭
```



按照屏幕上的说明轻松完成激活过程。

![image-20240706151840211](https://imgoss.xgss.net/picgo/image-20240706151840211.png?aliyun)

# 二、启动administrator账号

由于安装的时候没有启动administrator账号，需要启用管理员账号

使用命令提示符

  1. 打开开始菜单，搜索“命令提示符”并右键点击“以管理员身份运行”。

  2. 在命令提示符窗口中，输入以下命令并按下回车键：

     ```
     net user administrator /active:yes
     系统会显示“命令成功完成”的提示，表示管理员账户已经成功激活。
     ```

  3. 重新启动电脑，登录界面将会出现管理员账户选项。

  4.  在控制面板把旧的账号删掉，administrator设置密码

![img](https://imgoss.xgss.net/picgo-tx2026/QQ_2026-11-28_16-55-28.png?tx)

# 三、磁盘管理

DiskGenius 进行磁盘分区的操作。

基础配置：

1.把桌面、下载等常用文件夹移动到非C盘系统盘



# 四、Windows 更新



![img](https://imgoss.xgss.net/picgo-tx2026/QQ_2026-11-28_17-05-25.png?tx)

# 五、安装常用软件

把桌面迁移到E盘



## 聊天软件 or 办公

workbuddy

火绒

下载workbuddy，让workbuddy帮我安装常用的软件

```
帮我的电脑下载并且安装如下的软件，软件要从官方下载
chrome浏览器
火狐浏览器
360浏览器
微信
QQ
钉钉
搜狗输入法（并且删除电脑自带的默认输入法）
百度网盘
阿里云盘
夸克网盘
迅雷
PotPlayer
foxmail
WPS
把安装软件放到这个目录：E:\360data\重要数据\桌面\soft-2026-11-03
如果软件可以修改安装目录，把安装到这里：D:\Program Files
搜狗输入法（并且删除电脑自带的默认输入法）

```



再次重装系统

```
查看这个目录的软件： E:\360data\重装系统软件-2026-12-02\soft-2026-11-03\常用软件包

再安装这些软件，如果软件可以修改安装目录，把安装到这里：D:\Program Files

搜狗输入法（删除电脑自带的默认输入法，改成搜狗输入法）



```



安装腾讯全家桶

```
帮我的电脑下载并且安装如下的软件，软件要从官方下载
腾讯文档
微信开发者工具
ima
CodeBuddy
把安装软件放到这个目录：E:\360data\重装系统软件-2026-12-02\soft-2026-11-03\腾讯全家桶
如果软件可以修改安装目录，把安装到这里：D:\Program Files
```





## 编程软件

```

编程软件
帮我的电脑下载并且安装如下的软件，软件要从官方下载
cc-switch
git
VS Code
nodepad++
Cherry-Studio

安装：tiny-rdm，github地址： https://github.com/tiny-craft/tiny-rdm



绿色版：
BCompare
SwitchHosts （导入远程地址）
Navicat
vnc viewer
SecureCRT
python3.10

把安装软件放到这个目录：E:\360data\重要数据\桌面\soft-2026-11-03

```



## FlashFXP

拷贝文件夹即可

## Tiny RDM

安装软件之后、导出、导入数据





git   https://git-scm.com/  配置ssh秘钥

```
  git命令行界面：
  git config --global user.name "your_github_username"
  git config --global user.email "your_github_email"

在旧电脑上把秘钥复制到新电脑上。
  cd 
  cd .ssh
  cat id_rsa.pub   # 把本机的公钥填到gitee和github中，实现免密码登录。
  cat id_rsa

测试clone一个私有的仓库
```

  vscode设置中文：

  ```
   安装之后打开软件 ，CTRL+SHIFT+P 搜索 “configure language”
  
  在弹出的搜索框中输入【configure language】，然后选择搜索出来的【Configure Display Language】
  
  ```



## 安装大模型



## 安装typora



## 修改软件的配置

### 微信

微信的文件管理路径，把旧电脑中的文件拷贝过来，聊天记录依然还在。

![image-20240711140237497](https://imgoss.xgss.net/picgo/image-20240711140237497.png?aliyun)

# 浏览器

### Chrome浏览器，登录账号同步信息

### 火狐浏览器，登录账号同步信息

下载插件 foxyproxy，导出、导入数据



### 360浏览器，登录账号同步信息

# mysoft 目录的软件，免安装

之前收集的免安装、或者开源的软件都会放到这个目录

- [x] Photoshop

- [x] BCompare

- [x] FlashFXP.exe

- [x] OfficeBox官方绿色版

- [x] scrcpy

- [x] v2（敏感）rayN

- [x] 格式工厂

- [x] Tiny RDM （导出旧数据，导入数据）

  软件自带导出导入功能。




## 后台登录



备注：

由于阿里云换了浏览器登录账号，需要使用手机号或者刷脸验证，这时候就要从旧的电脑导出cookie导入到新的电脑浏览器中

使用火狐浏览器的cookie-editor在阿里云的登录页导出cookie，再在新电脑的浏览器中导入cookie。




# 文件同步

- [x] FreeFileSync  https://freefilesync.org/ 定时将重要文件夹备份到移动硬盘，添加定时任务

  

- [x] 连接 共享

  ```
  \\192.168.1.10\落地页资源共享
  输入用户名和密码
  用户名： www
  密码: ****
  
  \\192.168.1.50\技术部
  
  账号：*****
  密码：******
  
  ```

  

  

  

  ## 安装SecureCRT 9.0 并且导入数据

# 文档编辑

Typora+PicGo+GitHub或gitee实现md自带图床

## 



- [x] Typora+PicGo  配置图床并且可以上传图片到云端。  https://g.xgss.net/software/Typora_PicGo_Gitee_markdown_pic.html

  主题设置： 打开Typora，文件->偏好设置，路径为：C:\Users\用户名\AppData\Roaming\Typora\themes


# 其他软件

## VMware

打开现有的虚拟机

windows加密

![img](https://imgoss.xgss.net/picgo-tx2026/QQ_2026-11-30_16-03-08.png?tx)

我把凭据写在虚拟机的描述里面了！ 询问豆包：

### 可行办法（不用开机，直接读 vmx 文本）

1. 关闭 VMware 软件
2. 打开路径：`D:\VMware\windows11\Windows 11 x64.vmx`
3. 右键这个 `.vmx` 文件，用记事本 / VS Code 打开
4. 在里面找这一行：

annotation = "硬盘加密： L7HAjftshk29Yu16Th0q|0D|0A"

密码是：L7HAjftshk29Yu16Th0q

## Navicat

安装软件、导入导出数据

但是分组无法导出





- [x] Nox 或 MuMu

- [x] Billfish 和 Eagle（收费）  https://www.billfish.cn/

- [x] PotPlayer   http://potplayer.tv/?lang=zh_CN

- [x] Adobe Reader

# 删除自带输入法

点击开始菜单，打开设置。
在设置中找到并点击“时间和语言”。
在“时间和语言”菜单中，点击“语言&区域”。
在语言选项中，找到你想要删除的输入法，点击其右侧的三个点，然后选择“删除”。
如果你电脑只有一个输入法，需要先添加一个其他的输入法，然后再删除不需要的输入法。

# 添加一个网络

由于需要管理一个网关（IP: 192.168.10.100），内网的IP段是192.168.1.1/24， 所以需要添加一个ip 192.168.10.251

网络连接

![image-20240711181045705](https://imgoss.xgss.net/picgo/image-20240711181045705.png?aliyun)



![image-20240711181120390](https://imgoss.xgss.net/picgo/image-20240711181120390.png?aliyun)


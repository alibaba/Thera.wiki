# 欢迎使用Thera
![](https://img.alicdn.com/tps/TB1meI7OVXXXXXcXXXXXXXXXXXX-1024-460.png)

Thera是一个集合多个动态语言进行无线开发的研发工具，它主要支持[weex](https://weex-project.io/).luaview.react native等。这个项目是由志愿者共同管理、规划、研发的开源项目。这个项目的发起者是阿里巴巴天猫技术部，我们欢迎更多的朋友贡献想法、代码和文档。我们希望认识更多的贡献者。

## 如何使用Thera进行开发动态语言开发
在主流的动态语言开发上，我们会选择主流的React Native、weex等，在Thera上我们首先选择的语言是weex，以下是Thera的实用feature

* **Project** (on the left): 在创建完毕一个project后，可以在左侧栏目浏览该project上的全部文件.结构大致为主要文件、描述文件、测试用例和资源文件
* **编辑** (in the middle): 对编辑的支持除了有**hint**、**Content Assist**、**grammar**等基础功能外，还有**fast find**、**key location**等
* **property list** (on the right): 所有运行时环境下的动态组件属性所见即所得
* **console** (on the down): 对控制台的支撑有**logcat**、**debugger**、**watcher**

除此之外还有
* **Performance** : 性能分析表达结合各种图形有**FPS**、**内存**、**load time**等
* **Team work** : 结合了测试工具与云服务，**自动化测试**、**mock数据**、**云模板代码**等

![Alt text](https://img.alicdn.com/tps/TB1XIklOVXXXXb_apXXXXXXXXXX-1903-1133.png)

----

## 快速上手
结合图文视频介绍一下Thera的快速上手工作，简单介绍从创建一个Project到运营在虚拟机或真实环境上。

### STEP 1 - 快速创建一个Project:
如以下视频所示

[![Little red ridning hood](https://gw.alicdn.com/tps/TB1PbIiOVXXXXblaFXXXXXXXXXX-1223-674.png)](http://v.youku.com/v_show/id_XMjU1MTM4OTUwMA==.html "Create a project - Click to Watch!")

* Thera安装完毕后, 点击**Start a new Thera project for Weex**创建一个weex project
* 设置**Project Name**，请符合文件名命名规范，如果创建成功将会生成一个与project name一致的.we文件（默认）
* 设置**Project Location**,选择目标存放的project的物理路径

`值得注意的是，存放目录时需要注意文件访问权限，否则在创建project会遇到创建失败的现象。创建成功后window左侧栏列表中可以看到创建过的project，如果想删除project请直接删除物理文件夹`

创建完毕后会生成相应的资源文件，Thera推荐的目录结构和文件形式是，以project name为名字的主要.we文件，mock.json是本地mock数据文件用于单元测试，在运行时会生成一个build目录，其中会有相应的.js和相关的资源文件是与后台服务相关，请忽略。

### STEP 2 - 编辑与运行:
如以下视频所示
[![Little red ridning hood](https://img.alicdn.com/tps/TB1gzoyOVXXXXb4XVXXXXXXXXXX-1223-674.png)](http://v.youku.com/v_show/id_XMjU1MTM5MDA1Ng==.html "编辑 - Click to Watch!")

* Thera有自动提示上下文，将配合相关代码段或关键字调出快速编辑提示key
* Thera的语法系统在编辑环境下，有高亮、行号、间距等
* Thera的wehint是静态语法编译分析主要手段

`以上各种功能是对应文件类型自动匹配，所以请在创建文件时选择正确的文件类型后缀，比如：xxx.we`

文件编辑完毕后，别忘记了保存。


### STEP 3 - 运行时环境:
如以下视频所示
[![Little red ridning hood](https://img.alicdn.com/tps/TB1qSMFOVXXXXbRXVXXXXXXXXXX-1223-674.jpg)](http://v.youku.com/v_show/id_XMjU1MTM5MTU4NA==.html "run time - Click to Watch!")

* 运行时环境下，采用了真实的native环境，当运行时会直接采用本机的虚拟机环境自动安装与运行了**oreo preview**进行加载动态代码运行效果
* 在运行时会占用本机**7001端口**，在后台会运行一个**oero server**来保证虚拟机与ide间的信息互通
* 所有的运行时**变量、属性、性能指标**都是以当前虚拟机环境为准（如果使用真实设备作为运行时设备调试则同上）

> <font color=#e3170d size=3>请保证本机有可用虚拟机，建议安装xcode后尝试运行一次虚拟机是否可用。注意单独安装完毕xcode且不运行一次，无法确保虚拟机是否可用，因为苹果公司要求在xcode安装完毕后需要用户check一系列的协议，请完成这些流程</font>

IDE运行时，联调设备只能有一台。

----


## 安装与二次开发
#### 所依赖的子项目
 [TheraPackages](https://github.com/TheraPackages)

#### 支持 macOS
下载地址 [Thera release](https://github.com/alibaba/Thera/releases)

#### 支持Windows & Linux
目前还在开发中，很快将会推出.

#### 对Vue的支持
目前还没有对Vue进行支持，请注意使用.we是旧的we语法，而不是.vue文件的vue语法。将在下个里程碑支持.vue



## PMC Members & Committers
* Dean Wu(xiaoshu.wb at tmall.com)
* Deng Xu(dennis.dx at tmall.com)
* GUO Miaoyou(miaoyou.gmy at tmall.com)
* LIN Xueqiu(xueqiu.lxq at tmall.com)
* HU Chun(shiji.hc at tmall.com)


## License
[MIT](http://gitlab.alibaba-inc.com/project-falcon/Thera/blob/develop/LICENSE.md)

## 问题与解答
[传送门](https://github.com/alibaba/Thera/wiki/F&Q)


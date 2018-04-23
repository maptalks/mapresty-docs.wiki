# 安装

mapresty的安装非常简单，只需要从[此处](https://github.com/MapTalks/mapresty/releases)下载压缩包，
并解压到想安装的目录即可。

压缩包中附带了平台相关的JRE和Node.js。

假设安装的目录是`C:\mapresty`，那么可以将`C:\mapresty\bin`也加入系统路径。
之后即可直接在CLI里运行`mapresty [command] <args>`来操作MapResty。

# 获取SID
## linux
```shell
$ cd /opt
$ unzip /path/to/mapresty-v0.4.0.zip
$ /opt/mapresty/bin/mapresty sid
```

# 运行

`mapresty`命令用法：

## 运行目录初始化

运行目录存放了`mapresty`所需的配置文件、示例数据、www服务的静态资源(例如客户端地图程序maptalks.js)等。

```bash
$ mapresty init /path/to/instance
```

初始的运行目录结构如下：

{% highlight bash %}

    $ tree /path/to/instance
    .
    |- www
    |   |-maptalks.js
    |   |-maptalks.css
    |   |-images+
    |- db
    |   |-default.db
    |- logs
    |- tile
    |   |- sample
    |- config.json
{% endhighlight %}

在进行一些[配置](configuration.html)之后，即可运行服务程序了。

## 前台运行
在当前终端中运行服务程序。可以`Ctrl-C`终止服务程序。
```bash
$ mapresty run /path/to/instance/config.json
```
前提运行没问题后, 可以用[supervisord](http://supervisord.org/)等来管理mapresty进程.

# 服务
(不推荐)

可以把一个instance安装为系统服务。

以下命令需要管理员权限。

## 安装服务

```bash
$ mapresty install /path/to/instance/config.json
```

## 删除服务

```bash
$ mapresty uninstall /path/to/instance/config.json
```

## 启动服务

```bash
$ mapresty start /path/to/instance/config.json
```

## 停止服务

```bash
$ mapresty stop /path/to/instance/config.json
```

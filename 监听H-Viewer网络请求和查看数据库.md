# 通过chrome来查看android数据库。

#### 我在0.10.1 引入了Facebook推出的[Stetho](http://facebook.github.io/stetho/) 

#### 可以通过chrome对应用进行调试 

##### 方法：
1. 手机开启USB调试并连接上电脑
2. 运行App,
3. 打开Chrome输入`chrome://inspect/#devices` 

![](http://facebook.github.io/stetho/static/images/inspector-discovery.png)

4. chrome会检测app，点击`inspect`进入查看页面 

![](http://facebook.github.io/stetho/static/images/inspector-sqlite.png)

5. 在`Resources`下的`Web SQL`是数据库  

![](http://facebook.github.io/stetho/static/images/inspector-network.png)

6. 可在`Network`标签下查看截获的网络请求 
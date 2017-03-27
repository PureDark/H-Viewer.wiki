# 通过chrome来查看android数据库。

#### 我在0.10.1 引入了Facebook推出的[Stetho](http://facebook.github.io/stetho/) 

#### 可以通过chrome对应用进行调试

##### 方法：
1. 手机开启USB调试并连接上电脑
2. 运行App,
3. 打开Chrome输入`chrome://inspect/#devices` 

![](http://upload-images.jianshu.io/upload_images/1314924-bdcd9467d4c5e2ed.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

4. chrome会检测app，点击`inspect`进入查看页面 

![](http://upload-images.jianshu.io/upload_images/1314924-a2c37f9c2afde97e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

5. 在`Resources`下的`Web SQL`是数据库  

6. 可在`Network`标签下查看截获的网络请求 
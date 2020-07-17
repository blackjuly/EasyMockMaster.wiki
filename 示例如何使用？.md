# 示例如何使用？
## Remote模式
### 准备工作
1. 搭建前需要启动一个easymock,建议可以使用docker版快速搭建 [docker版easymock](https://hub.docker.com/r/easymock/easymock)
2. clone下来的app工程

### Easymock端准备工作

登录进入easymock主界面

进入示例工程
创建两个接口

> get  v3/life/suggestion.json

> get  v3/weather/now.json 

![readywork](./images/easymockreadyforwork.PNG))

返回内容可以随意填写

![callback](./images/callbackdata.PNG)


之后在工程中填写对应的easymock信息，主要就是将，代码中的init传入的值，替换掉即可
```java
public class DemoApplication extends Application {
     public static  String baseIp ="http://192.168.99.101:7300/";
    public static  String userId = "demo";
    public static String password = "123456";
    public static  String mockDataProjectId = "5ed35eb2fc1c1f00166fa061";
    @Override
    public void onCreate() {
        super.onCreate();
        EasyMockHelperApplication.init(this, userId, password, baseIp, mockDataProjectId
                , "http://192.168.99.101:7300/mock/5ed35eb2fc1c1f00166fa061/example"
                // 传入url的通用的分隔符
                , new UrlMatcher.SplitterUrlMatcher("v3")
        );
        EasyMockHelperApplication.logOutPut(true);
        public static  String baseIp ="http://192.168.99.101:7300/";
    public static  String userId = "demo";
    public static String password = "123456";
    public static  String mockDataProjectId = "5ed35eb2fc1c1f00166fa061";
    @Override
    public void onCreate() {
        super.onCreate();
        EasyMockHelperApplication.init(this, userId, password, baseIp, mockDataProjectId
                , "http://192.168.99.101:7300/mock/5ed35eb2fc1c1f00166fa061/example"
                // 传入url的通用的分隔符
                , new UrlMatcher.SplitterUrlMatcher("v3")
        );
        EasyMockHelperApplication.logOutPut(true);
        NewWorkManger.init();
    }
    }
}
```

### app使用展示

#### 正常app的情况
首先，看一下我们的示例app的正常下的一个情况

![normal](./images/normal.gif)

正常情况下，我们的app是有两个接口
* 一个获取的正常几个城市天气预报
* 一个是获取几个城市的生活指数

#### Mock模式

##### 单一接口Mock

先上效果

![singlemock](./images/singlemock.gif)

可以看到，app首先可以正常获取任意的接口数据，接下来，我们打开 **mock工具的界面**的选中**mock数据**打开mock接口列表，将"天气接口"选择mock掉，此时回到app的界面，mock工具实现了以下的效果

* 天气接口被返回数据被替换成了 mock的数据
* 生活指数接口不受任何的影响，即mock和实际接口可以混合使用

最后，在mock接口的列表中，将其选择mock的接口关闭掉，则接口可以正常获取数据，至此Mock功能就展示完毕

##### 全部接口Mock

在上面的操作界面，进入到Mock接口列表，勾选全选即可......

##### mocK数据录制

首先，我们看一下我们的easymock后台界面的原始数据的样式

![original](./images/originaljson.PNG)

接下来，我们看一下，当我们好不容易造了一个真实数据，我们想把这个json的保留在easymock中，以方便我们后期反复使用，我们的工具可以提供怎样的帮助：

![mockrecord](./images/mockrecord.gif)

我们做了以下操作：
1. 查看真实接口数据，开启mock查看当前mock数据保存内容
2. 关闭mock接口，开启mock录制功能
3. 获取真实接口数据
4. 将真实数据内容同步到easymock服务中

所以，当我们录制完成后，我们的mock接口内容就变成了这样

![afterrecord](./images/afterrecord.PNG)

**注意：**
1. 同一个接口，开启mock功能，则record功能就失效了，不会将mock数据再录制到其中
2.不同接口，一个开启mock,另一个没有开启还是可以继续录制的！！！！
## local模式

### 快速体验

想快速体验的同学，可以直接下载[local-mock-app.apk](https://raw.githubusercontent.com/blackjuly/EasyMockMaster/master/app-mock-debug.apk)

### 调试查看代码

有些同学，可能只想看看代码实现，而又不想搭建easymock的后台，所以大家可以clone下代码后,选择激活 **mockDebug** 模式

![varinat](./images/variant.PNG)

点击运行，即可直接体验到运行后的app；无需配置任何其他内容.....


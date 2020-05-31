# UrlMatcher
背景：
由于我们是想构建一个Mock url和 真实url互相替换的功能；所以，我们需要知道url在Mock系统中和真实系统中Url的对应关系,所以设定了这样一个 **UrlMatcher**
例如：

真实路径：
> https://api.seniverse.com/v3/weather/now.json

mock路径：
> /mock/5ed35eb2fc1c1f00166fa061/example/v3/weather/now.json

我们的思路就是将两段url的v3后面的内容截取出来进行匹配，相同则可以将该url进行替换，当然这个已经提供好了默认实现**SplitterUrlMatcher **

```java
class SplitterUrlMatcher implements UrlMatcher {
        private  String splitter;

        public SplitterUrlMatcher(String splitter) {
            this.splitter = splitter;
        }
        @Override
        public boolean isUrlEquals(Request originalRequest, MocksResponse bean) {
            if (!methodMatch(originalRequest, bean)) {
                return false;
            }
            //不包含切割符号，则直接匹配为错误
            if (!bean.getUrl().contains(splitter) ) {
                return false;
            }
            String path = originalRequest.url().url().getPath().split(splitter)[1];
            String beanUrl = bean.getUrl().split(splitter)[1];
            return path.equalsIgnoreCase(beanUrl);
        }

        @Override
        public String splitter() {
            return this.splitter;
        }


    }
```
所以，我们在初始化时,直接将分割符**V3**传入其中即可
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
        NewWorkManger.init();
    }
}

```





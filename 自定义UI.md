#### `SDK`中对外提供的界面修改`API`都封装在以下接口中：

1.新闻列表（NewsView）；

2.新闻详情页（NewsDetailView）；


#### 对应的监听器接口

1.新闻列表（NewsFragmentListener）；

2.新闻详情页（ReadNewsActivityListener）；

具体开放的`API`可以自行查看对应的接口类；

#### 调用详情页提供的API为示例，如下：

1.创建监听类并实现ReadNewsActivityListener接口；
``` java
public class MyRaedListener implements ReadNewsActivityListener {
  @Override
  public void getReadNewsView(Activity activity, NewsDetailView view) { ... }
}
```

2.SDK初始化的时候设置监听器，用于获取详情页对应的`View`；
``` java
public class App extends Application {
  
  @Override
  public void onCreate() {
    TtcClient mClient = new TtcClient.Builder()
        .setReadNewsActivityListener(new MyRaedListener())// 设置详情页监听器
        //.setNewsFragmentListener(new MyNewsListener())// 设置新闻列表监听器
        .build();
    TtCloudManager.init(this, mClient);  
  }

}
```

3.设置完成后在`MyRaedListener`回调函数中获取了`NewsDetailView`实例后，继而调用`SDK`提供的API
``` java
public class MyRaedListener implements ReadNewsActivityListener {
  
  @Override
  public void getReadNewsView(Activity activity, NewsDetailView view) {
    // 如果是带评论的详情页
    if (view instanceof ReadNewsView) {
      ReadNewsView readNewsView = (ReadNewsView) view;
      // 设置导航栏颜色
      readNewsView.setToolBarBackgroundColor(xxx);
      ...
      
    }
  }

}
```

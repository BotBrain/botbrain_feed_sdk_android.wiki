## 1.添加gradle引用
在 project 下的 build.gradle 中添加
```
allprojects {
  repositories {
    jcenter()
      // 添加私服地址
      maven { url 'https://dl.bintray.com/luguoqiang/maven' }
  }
}
```

```
compile 'ai.botbrain.ttcloud.lite:libraryTtc:1.4.0-alpha-9'
```

## 2.设置Manifest
```
<application
  .../>
  <meta-data android:name="TTC_APPID" android:value="申请的AppId" />
<application>
```

## 3.设置Application
```
public class XXApplication extends Application {
  
  @Override
  public void onCreate() {
    ...
    TtCloudManager.init(this);
  }

}

```

## 4.设置Activity
``` java
***

...
  private IndexFragment mNewsIndexFragment;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    ...
    
    mNewsIndexFragment = BotBrain.newInstance().getNewsFragment();
    if (!mNewsIndexFragment.isAdded()) {
      FragmentManager fragmentManager = getSupportFragmentManager();
      FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();
      fragmentTransaction.add(R.id.container, mNewsIndexFragment);
      fragmentTransaction.commit();
    }
  }
...
```






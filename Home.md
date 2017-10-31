### 自定义样API及回调设计
@[##BotBrain]

[toc]

---

#### 1.支持修改的样式
需求：
1.用户自定义那些频道
2.用户可订阅作者
3.开发者设置广告
4.内容列表显示广告标签
5.设置搜索热词
6.自定义状态拦颜色
7.用户行为支持回调，提供文章的基本摘要信息

Android/IOS 端认领的需求：
1.开发者设置广告
2.内容列表显示广告标签
3.自定义状态拦颜色
7.用户行为支持回调，提供文章的基本摘要信息

----

#### 2.结构设计
对外提供自定义样式`Api`方式及回调设计：
`SDK` 中一共包含三个页面：首页（`IndexFragment`）、搜索页（`SearNewsActivity`）、新闻详情页（`ReadNewsActivity`）。

不管是 `Fragment` 或是 `Activity` 都是一个 View ，集成 `SDK` 开发者首先获取 `Fragment` 或 `Activity` 对应的实例，三个页面中自定义样式的所有 Api 封装到各自的 `Fragment` 或 `Activity` 中。获取实例后自由的调用对应的 `Api` 实现自定义样式。以下示例来说明如何使用 `Fragment` 和 `Activity` 中的自定义样式的 Api 。

面向接口编程

**示例：（修改新闻详情页样式）调用ReadNewsView中的修改样式 Api：**
修改样式简单而言就两步：
- 初始化`SDK`的时候去设置要修改页面的监听器；
- 接收到回调的`ReadNews`的实例后，调用里面封装的`API`就可以自由修改样式了；

下面以新闻详情页为示例进行举例说明：

``` java
// 1.在 Application 初始化 SDK 的时候去设置 ActivityLoaderListener
TtcClient client = new TtcClient.Builder()
    .setLogEnable(false)
    .setReadNewsActivityListener(new MyReadNewsActivityListener())
    .build();
TtCloudManager.init(this, client);

// 2.定义 MyActivityLoaderListener 实现 ActivityLoaderListener 接口
// 获取到 ReadNewsView 后可以自由修改样式
public class MyReadNewsActivityListener implements ReadNewsActivityListener {
  
  @Override
  public void getReadNewsView(Activity activity, ReadNewsView view) {
    /** 设置导航栏背景颜色 */
    view.setToolBarBackgroundColor(activity.getResources().getColor(R.color.color_e19797));
    /** 设置导航栏返回图标 **/
    view.setToolBarNavigationIcon(R.drawable.ic_time_to_leave_black_24dp);
    /** 设置导航栏右侧菜单 **/
    //activity.setToolBarInflateMenu(R.menu.menu_tip);
    /** 设置导航栏标题颜色 **/
    view.setToolBarTitleColor(activity.getResources().getColor(R.color.colorPrimary));
  }
  
  ...
}
```

---

#### 3.修改样式 API 设计
面向接口开发，所有提供的`api`都封装到接口类中。

注意修改颜色参数设置：
```
getResources().getColor(R.color.tpp_color_red)
```
##### 3.1 新闻首页（NewsView）
自定义样式对外提供 Api 设计：以原生控件中api命名规范为标准
``` java
public interface NewsView {
  
  void addCustomView(View view);//在轮播图下添加自定义view
  
  // 滑动标签Style修改
  void hideTabLayout();//隐藏滑动标签控件；
  void setTabLayout_MODE_FIXED();//设置滑动标签滑动模式；
  void setTabLayoutMaxItemCount(int maxNum);//设置滑动标签最大个数；
  void setTabBackground(int resId);//设置滑动标签背景颜色
  void setTabTextSize(int normalSize, int selectedSize);//设置滑动标签选中时字体大小，和未选中时字体大小
  void setTabTextColors(int normalColor, int SelectedColor);//设置滑动标签选中时字体颜色，和未选中时字体颜色
  void setTabLayoutHeight(int height);//设置滑动标签高度(dip单位)
  void setTabSpace(int space);//设置滑动标签间隔(dip单位)
  void setTabIndicatorHeight(int height);//滑动菜单指示器的高度高度为0，即隐藏(dip单位)
  void setTabIndicatorColor(int resId);//滑动菜单指示器的颜色
  void setTabTextAppearance(int resId);//设置滑动菜单tab外观
  
  // 提示Style修改
  setTextTipSuccess(String part1, String part2);// 设置推荐成功后提示语
  setTextTipFail(String tip);// 设置推荐失败提示语
  setTextTipEmpty(String tip);// 设置无更新提示语
  setTipBackground(int color);// 设置推荐提示背景
  
  setTextSizeAdapterTitle(16);//设置数据流中字体大小(sp单位)
  setTextSizeAdapterDes(18);//设置数据流中描述字体大小(sp单位)
}
```

##### 3.2 新闻详情页（ReadNewsView）
``` java
/**
 * 修改新闻详情页的接口类.
 **/
public interface ReadNewsView {
  void setToolBarBackgroundColor(int color);//设置导航栏背景颜色
  void setToolBarBackgroundResource(int resid);//设置导航栏背景图片
  void setToolBarNavigationIcon(int resid);//设置导航栏返回图标
  void setToolBarInflateMenu(int resid);//设置导航栏右侧菜单
  void setToolBarTitleColor(int resId);//设置导航栏标题颜色
  
  void hideCommentView();//隐藏评论功能
  void setLikeImageRes(int undoneResId, doneResId);//设置点赞icon(点赞前icon,点赞后icon,大小建议24*24dp);
  void setShareImageRes(int resId);//设置分享icon
  
}

```

##### 3.3 搜索页面（SearchNewsView）
``` java
public interface SearchNewsView {
  void setToolBarNavigationIcon(int resId);//设置导航栏返回图标
  void setToolBarBackgroundColor(int resId);//设置导航栏背景颜色
}
```


-----

#### 4.回调设计
##### 4.1 新闻首页回调信息
``` java
/**
 * Description：新闻首页回调信息
 * Creator: Created by peter.
 * Date: 2017/10/31.
 */
public interface NewsFragmentListener {
  // 获取NewsView 用于修改样式
  void getNewsView(Activity activity, NewsView view);
  // 在新闻列表中添加的自定义view点击后回调
  void onCustomItemClick(int position, Object object);
  // 刷新操作回调的数据，用于添加数据源
  void onRefresh(int position, List<RecommendEntity.Data> datas);
  // 获取到 refreshLayout 控件后可以自由修改刷新样式
  void getRefreshLayout(RefreshLayout refreshLayout);
}
```

##### 4.2 新闻阅读页回调信息
``` java
/**
 * Description：新闻详情页中监听
 * Creator: Created by peter.
 * Date: 2017/10/25.
 */
public interface ReadNewsActivityListener {
	// 评论文章、点赞文章、分享文章支持回调，提供文章的基本摘要信息
	
    void getReadNewsView(Activity activity, ReadNewsView view);
    
    // 点赞回调
    void onClickLike(String json);
    // 评论回调
    void onClickComment(String json);
    // 分享成功回调
    void onShareSuccess(String json);
    // 评论回调
    void onComment(String json);
    
    /****** 公共部分操作导航栏回调 ****/
    // 点击导航栏的返回icon
    void onClickNavigation(String json);
    // 点击导航栏菜单
    void onClickMenuItem(MenuItem item, String json);
    
    /****** 公共部分生命周期周期回调 ****/
    void onCreate(Activity activity);
    void onStart(Activity activity);
    void onResume(Activity activity);
    void onPause(Activity activity);
    void onStop(Activity activity);
    void onDestroy(Activity activity);
    
    // 连续点击3次导航栏回调
    void onMultipleClick(Activity activity, ReadNewsView view);
 
}
```

##### 4.3 新闻搜索页回调信息
```
public interface SearchNewsActivityListener {
  void getSearchNewsView(Activity activity, SearchNewsView view);
  
  /****** 公共部分生命周期周期回调 ****/
  void onCreate(Activity activity);
  void onStart(Activity activity);
  void onResume(Activity activity);
  void onPause(Activity activity);
  void onStop(Activity activity);
  void onDestroy(Activity activity);
}
```

回调返回的`json`中字段意义
| 键          | 含义     | 备注 |
| -----       | ------  | ---- |
| articleId   | 文章Id   | - |
| summary     | 文章摘要 | 可空 |
| title       | 文章标题 | - |
| thumb       | 缩略图   | 可空 |
| url         | 文章地址 | - |


-----

#### 5.SDK对外提供的全局Api
这里封装了一些全局性的`API`行为，例如登录、注销、设置日夜间模式等等。

```
public class BotBrain {
  // 获取图文的Fragment
  IndexFragment getNewsFragment(){...}

  // 获取视频的Fragment
  IndexFragment getVideoFragment(){...}

  // 登录操作
  void login(String userId, String nickName, String avatar){...}
  
  // 注销操作
  void logout(){...}
  
  // 登录的状态(true:已登录  false:未登录)
  boolean isLogin(){...}
  
  // 打开新闻阅读页
  void openReadNews(Activity activity, String iid){...}
  
  // 打开搜索页面
  void openSearchNews(Activity activity){...}

  // 设置日间模式
  void setDayTheme(){...}
  
  // 设置夜间模式
  void setNightTheme(){...}
  
  // 获取当前的主题(return 0：日间模式    1：夜间模式)
  int getCurrentTheme(){...}
}
```

调用`SDK`者，调用示例：
```
// 例如登录操作
BotBrain.getInstance().login();
```

-----

#### 6.自定义刷新样式
为了提供更好的体验，`SDK`中的刷新模块采用了开源库`SmartRefreshLayout`。

`SDK`中提供回调方法，将`RefreshLayout`控件返回。调用`SDK`开发人员
可以任意调用`RefreshLayout`中封装的方法。

> 详情参考：
> https://github.com/scwang90/SmartRefreshLayout/blob/master/art/md_property.md

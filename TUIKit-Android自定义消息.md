# Android

TUIKit已经在内部完成了基本消息的渲染工作，您可以很简单地通过属性设置来调节消息展示样式，也可以完全地自定义消息样式
<a name="ZDwH3"></a>
## 1、基本消息类型
| 文本类型消息 | 图片类型消息 | 语音类型消息 | 视频类型消息 | 文件类型消息 |
| :--- | :--- | :--- | :--- | :--- |
| 贴图 | 贴图 | 贴图 | 贴图 | 贴图 |
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 
|  |  |  |  | 

TUIKit 消息API类型请参见：MessageInfo.java
<a name="ci0cP"></a>
## 
<a name="GYo3p"></a>
## 2、基本属性设置
参考：修改界面样式

<a name="pEfiA"></a>
## 3、自定义消息
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/367185/1560496627443-94c131ed-8fe8-4352-bc79-ff346a2dc543.png#align=left&display=inline&height=517&name=Snip20190614_40.png&originHeight=1712&originWidth=960&size=136362&status=done&width=300" width="300" height="535">
</div>
<br />很多情况下我们需要更多类型的消息，比如图文混排等富媒体格式，此时您仅需要实现自己富媒体消息的布局与交互逻辑并传入到TUIKit，TUIKit会完成这些渲染刷新工作<br />抽象为TUIKit内部，为下图的自定义消息部分：

![](https://cdn.nlark.com/yuque/0/2019/png/366128/1559828441868-05b73bc4-4c0c-4a49-b6d1-46a454eae5ac.png#align=left&display=inline&height=357&originHeight=1002&originWidth=2028&size=0&status=done&width=723)<br />TUIKit内部实现了自定义消息的创建、发送与渲染，下面以发送一条可跳转到浏览器的超文本作为自定义消息，来帮助您快速实现自己的业务逻辑
<a name="bjnpU"></a>
### 
<a name="OERsN"></a>
### 3.1 创建一条自定义消息
MessageInfoUtil类可以帮助您实现各种消息类型，包括自定义消息，比如用json串来创建一条消息：
```java
MessageInfo info = MessageInfoUtil.buildCustomMessage("{\"text\": \"这是一个带链接的测试消息，可点击查看\",\"url\": \"https://cloud.tencent.com\"}");
```

<a name="gnMha"></a>
### 3.2 发送一条自定义消息
可以通过ChatLayout的实例发送出去，这样对方就能收到一条自定义消息

```java
chatLayout.sendMessage(info)
```

<a name="TOlZv"></a>
### 3.3 渲染自定义消息
自定义消息的定义、解析与展示完全是由您自己根据业务实现，通过TUIKit透传发送到对方，TUIKit在渲染这条消息时也会调用您实现的回调，您的回调一般包括以下内容：
<a name="ggnZM"></a>
#### a、解析自定义消息
<a name="rRDqc"></a>
#### b、根据a的解析结果创建显示的View
<a name="hEw5j"></a>
#### c、把b的View添加到TUIKit的父容器里
<a name="PV1qJ"></a>
#### d、实现b的View的交互逻辑
流程如下所示：<br />![image.png](https://cdn.nlark.com/yuque/0/2019/png/366128/1559830808308-d9a4f617-d798-4ae7-b147-ea5dca7b92ea.png#align=left&display=inline&height=248&name=image.png&originHeight=496&originWidth=1044&size=58561&status=done&width=522)

TUIKit会在内部通过消息的类型获知该条消息是自定义消息，渲染到该条消息时会通过回调通知您，并调用您的布局以及实现逻辑，所以您只需将实现了IOnCustomMessageDrawListener的监听传入到TUIKit即可。
```java
// 设置自定义的消息渲染时的回调
messageLayout.setOnCustomMessageDrawListener(new CustomMessageDraw());
```
CustomMessageDraw实现了IOnCustomMessageDrawListener，并且在onDraw里完成了自定义消息的解析，view的创建，下面给出一个完整的CustomMessageDraw实现：
```java
public static class CustomMessageDraw implements IOnCustomMessageDrawListener {

    /**
         * 自定义消息渲染时，会调用该方法，本方法实现了自定义消息的创建，以及交互逻辑
         * @param parent 自定义消息显示的父View，需要把创建的自定义消息view添加到parent里
         * @param info 消息的具体信息
         */
    @Override
    public void onDraw(ICustomMessageViewGroup parent, MessageInfo info) {
        View view = null;
        // 获取到自定义消息的json数据
        TIMCustomElem elem = (TIMCustomElem) info.getTIMMessage().getElement(0);
        // 自定义的json数据，需要解析成bean实例
        final CustomMessageData customMessageData = new Gson().fromJson(new String(elem.getData()), CustomMessageData.class);
        // 通过类型来创建不同的自定义消息展示view
        switch(customMessageData.type) {
            case CustomMessageData.TYPE_HYPERLINK:
                view = LayoutInflater.from(DemoApplication.instance()).inflate(R.layout.test_custom_message_layout1, null, false);
                // 把自定义消息view添加到TUIKit内部的父容器里
                parent.addMessageContentView(view);
                break;
            case CustomMessageData.TYPE_PUSH_TEXT_VIDEO:
                view = LayoutInflater.from(DemoApplication.instance()).inflate(R.layout.test_custom_message_layout2, null, false);
                // 把自定义消息view添加到TUIKit内部的父容器里
                parent.addMessageItemView(view);
                break;
        }

        // 自定义消息view的实现，这里仅仅展示文本信息，并且实现超链接跳转
        TextView textView = view.findViewById(R.id.test_custom_message_tv);
        textView.setText(customMessageData.text);
        textView.setClickable(true);
        textView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent intent = new Intent();
                intent.setAction("android.intent.action.VIEW");
                Uri content_url = Uri.parse(customMessageData.url);
                intent.setData(content_url);
                intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                DemoApplication.instance().startActivity(intent);
            }
        });
    }
}

/**
 * 自定义消息的bean实体，用来与json的相互转化
 */
public static class CustomMessageData {
    // 超文本类型，点击可以跳转到一个webview
    final static int TYPE_HYPERLINK = 1;
    // 视频+说明类型
    final static int TYPE_PUSH_TEXT_VIDEO = 2;
    // 自定义消息类型，根据业务可能会有很多种
    int type = TYPE_HYPERLINK;
    String text = "这是一个测试消息，可点击查看";
    String url = "https://cloud.tencent.com/document/product/269";
}

```





# 2.2、消息区域MessageLayout

<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559815148506-44f11352-57a8-4ab5-932e-846ea7096581.png#align=left&display=inline&height=452&name=image.png&originHeight=1906&originWidth=1084&size=269150&status=done&width=257" width="300" height="535">
</div>

<br />MessageLayout继承自RecyclerView，这里提供了方法可以修改聊天背景、气泡、文字、是否显示昵称等，更多可以参考链接，这里我们介绍一些常见的用法：
<a name="Ixa0Z"></a>
#### 2.2.1 修改聊天背景
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/jpeg/367185/1563182506889-6b929905-9eb0-46c0-b271-3fdf13b7e7a7.jpeg#align=left&display=inline&height=519&name=TUIKit%E4%BF%AE%E6%94%B9%E8%83%8C%E6%99%AF.jpeg&originHeight=1920&originWidth=1080&size=140710&status=done&width=292" width="300" height="535">
</div>
<br />MessageLayout作为View的一个子类，可以自己设置背景，像这样：

```java
// 从ChatLayout里获取MessageLayout
MessageLayout messageLayout = layout.getMessageLayout();
////// 设置聊天背景 //////
messageLayout.setBackground(new ColorDrawable(0xB0E2FF00));
```

<a name="xhRxx"></a>
#### 2.2.2 修改头像相关
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559823384031-061d168d-e1fa-42e6-be8f-f35790502457.png#align=left&display=inline&height=532&name=image.png&originHeight=1888&originWidth=1064&size=267936&status=done&width=300" width="300" height="535">
</div>

<br />`TUIKit` 的界面在显示用户时，会从用户资料中读取头像地址并显示。如果用户没有设置头像，会显示默认头像：如果对头像有更多要求，可以按照如下设置：
```java
// 从ChatLayout里获取MessageLayout
MessageLayout messageLayout = layout.getMessageLayout();
////// 设置头像 //////
// 设置默认头像，默认与朋友与自己的头像相同
messageLayout.setAvatar(R.drawable.ic_chat_input_file);
// 设置头像圆角，不设置则默认不做圆角处理
messageLayout.setAvatarRadius(50);
// 设置头像大小
messageLayout.setAvatarSize(new int[]{48, 48});
```

<a name="XXyiN"></a>
#### 2.2.3 修改气泡
气泡有对方的也有自己的，左边为对方的气泡，右边为自己的气泡：<br />
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559823342290-3b7618a5-47be-4ba5-bb70-6fbacd86edbe.png#align=left&display=inline&height=532&name=image.png&originHeight=1892&originWidth=1066&size=267395&status=done&width=300" width="300" height="535">
</div>

```java
// 从ChatLayout里获取MessageLayout
MessageLayout messageLayout = layout.getMessageLayout();
// 设置自己聊天气泡的背景
messageLayout.setRightBubble(context.getResources().getDrawable(R.drawable.chat_opposite_bg));
// 设置朋友聊天气泡的背景
messageLayout.setLeftBubble(context.getResources().getDrawable(R.drawable.chat_self_bg));
```

<a name="XW78m"></a>
#### 2.2.4 修改昵称样式
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559823297347-b58337cb-6eba-4ca5-a658-8689be44990f.png#align=left&display=inline&height=532&name=image.png&originHeight=1892&originWidth=1066&size=267531&status=done&width=300" width="300" height="535">
</div>

<br />左边和右边昵称的大小与字体颜色保持一致

```java
// 从ChatLayout里获取MessageLayout
MessageLayout messageLayout = layout.getMessageLayout();
////// 设置昵称样式（对方与自己的样式保持一致）//////
messageLayout.setNameFontSize(12);
messageLayout.setNameFontColor(0x8B5A2B00);
```

<a name="kXtPg"></a>
#### 2.2.5 修改聊天内容样式
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559823239322-1e263a73-5c66-49bb-a2d4-8b53cff5b6e9.png#align=left&display=inline&height=530&name=image.png&originHeight=1890&originWidth=1070&size=267493&status=done&width=300" width="300" height="535">
</div>
<br />聊天内容的字体大小双方保持一致，但是字色可能因为气泡的颜色而必须有所不同，所以提供了两个接口设置：

```java
// 从ChatLayout里获取MessageLayout
MessageLayout messageLayout = layout.getMessageLayout();
// 设置聊天内容字体字体大小，朋友和自己用一种字体大小
messageLayout.setChatContextFontSize(15);
// 设置自己聊天内容字体颜色
messageLayout.setRightChatContentFontColor(0xA9A9A900);
// 设置朋友聊天内容字体颜色
messageLayout.setLeftChatContentFontColor(0xA020F000);
```

<a name="WK6B6"></a>
#### 2.2.6 修改聊天时间线样式
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559822963125-c6ce2120-a75c-41ff-9946-64686f64259e.png#align=left&display=inline&height=534&name=image.png&originHeight=1896&originWidth=1066&size=422197&status=done&width=300" width="300" height="535">
</div>
<br />当两条消息的时间间隔超过5分钟时，会插入一条时间线，这个时间线的样式也是可以设置的：

```java
// 从ChatLayout里获取MessageLayout
MessageLayout messageLayout = layout.getMessageLayout();
// 设置聊天时间线的背景
messageLayout.setChatTimeBubble(new ColorDrawable(0x8B691400));
// 设置聊天时间的字体大小
messageLayout.setChatTimeFontSize(20);
// 设置聊天时间的字体颜色
messageLayout.setChatTimeFontColor(0xEE00EE00);
```

<a name="76QpJ"></a>
#### 2.2.7 修改聊天的提示信息样式
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/367185/1563182784694-0a10f07c-535a-45d0-b5f4-0605a8e83cf3.png" width="300" height="535">
</div>
<br />群聊时会有某人加入群聊或者退群等提示消息，该消息也可以单独设置，默认与聊天时间线样式一致。

```java
// 从ChatLayout里获取MessageLayout
MessageLayout messageLayout = layout.getMessageLayout();
// 设置提示的背景
messageLayout.setTipsMessageBubble(new ColorDrawable(0xA020F000));
// 设置提示的字体大小
messageLayout.setTipsMessageFontSize(20);
// 设置提示的字体颜色
messageLayout.setTipsMessageFontColor(0x7CFC0000);
```


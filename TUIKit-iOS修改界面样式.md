# iOS

<a name="qe4u6"></a>
## 头像修改
<a name="PQHLc"></a>
### 默认头像图片
`TUIKit` 的界面在显示用户时，会从用户资料中读取头像地址并显示。如果用户没有设置头像，则显示默认头像。<br />![default_group@2x.png](https://cdn.nlark.com/yuque/0/2019/png/358398/1559124219121-6f164d5f-e76a-480e-844e-9a9bb49a268e.png#align=left&display=inline&height=68&name=default_group%402x.png&originHeight=68&originWidth=67&size=4889&status=done&width=67)    ![default_head@2x.png](https://cdn.nlark.com/yuque/0/2019/png/358398/1559124219116-ad431ace-6e03-4bf4-89f0-dc3bc84d1b48.png#align=left&display=inline&height=68&name=default_head%402x.png&originHeight=68&originWidth=68&size=2898&status=done&width=68)<br />如果您不想使用以上图片，可以自行设置头像

```objectivec
TUIKitConfig *config = [TUIKitConfig defaultConfig]; 
// 修改默认头像
config.defaultAvatarImage = [UIImage imageNamed:@"Your Image"];
// 修改默认群组头像
config.defaultGroupAvatarImage = [UIImage imageNamed:@"Your Image"];
```

<a name="eNekH"></a>
### 头像类型
头像类型提供三种可选类型

```objectivec
typedef NS_ENUM(NSInteger, TUIKitAvatarType) {
    TAvatarTypeNone,             /*矩形直角头像*/
    TAvatarTypeRounded,          /*圆形头像*/
    TAvatarTypeRadiusCorner,     /*圆角头像*/
};
```

默认头像为矩形直角类型，修改头像类型的方式与修改默认头像图片类似。示例代码：

```objectivec
TUIKitConfig *config = [TUIKitConfig defaultConfig]; 
// 修改头像类型为圆角矩形，圆角大小为5
config.avatarType = TAvatarTypeRadiusCorner;
config.avatarCornerRadius = 5.f;
```

<a name="LlUuX"></a>
## 聊天界面配置
配置聊天界面前，了解一下聊天界面 view 的组合方式很有必要。<br />![屏幕快照 2019-05-30 下午12.11.49.png](https://cdn.nlark.com/yuque/0/2019/png/358398/1559189552766-7be0fd8d-323e-4eb5-81bd-769187e5fb86.png#align=left&display=inline&height=232&name=%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-05-30%20%E4%B8%8B%E5%8D%8812.11.49.png&originHeight=232&originWidth=550&size=33517&status=done&width=550)<br />聊天页面主要由 `UITableView` 搭建完成，每一条消息是一个 `TUIMessageCell` 对象。 `TUIMessageCellData` 提供消息显示需要的各种数据。因此修改 CellData 就可以改变 MessageCell 的显示样式。
<a name="ucpZw"></a>
### 
<a name="sDD2Z"></a>
### 聊天背景设置
聊天界面的实现类是 `TUIMessageController` , 可以通过 `TUIChatController` 的 `messageController` 属性访问到。由于 `TUIMessageController` 是标准的ViewController，所以可以使用iOS系统的标准方法设置背景图片。
```objectivec
TUIChatController *vc = ...; // 获取聊天窗口对象
vc.messageController.view.backgroundColor = [UIColor colorWithPatternImage:[UIImage imageNamed:@"Doge"]];
```
显示效果<br />![Simulator Screen Shot - iPhone X - 2019-05-30 at 15.54.21.png](https://cdn.nlark.com/yuque/0/2019/png/358398/1559203329847-1439bec5-7c91-4cae-ba2d-d3ea4e8016be.png#align=left&display=inline&height=433&name=Simulator%20Screen%20Shot%20-%20iPhone%20X%20-%202019-05-30%20at%2015.54.21.png&originHeight=433&originWidth=200&size=166367&status=done&width=200)
<a name="QH5NL"></a>
### 消息配置
气泡图片<br />气泡Cell显示的图片从 `TUIBubbleMessageCellData` 获取，该对象提供了类方法可以设置图片。
```objectivec
// 设置发送气泡，包括普通状态和选中状态；设置接收的方法类似
[TUIBubbleMessageCellData setOutgoingBubble:[UIImage imageNamed:@"bubble"]];
[TUIBubbleMessageCellData setOutgoingHighlightedBubble:[UIImage imageNamed:@"bubble_highlight"]];
```

<a name="NlQLl"></a>
#### 气泡边距
在 `TUIKit` 中，文字和声音都会用到气泡显示。 `TUIMessageCellLayout` 提供了类方法设置 bubbleInsets。
```objectivec
// 设置发送气泡边距；设置接收的方法类似
[TUIMessageCellLayout outgoingTextMessageLayout].bubbleInsets = UIEdgeInsetsMake(10, 10, 20, 20);
```

<a name="FS60w"></a>
#### 消息字体和颜色
文字消息的数据来自于 `TUITextMessageCellData` 类，通过它的接口可以修改文字消息的字体和颜色。

```objectivec
// 设置发送文字消息的字体和颜色；设置接收的方法类似
[TUITextMessageCellData setOutgoingTextFont:[UIFont systemFontOfSize:20]];
[TUITextMessageCellData setOutgoingTextColor:[UIColor redColor]];
```

<a name="eZ4vC"></a>
### 头像配置
头像是所有消息都有的内容，且属于 layout 配置，因此修改 `TUIMessageCellLayout` 可以改变所有消息的头像样式。
<a name="dfAE0"></a>
#### 头像大小
```objectivec
// 设置发送头像大小；设置接收的方法类似
[TUIMessageCellLayout outgoingMessageLayout].avatarSize = CGSizeMake(100, 100);
```

<a name="hcwKW"></a>
#### 头像位置
```objectivec
// 设置发送位置；设置接收的方法类似
[TUIMessageCellLayout outgoingMessageLayout].avatarInsets = UIEdgeInsetsMake(10, 10, 20, 20);
```

<a name="dqFlV"></a>
### 昵称配置
<a name="GdaLK"></a>
#### 昵称字体和颜色
昵称位置和头像位置设置是方法类似，也是修改 `TUIMessageCellLayout` 的相关属性。

```objectivec
// 设置接收消息的昵称字体；设置发送的方法类似，但默认情况下不显示发送方的昵称
[TUIMessageCellData setIncommingNameFont:[UIFont systemFontOfSize:20]];
[TUIMessageCellData setOutgoingTextColor:[UIColor redColor]];
```


<a name="QzziP"></a>
## 输入框配置
<a name="B1Bfd"></a>
### 更多菜单配置
点击输入框的"+"按钮，会打开更多面板。默认情况下，有4个可选项。更多菜单的配置是通 `TUIChatController` 的 moreMenus 属性控制。<br />以删除文件菜单为例，示例代码：

```objectivec
TUIChatController *vc = [[TUIChatController alloc] initWithConversation:conv];
NSMutableArray *array = [NSMutableArray arrayWithArray:vc.moreMenus]; 
[array removeLastObject]; // 删除最后一个菜单
vc.moreMenus = array; // 重新设置属性，立即生效
```
当用户点击菜单里面的按钮， `TUIChatController` 会有回调事件通知上层。
> 用户点击默认菜单时，也会有回调通知，但是您可以不用处理。


![Simulator Screen Shot - iPhone X - 2019-05-31 at 11.58.36.png](https://cdn.nlark.com/yuque/0/2019/png/358398/1559275171192-af11b298-2beb-4b97-9705-096962d491fe.png#align=left&display=inline&height=433&name=Simulator%20Screen%20Shot%20-%20iPhone%20X%20-%202019-05-31%20at%2011.58.36.png&originHeight=433&originWidth=200&size=31488&status=done&width=200)



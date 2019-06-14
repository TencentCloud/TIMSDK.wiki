# 2、聊天窗口

<div align="center">
<img src="https://main.qcloudimg.com/raw/6ae4fb86cb785f97b99f79362b387f75.png" width="300" height="535">
</div>

由[快速搭建](https://github.com/tencentyun/TIMSDK/wiki/TUIKit-Android%E5%BF%AB%E9%80%9F%E6%90%AD%E5%BB%BA)我们知道三个常用的会话列表、通讯录、联系人Layout，同时这三个Layout也提供了很多可定制的接口可供选择，下面我们分别介绍一下：

同会话列表，聊天窗口也包含**标题区TitleBarLayout**，用法与1.1相同，除此之外，聊天窗口还包含三个区域，从上到下为**通知区NoticeLayout**、**消息区MessageLayout**和**输入区InputLayout**，如下图所示：<br />

<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559721588346-fae6d167-8573-4f48-8982-795f0013616b.png#align=left&display=inline&height=434&name=image.png&originHeight=868&originWidth=942&size=61653&status=done&width=471" width = 50% height = 50%>
</div>
<br />这几个区域都可以从ChatLayout的方法获取

```java
/**
 * 获取聊天窗口Message区域Layout
 * @return
 */
NoticeLayout getNoticeLayout();

/**
 * 获取聊天窗口Message区域Layout
 * @return
 */
MessageLayout getMessageLayout();

/**
 * 获取聊天窗口Input区域Layout
 * @return
 */
InputLayout getInputLayout();
```


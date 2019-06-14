# 2.1、通知区域NoticeLayout

<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559814117658-97b16fc9-7efb-44a7-9208-ab96add40276.png#align=left&display=inline&height=147&name=image.png&originHeight=294&originWidth=1070&size=38020&status=done&width=535" width="300">
</div>

<br />通知区域由两个TextView组成，如下：<br />
<div align="center">
<img src="https://cdn.nlark.com/yuque/0/2019/png/366128/1559814341077-2479989d-6d3f-4950-abcd-e252bc4438d5.png#align=left&display=inline&height=62&name=image.png&originHeight=124&originWidth=684&size=10748&status=done&width=342" width="300">
</div>

<br />
Content区域是一个TextView，可以用来展示通知的主题，ContentExtra也是一个TextView，可以用来展示消息的行为，这些都可以自由定制，除此之外，还可以定制整个通知区域的点击事件，这里举个例子

```java
// 从ChatLayout里获取NoticeLayout
NoticeLayout noticeLayout = layout.getNoticeLayout();
// 可以使通知区域一致展示
noticeLayout.alwaysShow(true);
// 设置通知主题
noticeLayout.getContent().setText("现在插播一条广告");
// 设置通知提醒文字
noticeLayout.getContentExtra().setText("参看有奖");
// 设置通知的点击事件
noticeLayout.setOnNoticeClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        ToastUtil.toastShortMessage("赏白银五千两");
    }
});
```


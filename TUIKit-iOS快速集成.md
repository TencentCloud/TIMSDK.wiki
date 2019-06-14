# iOS

<a name="KMWXq"></a>
## 开发环境要求
- Xcode 10 及以上
- iOS 8.0 及以上

<a name="O07IU"></a>
## 集成说明
<a name="baLR0"></a>
### CocoaPods集成
TUIKit 支持 CocoaPods 方式集成。同时我们也推荐您使用此方式集成代码，以便随时更新到最新版本。

只需要在`Podfile`增加如下内容

```
pod 'TXIMSDK_TUIKit_iOS'
```

然后命令行执行<br />

```bash
pod update
```

等待执行完成即可使用。


<a name="iIlBS"></a>
## 引用 TUIKit
请在 `AppDelegate.m` 文件中引入 TUIKit，并初始化。

```objectivec
#import "TUIKit.h"

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
	[[TUIKit sharedInstance] setupWithAppId:sdkAppid]; // sdkAppid 可以在云通信IM控制台上找到
}
```
保存并编译。<br />编译成功表示集成完成；如果编译失败，请检查错误原因或重新按文档方式集成。

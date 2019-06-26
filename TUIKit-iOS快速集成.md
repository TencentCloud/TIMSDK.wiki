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

### 手动集成
**非常不建议您手动集成TUIKit**.

手动集成请将`TUIKit`和`ImSDK`目录添加到您的工程，您需要在Framework Search Path中加上ImSDK的文件路径。
TUIKit使用了以下第三方库
+ [MMLayout](https://github.com/annidy/MMLayou)
+ [SDWebImage](https://github.com/SDWebImage/SDWebImage)
+ [ReactiveObjC](https://github.com/ReactiveCocoa/ReactiveObjC.git)
+ [Toast](https://github.com/scalessec/Toast)

请确保也集成到您的项目中。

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

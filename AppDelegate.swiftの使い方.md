# iOSのAppDelegateの基本

## 参考
+ https://qiita.com/Howasuto/items/b362991fafd8b190e260


### AppDelegate
+ Xcodeでプロジェクト作成時の自動生成ファイルの一つ
+ アプリ全体のライフタイムイベントを管理するためのファイル&クラス
+ UIResponderを継承して, UIApplicationDelegateプロトコルを適合している

```
// AppDelegage.swift

import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

  var window: UIWindow?

  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Boo {
    self.window = UIWindow(frame: UIScreen.main.bounds)
    self.window?.routeViewController = UINavigationController(rootViewController: <表示したいViewControllerを入れる>)
    self.window?.makeKeyAndVisible()

    return true
  }

  func applicationWillResignActive(application: UIApplication) {
    println("アプリを閉じそうなときに呼ばれる")
  }

  func applicationWillEnterForeground(application: UIApplication) {
    println("アプリを開きそうなときに呼ばれる")
  }

  func applicationDidBecomeActive(application: UIApplication) {
    println("アプリを開いたときに呼ばれる")
  }
  
  func applicationWillTerminate(application: UIApplication) {
    println("フリックしてアプリを終了させたときに呼ばれる")
  }
}
```

#### @UIApplicationMain
+ エントリーポイントの省略
+ このエントリーポイントでAppDelegateクラスが呼び出される
+ Objective-Cファイル?
```
#import
#import "AppDelegate.h"

int main(int argc, char* argv[]) {
  @autoreleasepool {
    // AppDelegateクラス名を指定
    return UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
```

### UIResponderクラス
+ UIKitアプリのイベント処理バックボーンを構成する
+ イベントの処理を管理するクラス
+ UIViewやUIApplicationの基底クラス
+ タッチイベントやモーションイベントをこのクラスが管理している
+ UIViewクラスを継承しているUITextFieldクラスやUITextViewクラスは, UIResponderのプロパティやメソッドを使える

###
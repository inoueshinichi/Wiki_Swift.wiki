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
    // 1: ウィンドウをインスタンス化する
    self.window = UIWindow(frame: UIScreen.main.bounds)
    // 2: メインストーリーボードをロードし, その最初のViewControllerをインスタンス化する
    self.window?.routeViewController = UINavigationController(rootViewController: <表示したいViewControllerを入れる>)
    // 3: 新しいViewControllerをウィンドウのrootViewContorllerプロパティに割り当ててから, ウィンドウを表示する.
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

### UIApplicationDelegateプロトコル
+ アプリの共有動作を管理するために使用する一連のメソッドを宣言しているクラス?関数?
+ JavaやC++のインターフェース的な役割
+ プロトコルを適用したクラス(UIApplicationクラス)にメソッドを強制する
+ 強制されたメソッドは, 起動完了時・終了時, メモリの低下, 重要な変更の発生など, アプリケーション実行中に置けるキーイベント(重要なイベント)として実行される 


### application(_:didFinishLaunchingWithOptions:)
+ UIApplicationDelegateに含まれるメソッドのapplication(_:didFinishWithOptions:)は, 起動プロセスがほぼ完了し, アプリを実行する準備がほぼ整ったことをデリゲートに伝える.
+ このメソッドを使用する場合, 最後にBool値を返す必要がある.
+ アプリがURLリソースを処理できないか, ユーザーアクティビティを続行できない場合は, falseを返す.
+ リモート通知の結果としてアプリが起動された場合は戻り値は無視される.



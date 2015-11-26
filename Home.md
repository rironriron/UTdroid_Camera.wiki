# カメラ
* このサンプルコードでは、カメラのごく基本的な使い方を紹介する
* ①オートフォーカス、②シャッター、③画像読み込み、には時間が掛かるため、処理が終わり次第コールバック関数が呼ばれる仕組みになっている

#### 確認すべきファイル
* manifests/AndroidManifest.xml
 * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_camera/MainActivity.java
 * ロジック
* java/jp.ac.u_tokyo.t.utdroid_camera/CameraPreview.java
 * カメラのファインダーを表示するための独自View
* res/layout/activity_main.xml
 * 画面レイアウト
* res/values/styles.xml
 * アプリの表示スタイル


## コールバックの連鎖

## ファインダーの表示と撮影画像が微妙に異なる…？

## ファインダーの縦横比がおかしい…？

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)
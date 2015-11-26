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


## ファインダーの縦横比がおかしい…？
* ディスプレイは16:9が主流であるのに対し、カメラの撮像素子は4:3が主流であるため
 * 解決策1：縦横比が合うように、画面レイアウトを調整する
 * 解決策2：ファインダー用の画像サイズの候補から、画面の縦横比に近いものを選ぶ（解像度と縦横比のバランスを取るのが難しい）


## ファインダーの表示と実際に撮影される範囲が微妙に違う…？
* ファインダー用の画像サイズと、実際に撮影する画像サイズが異なるため
 * Camera.Parameters.getSupportedPreviewSizes()
 * Camera.Parameters.getSupportedPictureSizes()
* 大抵の場合は、縦横比が近いものを組み合わせると解消する

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)
# カメラ
* このサンプルコードでは、カメラのごく基本的な使い方を紹介する
* オートフォーカス、シャッター、画像読み込み、など時間が掛かる処理には、コールバック関数が用意されている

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


## アクセス権限
* カメラの利用、および、SDカードへの書き込みにはPermissionが必要
* いずれも、Android 6.0以降ではDangerous Permissionsに指定されているため、アプリ実行時にユーザに許可を取る必要がある

## コールバックの連鎖
* 画面をタッチしたら（onTouchEvent）
    * オートフォーカスを作動させる
```
    camera.autoFocus(autoFocusListener);
```

* オートフォーカスが完了したら（autoFocusListener）
    * シャッターを切る
```
    camera.takePicture(shutterListener, null, null, jpegListener);
```

* シャッターが切れたら（shutterListener）
    * 今回のサンプルでは何もしない
```
    /* 画面の暗転などのエフェクトはここに書くと良い */
```

* JPEG画像が生成されたら（jpegListener）
    * SDカードに画像を保存
```
    /* データの書き込み処理 */
    FileOutputStream fos = new FileOutputStream(filePath + fileName);
    BufferedOutputStream bos = new BufferedOutputStream(fos);
    bos.write(data);
    bos.flush();
    bos.close();
```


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
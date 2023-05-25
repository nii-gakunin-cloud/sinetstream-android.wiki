## Paho Mqtt AndroidライブラリのAndroid 12以降への対応
### 背景
冒頭に記述したとおり、本ライブラリではMQTTメッセージングシステムの足回りとして
[Paho MQTT Android](https://www.eclipse.org/paho/index.php?page=clients/android/index.php)
を採用している。
Android 12におけるシステムAPIの挙動変更
[ペンディングインテントの可変性](https://developer.android.com/about/versions/12/behavior-changes-12?hl=ja#pending-intent-mutability)
（`PendingIntent`コンストラクタに渡す引数`flags`に設定すべき値が追加された）により、
既存の`Paho MQTT Android`実装だとブローカ接続直後に例外が発生するようになった。
本事象に対して修正パッチが何件か投稿されているが、肝心の本家のGitHubリポジトリ
[eclipse/paho.mqtt.android](https://github.com/eclipse/paho.mqtt.android)
が数年も放置されている状態となっている。

最終的に本家GitHubで対応されるまでの時限的な繋ぎとして、`Paho Mqtt Android`
ライブラリを手元で修正した版（`PahoMqttAndroid-Bugfix`）をリンクして使うことにする。

### アプリケーション側マニフェストファイルの追加修正

以下の利用権限を追加する。
```xml
<manifest>
    <!-- PahoMqttAndroid (Android 12+): ブローカ死活監視用 -->
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
</manifest>
```

### app/build.gradleの追加修正

本家の`org.eclipse.paho.android.service`の代わりに`pahomqttandroid-bugfix`を使う。
```groovy
//
// We use the Eclipse Paho Android Service
// https://github.com/eclipse/paho.mqtt.android#gradle
//
repositories {
    maven { url "https://niidp.pages.vcp-handson.org/sinetstream-android/" }
    maven { url "https://repo.eclipse.org/content/repositories/paho-snapshots/" }
}

dependencies {
    /* SINETStream-android */
    implementation 'jp.ad.sinet.stream.android:sinetstream-android:x.y.z' // 最新版を指定する

    /* Paho Mqtt */
    implementation 'org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.2.5' // 既存のものをそのまま使用
    // implementation 'org.eclipse.paho:org.eclipse.paho.android.service:1.1.1'  // コメントアウト
    implementation 'net.sinetstream:pahomqttandroid-bugfix:1.0.0'  // PahoMqttAndroid修正版を使用
}
```

### 修正版

[pahomqttandroid-bugfix-main.zip](https://github.com/nii-gakunin-cloud/sinetstream-android/files/11560152/pahomqttandroid-bugfix-main.zip)

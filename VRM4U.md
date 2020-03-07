----
----


# 最新ドキュメントは [こちらのページにあります](https://ruyo.github.io/VRM4U/)

----
----

# VRM4Uの紹介（古い情報です）

UE4上でVRMファイルをインポートしたり、**動的**に読むことができます。
補助機能としてアセットの保存が可能です。
 - 環境
    - UE4.19 - UE4.24 のWindowsで動作します
    - ソースからビルドすればAndroidで動作します。
 - 機能紹介のスライド
     - https://speakerdeck.com/ruyo/vrm4u-ue4
  
## セットアップ
ファイルを　MyGame/Plugins/VRM4U/ のように配置してください。

## 使い方
 - VRMファイルをドラッグ＆ドロップしてください。

### 注意
- インポートするとContentBrowser上にアセットが複数展開されますが、エクスプローラ上では1ファイルです。ファイル操作時はご注意ください。
- アセットのご利用の際はVRMに含まれているライセンス情報をご確認ください

モデルデータはVRoid Hubからお借りました。https://hub.vroid.com
![1](https://github.com/ruyo/VRM4U/wiki/images/sample1.png)

モデルデータはこちらからお借りしました。http://3d.nicovideo.jp/works/td32797
![2](https://github.com/ruyo/VRM4U/wiki/images/sample2.png)

## 使い方応用

### まずはサンプルマップを参照ください
 - 一通り使用例があります。
 - VRM4UContent/Maps/VRM4U_sample.umap

### インポート時のベースマテリアルを変更したい
 - VrmObjectListBPのアセットを差し替えてください。
### MToonの見た目に近づけたい
 - サンプルマップを参照し、MToonActor*を利用してください。
 - 内部的にこちらのような処理が走ります → https://qiita.com/ruyo/items/ec082d81dea3033e1500
 - 補足：ライトの影響を受けると、シェーディングがぼんやりします。気になる場合はマテリアルパラメータmtoon_LightColorAttenuation=1 としてください。

### 最新バージョン以外でのUEで動作させたい（暫定手順）
 - UE4.19については、プラグインをビルドしなおせば動作可能です。インポート時にデフォルトマテリアルが生成されます。
     - マテリアルを差し替える場合は下記画像を参考に、VrmObjectListを継承したBPを作成し、Settingsにセットしてください。
     - アセットも移行したい場合は、4.19と4.20のエディタを同時に開き、ノードエディタごしにコピー＆ペーストしてください。
 - それ以前のバージョンは未サポートです。少々手直しすればインポート機能は対応可能… と思います。
![3](https://github.com/ruyo/VRM4U/wiki/images/materialsetting.png)

## リンク
* VRM
    *  https://dwango.github.io/vrm/
* モデルローダ
    * http://www.assimp.org/

## （作業メモ）今後の予定
* プラグインリリース環境を整える。
 
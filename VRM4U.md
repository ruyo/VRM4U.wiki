# VRM4Uの紹介
UE4上でVRMファイルを**動的**に読むことを目指しているプラグインです。  
補助機能としてアセットの保存が可能です。
  

## 使い方
VRMファイル読みには、ノードを組む必要があります。  
ドラッグ＆ドロップでは動作しないのでご注意ください。

### セットアップ
ファイルを　MyGame/Plugins/VRM4U/ などとなるように配置してください。

### VRMの読み込み
- 適当にActorを生成し、後述のノードを組む
- レベルに配置し、Detailパネルからイベントを呼ぶ
- ContentBrowserにマウントされた「VRMImportData Content」より、アセットを確認する  
実体は「Developers/[ユーザ名]/VRM」以下に配置されている。

### 注意
- データのご利用の際はVRMに含まれているライセンス情報をご確認ください


![ノード](https://github.com/ruyo/VRM4U/wiki/images/BP_node1.png)
![配置](https://github.com/ruyo/VRM4U/wiki/images/Button1.png)
![結果](https://github.com/ruyo/VRM4U/wiki/images/Finish.png)
- モデルデータはこちらからお借りしました。http://3d.nicovideo.jp/works/td32797
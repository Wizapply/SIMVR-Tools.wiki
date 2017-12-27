# Unity5を用いて開発
## はじめに
![unity01](resources/unity01.jpg)  
1. Unity5以降をインストールします。Personal版も対応しております。https://unity3d.com/jp/get-unity/update
2. UnityProjectのAssetウィンドウの`Assets`を右クリックしてコンテキストメニューの`Import Package`→`Custom Package`をクリックします。
![unity02](resources/unity02.png)  
3. ファイル選択ウィンドウからSIMVR-Tools内の`simvrsdk_unity.unitypackage`を選択します。
4. ファイルを全てインポートします。
5. SIMVRを使えるようにするため、Unityエディタのメニューバーから`SIMVR`→`add SIMVRSystem Object`をクリックしてシーンにSIMVRSystemを追加します。
![unity03](resources/unity03.png)  
6. ヒエアルキーにあるSIMVRSystemを選択してパラメータを調整します。Unity実行中でもパラメータは動的に調整可能です。
![unity04](resources/unity04.png)  
7. Unityを実行して問題なく稼働するか確認します。

※SIMVRを実際に稼働させるためには、SIMVRを認証させる必要がありますので、[**こちら**](Home#simvr%E3%81%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%AA%8D%E8%A8%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)をご確認くださいませ。

## SIMVRControllerのパラメータについて
| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Code | 空白 | ライセンス化するために任意のアプリのコードを入力します。 | 
| SIMVR Status | 0.0 | ステータス | 
| Enable Axis Processer | true | falseにするとシリンダ番号で設定できます。 | 
| Roll | 0.0 | SIMVR正面から見て、左右回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 | 
| Pitch | 0.0 | SIMVR正面から見て、前後回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 | 
| Yaw | 0.0 | SIMVR正面から見て、上下軸の回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 | 
| Heave | 0.0 | 上下移動で上下Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 | 
| Sway | 0.0 | SIMVR正面から見て、左右回転で左右Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 | 
| Surge | 0.0 | SIMVR正面から見て、前後回転で前後Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 | 
| Enable Origin | false | チェックがついている間、SIMVRを強制的にホームポジションに設定します。 | 
| Speed | 1 | 4本のシリンダのうち、縦に伸びている3本のシリンダの速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。 | 
| Accelerate | 0.5 | 本のシリンダのうち、縦に伸びている3本のシリンダの加速度および減速度を制御します。初期値は0.5,最小値0.0,最大値1.0です。 | 
| Speed Yaw | 1.0 | 4本のシリンダのうち、横に伸びている1本のシリンダの速度を制御します。初期値は1.0,最小値0.0,最大値1.0です。 | 
| Accelerate Yaw | 0.5 | 4本のシリンダのうち、横に伸びている1本のシリンダの加速度および減速度を制御します。初期値は0.5,最小値0.0,最大値1.0です。 | 
| Rotation Motion Ratio | 0.3 | Roll,Pitch,Yawの値をどれくらいの割合で各シリンダーに反映させるかを設定します。初期値は0.3,最大値1.0,最小値0.0です。 | 
| Gravity Motion Ratio | 0.7 | Heave,Sway,Surgeの値をどれくらいの割合で各シリンダーに反映させるかを設定します。初期値は0.7,最大値1.0,最小値0.0です。 | 
「Set Default * 」ボタンを押すと値がデフォルトにリセットされます。

## SIMVRMoverの使い方
## SIMVRControllerのコールバックの使い方
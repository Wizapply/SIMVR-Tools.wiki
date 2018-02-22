# Timeｌineを用いた開発(Unity2017以降)
## SIMVR用TImeｌineのセットアップ
1. [**こちら**](https://github.com/Wizapply/SIMVR-Tools/wiki/GEUnity)のwikiを参照して、Unity向けにセットアップを行います。

2. Unityエディタのメニューバーから`SIMVR`→`Add SIMVRSystem Object`をクリックしてシーンにSIMVRSystemを追加します。
![timeline01](resources/timeline01.png)  

3. Sceneに追加されたSIMVRSystemのInspectorウィンドウで`SIMVR Mover`を右クリックし`Remove Component`を選択します。

![timeline02](resources/timeline02.png)  

4. `Add Component`をクリックし、`SIMVR Time Line Mover`をSIMVRSystem GameObjectにアタッチします。

![timeline03](resources/timeline03.png)  

5. SIMVR Time Line Moveの`Tracking Object`に追尾させたいターゲットのGameObjectを設定します。SIMVRのシリンダーの速度をScene実行中に変更させたい場合は`Speed Change`のチェックボックスをONにします。同様に、加速度を変更させたい場合は`Accelerate Change`をONにします。

![timeline04](resources/timeline04.png)  

6. Projectウィンドウで右クリックし、`Create`→`Timeline`を選択します。

![timeline05](resources/timeline05.png)  

7. Unityエディタのメニューバーから`Window`→`Timeline`を選択し、Timeｌineウィンドウを表示させます。

![timeline06](resources/timeline06.png)  
![timeline07](resources/timeline07.png)  

8. Timelineウィンドウから`Add`→`Playable Track`を選択し、Trackを作成します。

![timeline08](resources/timeline08.png)  

9. Trackを右クリックし、`Add Clip`から任意のClipを選択し、Timelineに配置します。

![timeline09](resources/timeline09.png)

10. 配置したそれぞれのクリップのパラメータを設定します。
11. SIMVRSystemのInspectorウィンドウで. `Add Component`をクリックし、`Playable Director`をアタッチします。

![timeline10](resources/timeline10.png)

12.  手順6で作成したTimelineを`Playable Director`の`Playable`に設定します。

![timeline11](resources/timeline11.png)

13.  Sceneを実行して、SIMVRが正常に動作するか確認します。

※SIMVRを実際に稼働させるためには、SIMVRを認証させる必要がありますので、[**こちら**](Home#simvr%E3%81%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%AA%8D%E8%A8%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)をご確認くださいませ。

※Scene実行時には、毎回SIMVRとの接続処理を行うため、約2秒のロード時間が発生します。その際に受け取った信号は破棄しますので、ご注意ください。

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
設定されたオブジェクトの動きを監視し、動きに応じて自動計算・SIMVR動作反映を行います。

| パラメータ名 | デフォルト | 解説 |
|-----------|-----------|:------------|
| Tracking Object | 空白 | 追従・計算をさせるオブジェクトを指定します。 |
| UpdateTime | 0.032 | 動きの状態を計算するための間隔をミリ秒で指定します。 |
| WScale | 1.0,1.0,1.0,1.0| ワールド座標系からSIMVRに与える値の増幅値です。 |
| Roll Force | 0.0 | SIMVR正面から見て、強制的に左右回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 |
| PitchForce  | 0.0 | SIMVR正面から見て、強制的に前後回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 |
| YawForce  | 0.0 | SIMVR正面から見て、強制的に上下軸の回転を制御します。初期値は0.0、最小値-1.0,最大値1.0です。 |
| HeaveForce  | 0.0 | 強制的に上下移動で上下Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 |
| SwayForce  | 0.0 | SIMVR正面から見て、強制的に左右回転で左右Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 |
| SurgeForce  | 0.0 | SIMVR正面から見て、強制的に前後回転で前後Ｇを制御します。初期値は0.0,最小値-1.0,最大値1.0です。 |

## SIMVRControllerのコールバックの使い方
SIMVRの状態を監視して、イベントが発生したときに呼び出される関数群です。

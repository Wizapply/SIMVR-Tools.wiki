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

## SIMVRMoverの使い方
## SIMVRControllerのコールバックの使い方
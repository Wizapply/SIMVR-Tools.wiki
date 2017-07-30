# UnrealEngine 4を用いて開発
## はじめに
![ue01](resources/ue01.png)  
1. UnrealEngine 4.16 以降をインストールします。https://www.unrealengine.com/
2. ソースコードをビルドするためにVisualStudioをインストールします。https://www.microsoft.com/ja-jp/dev/
3. UnrealEngineで新しくプロジェクトを作る、または既存プロジェクトを準備します。
4. `SIMVR-Tools`内の`build_ue4`フォルダ内のファイルすべてを「項目2.」で用意したフォルダにコピーします。  
![ue02](resources/ue02.png) 
5. `***.uproject`を右クリックし、 `Generate Visual Studio project Files` を実行してください。  
![ue03](resources/ue03.png) 
6. 生成された`***.sin`のプロジェクトをVisualStudioで開きます。
7. 開いたプロジェクトをリビルドを行います。  
![ue04](resources/ue4.png) 
8. UnrealEngineを実行して問題なく稼働するか確認します。

※SIMVRを実際に稼働させるためには、SIMVRを認証させる必要がありますので、[**こちら**](Home#simvr%E3%81%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%AA%8D%E8%A8%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)をご確認くださいませ。

## SIMVRControllerのパラメータについて

## SIMVRMoverの使い方
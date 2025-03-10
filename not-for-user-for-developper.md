1.新しいチップに換装
2.USBTreeViewではError10だがZadigではUSBModuleとして認識されている。これはおそらく内部のファームウェアとドライバーが一致していないため。
3.ZadigでWinUSBを書き込み
4.一度接続を解除して、Arudino IDEを起動する。
5.55xduinoの設定をしてから、sample program からLちかを開く
6.Bootloadボタンを押しながら接続して、書き込む。
7.Lチカができました。
8.COMポートに55xduinoがあることを確認する。


CH552チップの初めての使用：はんだ付けからコーディングまでの手順
1. 回路の準備とはんだ付け

最小構成の準備

CH552チップ
2つのデカップリングコンデンサ（0.1μF、VCCとGND間に接続）
D+ラインに10kΩのプルアップ抵抗（ブートローダーモード用）
ブートモード用のボタン（D+とVCC間に10kΩ抵抗を介して接続）
LED（デバッグ用）と適切な電流制限抵抗（例：P3.0とGND間に接続）


はんだ付け

CH552の正しい向きを確認（ピン1の位置に注意）
コンデンサとブートモードボタン回路を接続
LEDを選択したピン（例：P3.0）に接続



2. Arduino IDEのセットアップ

CH55xduinoのインストール

Arduino IDEを開く
「File」→「Preferences」を開く
「Additional Boards Manager URLs」に以下を追加：
Copyhttps://raw.githubusercontent.com/DeqingSun/ch55xduino/ch55xduino/package_ch55xduino_mcs51_index.json
または接続問題がある場合：
Copyhttps://cos.thinkcreate.us/package_ch55xduino_mcs51_newest_cloudflare_index.json

「Tools」→「Board」→「Boards Manager」を開く
「ch55x」を検索して「CH55x Boards」をインストール


ボード設定

「Tools」→「Board」→「CH55x Boards」→「CH552 Board」を選択



3. 最初のプログラム書き込み（USBシリアル機能あり）

USBシリアル対応のLチカプログラムを作成
cCopy#include "src/userUsbCdc/USBcdc.h"

void setup() {
  pinMode(30, OUTPUT);  // P3.0にLEDを接続した場合
  USBSerial_begin(57600, 0);  // USBシリアル初期化
}

void loop() {
  digitalWrite(30, HIGH);
  USBSerial_println("LED ON");
  delay(500);
  digitalWrite(30, LOW);
  USBSerial_println("LED OFF");
  delay(500);
}

書き込み手順

USBケーブルを外す
ブートモードボタンを押しながらUSBケーブルを接続
Arduino IDEの「Upload」ボタンをクリック
「Uploading...」が表示されたらボタンを離してもOK（初回は押し続けた方が安全）
書き込みが完了するまで待つ



4. 動作確認

USBデバイスの認識

書き込み完了後、新しいUSBシリアルデバイスとして認識されるはず
Windowsデバイスマネージャーで「USB Serial Device」または「CH55xduino」として表示される


シリアル通信とLED動作の確認

「Tools」→「Port」で新しく認識されたCOMポートを選択
「Tools」→「Serial Monitor」を開く
ボーレートを57600に設定
「LED ON/OFF」メッセージが表示され、LEDが点滅することを確認



5. 応用開発

CH55xduinoサンプル活用

「File」→「Examples」→「Examples for CH552 Board」でサンプルを確認
特に「01.USBDevice」フォルダ内のサンプルがUSB機能の活用に役立つ


ピン番号のルール

CH55xduinoでは「ポート番号×10＋ピン番号」の形式でピンを指定
例：P1.4は14、P3.2は32として指定


再書き込み

2回目以降の書き込みは、USBシリアル機能が正しく実装されていれば、通常のArduinoのようにボタンを押さずに書き込み可能
問題が発生した場合は、ブートモードボタンを押しながら接続し直す



トラブルシューティング

エラー43が出る場合: USB機能が正しく実装されていない可能性。USBシリアル対応のコードを書き込む
書き込みエラー: ブートモードでの接続を確認。ボタンを押しながら接続し、書き込み開始まで押し続ける
認識されない場合: ドライバの問題の可能性。必要に応じてWCHISPToolかCH372DRVをインストール

正しくUSB機能を実装すれば、CH552は手軽に使えるUSBマイコンとして様々なプロジェクトに活用できます。
## [65f890b] v1.0.5
### バイナリダウンロード
https://github.com/monowireless/TWELITE_Stage_BIN_Win/tree/317103579af53242062a7230ddead776cc819b34
より CODE->Download ZIP

### TWELITE-R,MONOSTICK以外でFTDI社のFT232,FT230を利用したデバイス(FTDI_GEN)に対応（暫定対応）

- FTDI_GENで高速書き込みに対応
- シリアルポート選択画面で c キーを入力することで、反転選択中のポートのCOM番号を調べる機能を追加

### 問題など
- デバイス一覧が正しくない場合があります（原因・出現条件は不明です）。

## [00e2ee0] v1.0.4
### TWELITE-R,MONOSTICK以外でFTDI社のFT232,FT230を利用したデバイス(FTDI_GEN)に対応（暫定対応）

### 使用方法
- プログラムモードへの遷移はマニュアルで実施してください。
- TWELITE 無線モジュールをプログラムモードに設定するには、PGMをLO(GND)にした状態でRSTをLO->HIにし、PGM=HIに戻します。(https://sdk.twelite.info/twelite-sdkno/fumuua/fumuua)
- ファームウェアの書き換えメニューを選択する前にプログラムモードにします。
- ファームウェアの書き換えはTWELITE-R,MONOSTICKは1Mbpsに変更していますが、上記デバイスでは38400bps固定としています。

### 問題など
- デバイス一覧が正しくない場合があります（原因・出現条件は不明です）。
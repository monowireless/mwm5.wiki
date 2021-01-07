## [1ada6ed] v1.0.5
TWELITE-R,MONOSTICK以外でFTDI社のFT232,FT230を利用したデバイス(FTDI_GEN)で高速書き込みに対応

- デバイス一覧が正しくない場合があります（原因・出現条件は不明です）。

## [00e2ee0] v1.0.4
TWELITE-R,MONOSTICK以外でFTDI社のFT232,FT230を利用したデバイス(FTDI_GEN)に対応（暫定対応）
- プログラムモードへの遷移はマニュアルで実施してください。
- TWELITE 無線モジュールをプログラムモードに設定するには、PGMをLO(GND)にした状態でRSTをLO->HIにし、PGM=HIに戻します。(https://sdk.twelite.info/twelite-sdkno/fumuua/fumuua)
- ファームウェアの書き換えメニューを選択する前にプログラムモードにします。
- ファームウェアの書き換えはTWELITE-R,MONOSTICKは1Mbpsに変更していますが、上記デバイスでは38400bps固定としています。
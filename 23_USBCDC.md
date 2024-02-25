### 2-3. USBシリアル通信サンプルプロジェクトのインポート

[ビュートローバーARM] の搭載のCPUボード [VS-WRC103LV] には LPCXpresso でソースコードデバッグが可能とする「LPC-Link 接続ポート」が備わっていますが、NXP 純正の [LPC-Link2] は絶版となっているらしく入手が困難です（以前は秋月で2000円台で購入できたよう）。

SWD（Serial Wire Debug）をサポートしたJTAGエミュレータなら可能なのかもしれませんが、せめて追加コスト無しに USB（Universal Serial Bus）を介したシリアル通信で TeraTerm などに `printf()` の出力が出せるようにします。

[<img width="100%" src="files/004-import-usbcdc-1.png" />](files/004-import-usbcdc-1.png "LPC-Link接続ポート")

以下に usbcdc（USB Communications Device Class）のサンプルプロジェクトをインポートする手順を示します。

-----------以下を書くこと---------
1. usbcdcのインポート
2. プロジェクトへのファイルコピー
3. ソースコードの改修
--------------------------------

[ビュートローバーARM]: https://www.vstone.co.jp/products/beauto_rover/index.html "Beauto Rover H8/ARM（ビュートローバー） | ヴイストン株式会社"

[VS-WRC103LV]:https://www.vstone.co.jp/products/vs_wrc103lv/index.html "ARMマイコン搭載CPUボード「VS-WRC103LV」 | ヴイストン株式会社"

[LPC1343]: https://www.nxp.jp/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc1300-arm-cortex-m3/entry-level-32-bit-microcontroller-mcu-based-on-arm-cortex-m3-core:LPC1343FBD48 "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors"

[LPC-Link2]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/lpc-link2:OM13054 "LPC-Link2 | NXP Semiconductors"

- CD-ROM に入っているサンプルではなく、[Vstoneのダウンロードページ] から[「PCとのシリアル通信」サンプル] をダウンロードします。

- 「Quickstart Panel」の「Import project(s)」からダウンロードした zip ファイルをインポートし、`usbcdc (VS-WRC103LV_Sample_Serial_20110118_1531)` を選択します。  

  [<img width="100%" src="files/004-import-usbcdc-2.png" />](files/004-import-usbcdc-2.png "シリアル通信サンプルプロジェクト")

- 念の為、usbcdc の中身を確認しておきましょう。実際にはこの中から幾つかのソースコードをコピーして使うことになります。  

  [<img width="100%" src="files/004-import-usbcdc-3.png" />](files/004-import-usbcdc-2.png "シリアル通信サンプルプロジェクト")

[Vstoneのダウンロードページ]:https://www.vstone.co.jp/products/vs_wrc103lv/download.html#03-6 "VS-WRC103LV - ダウンロード | ヴイストン株式会社"

[「PCとのシリアル通信」サンプル]:https://www.vstone.co.jp/products/vs_wrc103lv/download/VS-WRC103LV_Sample_Serial_20170808.zip "「PCとのシリアル通信」サンプル"

次は「[ビュートローバー用新規プロジェクトの作成]」です。

[ビュートローバー用新規プロジェクトの作成]:https://github.com

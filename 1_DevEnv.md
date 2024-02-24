# 開発環境について（準備中）

## 1. LPCXpressoとLPC1343の準備
ビュートローバーARMに同梱されたCD-ROM中の「ARMマイコン搭載_VS-WRC103LV_取扱説明書_ver01.pdf」は古いので、変更されたLPCXpressoの入手方法に対応した新しい取説を [ダウンロードページ] から入手します。

NXP のアカウント登録後は、次の２つもダウンロードしておきましょう。

- [LPC1311/13/42/43 User manual](https://www.nxp.jp/webapp/Download?colCode=UM10375&lang_cd=ja "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors") … ピン配、メモリマップ、CPUレジスタの使い方などのユーザ・マニュアルです。CPU機能を使いこなすには必須です。

- [AN10973 - Using the LPC13xx low power modes and wake-up times on the LPCXpresso](https://www.nxp.jp/docs/en/application-note/AN10973_-_Using_the_LPC13xx_low_power_modes_and_wake-up_times_on_the_LPCXpresso.zip "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors") … スリープモード、ディープスリープモード、ディープパワーダウンといった消費電力低減機能のサンプルコードと実験結果がまとめられたアプリケーション・ノートです。

※ [LPCXpressoの公式ページ] には、より新しい [MCUXpresso IDE] の利用が促されていますが、LPC1343には未対応のようです。

※ LPCXpressoはMac版もありますが、[VS-WRC103LV] と [USBとの接続に様々な問題] があるため断念し、[Parallels] を介して Windows 版で開発しています。

※ Googleで「[LPCXpresso 日本語化]」を検索して IDE を日本語化することもできるようです（未確認）。

※ LPCXpressoのインストール・ディレクトリにはユーザガイドなど幾つかののPDFがあるので、確認しておくと良いと思います。

[ダウンロードページ]:https://www.vstone.co.jp/products/vs_wrc103lv/download.html#02 "VS-WRC103LV - ダウンロード | ヴイストン株式会社"

[LPCXpressoの公式ページ]:https://www.nxp.jp/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc54000-arm-cortex-m4-/lpcxpresso-ide-v8-2-2:LPCXPRESSO "LPCXpresso IDE v8.2.2 | NXP Semiconductors"

[MCUXpresso IDE]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE "NXP MCU向けMCUXpresso IDE | Linux、Windows、MacOS | NXP Semiconductors | NXP Semiconductors"

[VS-WRC103LV]:https://www.vstone.co.jp/products/vs_wrc103lv/index.html "ARMマイコン搭載CPUボード「VS-WRC103LV」 | ヴイストン株式会社"

[USBとの接続に様々な問題]:https://github.com

[USB In-System Programming with the LPC1300]:https://www.nxp.com/docs/en/application-note/AN10986.pdf "AN10986 USB In-System Programming with the LPC1300"

[Mac シリアルコンソール]:https://www.google.com/search?q=Mac+%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB "Mac シリアルコンソール - Google 検索"

[Parallels]:https://www.parallels.com/jp/products/desktop/ "仮想マシンを利用して、 Mac で Windows を実行します |Parallels Desktop"

[LPCXpresso 日本語化]:https://www.google.com/search?q=lpcxpresso+%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%96 "LPCXpresso 日本語化 - Google 検索"

--------------------------------------------------------------
## 2. CMSISとプロジェクトの準備
[CMSIS] は「Common Microcontroller Software Interface Standard」の略語で、標準化されたCPUとのI/Fが定義されています。この上に [VS-WRC103LV] 用のコードベースを作るイメージです。

[CMSIS]:https://www.arm.com/ja/technologies/cmsis "CMSIS – Arm®"

以下、LPCXpressoがまっさらの状態から新規プロジェクトを作成するまでの流れを説明します。

2-1. [CMSIS_CORE_LPC13xxのインポート]  
2-2. [USBシリアル通信サンプルプロジェクトのインポート]  
2-3. [ビュートローバー用新規プロジェクトの作成]  
2-4. （おまけ）CMSISや [LPCOpenライブラリ] を使った [サンプル・プロジェクトのインポート]

[CMSIS_CORE_LPC13xxのインポート]:https://github.com

[USBシリアル通信サンプルプロジェクトのインポート]:https://github.com

[ビュートローバー用新規プロジェクトの作成]:https://github.com

[LPCOpenライブラリ]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/lpcopen-libraries-and-examples:LPC-OPEN-LIBRARIES "LPCOpenライブラリと例 | NXP Semiconductors"

[サンプル・プロジェクトのインポート]:https://github.com

### 2-1. CMSIS_CORE_LPC13xxのインポート

- LPCXpressoでワークスペースを開きます。ここでは空のワークスペースからはじめていますが、ヴイストン社の [VS-WRC103LV取扱説明書] の「6-4 サンプルプロジェクトのインポートとビルド」が終了したところからでOKです。  

  <img width="50%" src="files/001-welcome.png" />

[VS-WRC103LV取扱説明書]:https://www.vstone.co.jp/products/vs_wrc103lv/download.html#02 "VS-WRC103LV - ダウンロード | ヴイストン株式会社"

- 右下の「Quickstart Panel」から「Import project(s)」を選択し「Project archive(zip)」から「Browse」をクリックします。  

  <img width="50%" src="files/002-import-project.png" />

  あるいはメニューより「File → Import…」を選択し、  

  <img width="50%" src="files/002-import-project-1.png" />

  「General → Existing Projects into Workspace」を選択し「Browse」をクリックしてから、  

  <img width="50%" src="files/002-import-project-2.png" />

  「Select archive file:」を選び「Browse…」をクリックします。  

  <img width="50%" src="files/002-import-project-3.png" />

- LPCXpressoのインストールフォルダ（デフォルトは `C:\nxp\LPCXpresso_8.2.2_650`）から「lpcxpresso → Examples → Legacy」へと進み、  

  <img width="50%" src="files/003-import-archive-1.png" />

  「CMSIS_CORE」から「CMSIS_CORE_Latest.zip」を選択すると、  

  <img width="50%" src="files/003-import-archive-2.png" />

  アーカイブを解凍する準備ができたので「Next」をクリックします。  

  <img width="50%" src="files/003-import-archive-3.png" />

- 多数のプロジェクトの中から「`CMSIS_CORE_LPC13xx(CMSIS_CORE_LPC13xx)`」だけを選択（LPC13Uxxではないので注意）し、「Option」の「Copy projects into workspace」にチェックがついていることを確認したら「Finish」です。  

  <img width="50%" src="files/003-import-archive-4.png" />

- 以上で `CMSIS_CORE_LPC13xx` のインポートは完了です。右上の「Project Explore」で `inc` と `src` の中身を確認しておきましょう。  

  <img width="50%" src="files/003-import-archive-5.png" />

次は「[USBシリアル通信サンプルプロジェクトのインポート]」です。

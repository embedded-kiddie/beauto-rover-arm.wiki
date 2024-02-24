# 開発環境について（TBD）
- [LPCXpressoのインストール]()
- [`CMSIS_CORE_LPC13xx`の設定]()
- [あると良いもの]()
  - スイッチ付きUSBケーブル
  - 充電池
  - コース図
  - プラ板
  - ハーネステープ（自動車用）
  - コネクタ類
  - シリコングリス
  - スペアパーツ

# 各モジュールの概要（TBD）
- [モジュール一覧]()
- [モジュール仕様]()

--------------------------------------------------------------
## LPCXpressoのインストール
ビュートローバーARMに同梱されたCD-ROM中の「ARMマイコン搭載_VS-WRC103LV_取扱説明書_ver01.pdf」は古いので、変更されたLPCXpressoの入手方法に対応した新しい取説を [ダウンロードページ] から入手します。

※ [LPCXpressoの公式ページ] には、より新しい [MCUXpresso IDE] の利用が促されていますが、LPC1343には未対応のようです。

※ LPCXpressoはMac版もありますが、[VS-WRC103LV] と [USBとの接続に様々な問題] があるため断念し、[Parallels] を介して Windows 版で開発しています。

※ Googleで「[LPCXpresso 日本語化]」を検索して IDE を日本語化することもできるようです（未確認）。

※ LPCXpressoのインストール・ディレクトリにはユーザガイドなど幾つかののPDFがあるので、確認しておくと良いと思います。

NXP のアカウント登録後は、次の２つもダウンロードしておきましょう。

- [LPC1311/13/42/43 User manual](https://www.nxp.jp/webapp/Download?colCode=UM10375&lang_cd=ja "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors") … ピン配、メモリマップ、CPUレジスタの使い方などのユーザ・マニュアルです。CPU機能を使いこなすには必須です。

- [AN10973 - Using the LPC13xx low power modes and wake-up times on the LPCXpresso](https://www.nxp.jp/docs/en/application-note/AN10973_-_Using_the_LPC13xx_low_power_modes_and_wake-up_times_on_the_LPCXpresso.zip "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors") … スリープモード、ディープスリープモード、ディープパワーダウンといった消費電力低減機能のサンプルコードと実験結果がまとめられたアプリケーション・ノートです。

[ダウンロードページ]:https://www.vstone.co.jp/products/vs_wrc103lv/download.html#02 "VS-WRC103LV - ダウンロード | ヴイストン株式会社"

[LPCXpressoの公式ページ]:https://www.nxp.jp/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc54000-arm-cortex-m4-/lpcxpresso-ide-v8-2-2:LPCXPRESSO "LPCXpresso IDE v8.2.2 | NXP Semiconductors"

[MCUXpresso IDE]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE "NXP MCU向けMCUXpresso IDE | Linux、Windows、MacOS | NXP Semiconductors | NXP Semiconductors"

[USBとの接続に様々な問題]:https://github.com

[USB In-System Programming with the LPC1300]:https://www.nxp.com/docs/en/application-note/AN10986.pdf "AN10986 USB In-System Programming with the LPC1300"

[Mac シリアルコンソール]:https://www.google.com/search?q=Mac+%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB "Mac シリアルコンソール - Google 検索"

[Parallels]:https://www.parallels.com/jp/products/desktop/ "仮想マシンを利用して、 Mac で Windows を実行します |Parallels Desktop"

[LPCXpresso 日本語化]:https://www.google.com/search?q=lpcxpresso+%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%96 "LPCXpresso 日本語化 - Google 検索"

--------------------------------------------------------------
## `CMSIS_CORE_LPC13xx`の設定
[CMSIS] は「Common Microcontroller Software Interface Standard」の略語で、標準化されたCPUとのI/Fが定義されています。この上に [VS-WRC103LV] 用のコードベースを作るイメージです。

[CMSIS]:https://www.arm.com/ja/technologies/cmsis "CMSIS – Arm®"

以下、LPCXpressoがまっさらの状態から新規プロジェクトを作成するまでの流れを説明します。

1. [CMSIS_CORE_LPC13xxのインポート]
2. [USBシリアル通信デバイスドライバのインポート]
3. [ビュートローバー用新規プロジェクトの作成]
4. （おまけ）CMSISや [LPCOpenライブラリ] を使った [サンプル・プロジェクトのインポート]

[CMSIS_CORE_LPC13xxのインポート]:https://github.com

[USBシリアル通信デバイスドライバのインポート]:https://github.com

[ビュートローバー用新規プロジェクトの作成]:https://github.com

[LPCOpenライブラリ]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/lpcopen-libraries-and-examples:LPC-OPEN-LIBRARIES "LPCOpenライブラリと例 | NXP Semiconductors"

[サンプル・プロジェクトのインポート]:https://github.com

--------------------------------------------------------------
## モジュール一覧
|モジュール名                |.cファイル   |.hファイル   |
|----------------------------|-------------|-------------|
|[GPIO]                      |[src/gpio.c] |[inc/gpio.h] |
|[タイマー]                  |[src/timer.c]|[inc/timer.h]|
|[A/D変換]                   |[src/adc.c]  |[inc/adc.h]  |
|[PWMモーター制御]           |[src/pwm.c]  |[inc/pwm.h]  |
|[ウォッチドッグタイマー]    |[src/wdt.c]  |[inc/wdt.h]  |
|[パワーマネジメントユニット]|[src/pmu.c]  |[inc/pmu.h]  |
|[USBシリアル通信]           |[src/sci.c]  |[inc/sci.h]  |
|[システムクロック]          |[src/clk.c]  |[inc/clk.h]  |
|[バックグラウンド演奏]      |[src/play.c] |[inc/play.h] |
|[ライントレース]            |[src/trace.c]|[inc/trace.h]|
|動作例、ライントレースの起動|[src/main.c] |N/A          |

[GPIO]:https:/www.github.com
[src/gpio.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/gpio.c
[inc/gpio.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/gpio.h

[タイマー]:https:/www.github.com
[src/timer.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/timer.c
[inc/timer.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/timer.h

[A/D変換]:https:/www.github.com
[src/adc.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/adc.c
[inc/adc.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/adc.h

[PWMモーター制御]:https:/www.github.com
[src/pwm.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/pwm.c
[inc/pwm.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/pwm.h

[ウォッチドッグタイマー]:https:/www.github.com
[src/wdt.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/wdt.c
[inc/wdt.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/wdt.h

[パワーマネジメントユニット]:https:/www.github.com
[src/pmu.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/pmu.c
[inc/pmu.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/pmu.h

[USBシリアル通信]:https:/www.github.com
[src/sci.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/sci.c
[inc/sci.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/sci.h

[システムクロック]:https:/www.github.com
[src/clk.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/sys.c
[inc/clk.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/sys.h

[バックグラウンド演奏]:https:/www.github.com
[src/play.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/play.c
[inc/play.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/play.h

[ライントレース]:https:/www.github.com
[src/trace.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/trace.c
[inc/trace.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/trace.h

[src/main.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/main.c

--------------------------------------------------------------
## モジュール仕様
### gpio
### timer
### adc
### pwm
### pmu
### wdt
### clk
### sci
### play
### trace


[ON-OFF制御]: https://monoist.itmedia.co.jp/mn/articles/1004/21/news102.html "オンオフ制御によるライントレースに挑戦：ETロボコンではじめるシステム制御（2）（1/2 ページ） - MONOist"

[PID制御]: https://vstone.co.jp/robotshop/blog/archives/1431 "PD制御を使ったらライントレースロボットが驚きの滑らかさに！ ｜ ロボット専門店のスタッフブログ -ロボットとの共存-"

## 1.1 LPCXpressoとLPC1343の準備
ビュートローバーARMに同梱されたCD-ROM中の「ARMマイコン搭載_VS-WRC103LV_取扱説明書_ver01.pdf」は古いので、変更されたLPCXpressoの入手方法に対応した新しい取説を [ダウンロードページ] から入手します。

NXP のアカウント登録後は、次の２つもダウンロードしておきましょう。

- [LPC1311/13/42/43 User manual](https://www.nxp.jp/webapp/Download?colCode=UM10375&lang_cd=ja "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors") … ピン配、メモリマップ、CPUレジスタの使い方などのユーザ・マニュアルです。CPU機能を使いこなすには必須です。

- [AN10973 - Using the LPC13xx low power modes and wake-up times on the LPCXpresso](https://www.nxp.jp/docs/en/application-note/AN10973_-_Using_the_LPC13xx_low_power_modes_and_wake-up_times_on_the_LPCXpresso.zip "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors") … スリープモード、ディープスリープモード、ディープパワーダウンといった消費電力低減機能のサンプルコードと実験結果がまとめられたアプリケーション・ノートです。

--------------------------------------------------------

※ [LPCXpressoの公式ページ] には、より新しい [MCUXpresso IDE] の利用が促されていますが、LPC1343には未対応のようです。

※ LPCXpressoはMac版もありますが、[VS-WRC103LV] と [USBとの接続に様々な問題] があるため断念し、[Parallels] を介して Windows 版で開発しています。

※ Googleで「[LPCXpresso 日本語化]」を検索して IDE を日本語化することもできるようです（未確認）。

※ LPCXpressoのインストール・ディレクトリにはユーザガイドなど幾つかののPDFがあるので、確認しておくと良いと思います。

[ダウンロードページ]:https://www.vstone.co.jp/products/vs_wrc103lv/download.html#02 "VS-WRC103LV - ダウンロード | ヴイストン株式会社"

[LPCXpressoの公式ページ]:https://www.nxp.jp/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc54000-arm-cortex-m4-/lpcxpresso-ide-v8-2-2:LPCXPRESSO "LPCXpresso IDE v8.2.2 | NXP Semiconductors"

[MCUXpresso IDE]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE "NXP MCU向けMCUXpresso IDE | Linux、Windows、MacOS | NXP Semiconductors | NXP Semiconductors"

[VS-WRC103LV]:https://www.vstone.co.jp/products/vs_wrc103lv/index.html "ARMマイコン搭載CPUボード「VS-WRC103LV」 | ヴイストン株式会社"

[USB In-System Programming with the LPC1300]:https://www.nxp.com/docs/en/application-note/AN10986.pdf "AN10986 USB In-System Programming with the LPC1300"

[Mac シリアルコンソール]:https://www.google.com/search?q=Mac+%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB "Mac シリアルコンソール - Google 検索"

[Parallels]:https://www.parallels.com/jp/products/desktop/ "仮想マシンを利用して、 Mac で Windows を実行します |Parallels Desktop"

[LPCXpresso 日本語化]:https://www.google.com/search?q=lpcxpresso+%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%96 "LPCXpresso 日本語化 - Google 検索"

--------------------------------------------------------

[USBとの接続に様々な問題]:#USBとの接続に様々な問題

### USBとの接続に様々な問題
10年以上前の maxOS 11.7.10 Big Sur のせいか、ビュートローバーのリセットスイッチを押しながら USB をつなげても、デスクトップ上にアイコンが現れません。が、USB をつなげたまま Mac を再起動すると `CRP DISABLED` が現れます。

![CRP DISABLED](files/CRP_DISABLED.png)

「システムレポート」の「ハードウェア → USB」を見ると、確かに `/dev/disk2` にマウントされているのですが、一旦取り外して再び接続するも、`mount` コマンドでも復活させることが出来ません。

![NXP LPC13XX IFLASH](files/NXP_LPC13XX_IFLASH.png)

マウントさえできれば、以下の情報に従い少しは使えるのですが…

- [「USB経由ISP書き込み」をMacで行う](https://www.facebook.com/notes/344084236658509/)
- [Mac用USB-ISPツール](https://os.mbed.com/users/okano/notebook/usb-isp-tool-for-mac/)

--------------------------------------------------------

次は [CMSISのインポートとプロジェクトの作成] です。

[CMSISのインポートとプロジェクトの作成]:https://github.com/embedded-kiddie/beauto-rover-arm/wiki/120_Project "CMSISのインポートとプロジェクトの作成"

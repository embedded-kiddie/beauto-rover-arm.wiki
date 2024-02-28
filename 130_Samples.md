## 1.3 サンプル・プロジェクトの探索

LPCXpresso のインストールディレクトリ、例えば `C:\nxp\LPCXpresso_8.2.2_650\lpcxpresso\Examples` には [ARM Cortex-M ファミリー] 用のサンプル・プロジェクトが収められています。これらをコードリーディングすることは勉強にもなりますし、本リポジトリでもレジスタの使い方や設定順などを参考にしてきました。  

[<img width="100%" src="files/006-samples-1.png" />](files/006-samples-1.png "サンプル・プロジェクト")  
  
サンプル・プロジェクトは、ARM が提供する [CMSIS] をベースとしたものと NXP が提供する [LPCOpen] をベースとしたものがあります。ここでは [LPC1343] に関係するプロジェクトの幾つかを紹介します。

### `Legacy\CMSIS_CORE\CMSIS_CORE_Latest.zip`  
階層化された CMSIS コンポーネントのコア部分です。  
  [<img width="100%" src="files/006-cmsis_components.png" />](files/006-cmsis_components.png "CMSIS Componets")  
  ※ [CMSIS Version6 CMSIS Components] より  

  LPC1343用は `CMSIS_CORE_LPC13xx` ですが、何故か全く同じプロジェクトが `Legacy\NXP` の下にも入っています。[NXP による Code Red の買収] が絡んでいると思いますが、紛らわしいです。

### `LPCOpen\lpcopen_2_05_lpcxpresso_nxp_lpcxpresso_1343.zip`  
  NXP が提供する LPCOpen というドライバ、ミドルウェア上に構築されたサンプル集です。  

  [<img width="100%" src="files/006-LPCOpen.png" />](files/006-LPCOpen.png "lpcopen_2_05_lpcxpresso_nxp_lpcxpresso_1343")  

  興味深いところでは `freertos_blinky` というのがあって、マルチタスクでLチカしています。FreeRTOS といば [Amazon による買収] が有名ですネ。

[CMSIS]:https://www.arm.com/ja/technologies/cmsis "CMSIS – Arm®"

[LPCOpen]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/lpcopen-libraries-and-examples:LPC-OPEN-LIBRARIES "LPCOpenライブラリと例 | NXP Semiconductors"

[LPC1343]:https://www.nxp.jp/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc1300-arm-cortex-m3/entry-level-32-bit-microcontroller-mcu-based-on-arm-cortex-m3-core:LPC1343FBD48 "LPC1343FBD48|Arm Cortex-M3|32-bit MCU | NXP Semiconductors"

[ARM Cortex-M ファミリー]:https://ja.wikipedia.org/wiki/NXP%E3%82%BB%E3%83%9F%E3%82%B3%E3%83%B3%E3%83%80%E3%82%AF%E3%82%BF%E3%83%BC%E3%82%BA#NXP_LPC "NXPセミコンダクターズ - Wikipedia"

[CMSIS Version6 CMSIS Components]:https://arm-software.github.io/CMSIS_6/latest/General/index.html#cmsis_components "CMSIS: Introduction"

[NXP による Code Red の買収]:https://finance.yahoo.com/news/nxp-acquires-code-red-technologies-070000191.html "NXP Acquires Code Red Technologies"

[Amazon による買収]:https://monoist.itmedia.co.jp/mn/articles/2005/27/news042.html "アマゾン買収から2年半、「Amazon FreeRTOS」は最も手頃なRTOSに：リアルタイムOS列伝（2）（1/3 ページ） - MONOist"

### 新規プロジェクト作成時の Wizard 選択について

Quickstart Panel あるいはファイルメニューから新規プロジェクトを作成する際、下図のような選択肢が出てきます。この時の選択肢が上で解説したライブラリというワケです。

[<img width="100%" src="files/006-wizard.png" />](files/006-wizard.png "新規プロジェクト作成時のWizard選択")
  
ちなみに `C Project (semihosted)` は、[USBシリアル通信プロジェクトのインポート] で解説した通り `Redlib (semihost)` が適用され、LPC-Link などでデバッグする際に PC をホストとして IDE のコンソールに `printf()` の出力を表示させたい場合の選択肢と思われます。

[USBシリアル通信プロジェクトのインポート]:https://github.com/embedded-kiddie/beauto-rover-arm/wiki/123_USBCDC#-%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%95%E3%82%8C%E3%82%8B%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 "リンクされるライブラリについて"

--------------------------------------------------------

[目次] のページに戻ります。

[目次]:https://github.com/embedded-kiddie/beauto-rover-arm/wiki

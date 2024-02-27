### 1.2.2 ビュートローバー用新規プロジェクトの作成

ここでは、ビュートローバー用のプロジェクトを CMSIS と紐付けて作成し、コンパイル時に正しく実行ファイルが生成されるようプロジェクトのプロパティを設定する手順を示します。

#### 1. 新規プロジェクトの作成と CMSIS への紐付け

左下の「Quickstart Panel」から「New project…」をクリック、「LPC13xx → C Project」を選択します。

[<img width="100%" src="files/005-my-project-1.png" />](files/005-my-project-1.png "LPC13xx -> C project")

ちなみに「LPCOpen」を選んだ場合は [LPCOpenライブラリ] をインポートすることになり、また「C Project (Semihosted)」は LPCXpresso のコンソールにデバッグ出力（例えば `printf()`）をしてくれる仕掛けを含んだものとなります（要 LPC-Link）。

続いてプロジェクト名を設定し、  

[<img width="100%" src="files/005-my-project-2.png" />](files/005-my-project-2.png "Project name")  

  再び LPC1343 を選択、  

[<img width="100%" src="files/005-my-project-3.png" />](files/005-my-project-3.png "Select target MCU")

CMSIS ライブラリとして `CMSIS_CORE_LPC13xx` を設定、

[<img width="100%" src="files/005-my-project-4.png" />](files/005-my-project-4.png "CMSIS Library Project Selection")

DSPは使わないのでそのままスルーし、

[<img width="100%" src="files/005-my-project-5.png" />](files/005-my-project-5.png "CMSIS DSP Library Project Selection")

もしかしたら SWD(Serial Wire Debug) は使うかもしれないので `SWO` は選択しておきます。

[<img width="100%" src="files/005-my-project-6.png" />](files/005-my-project-6.png "SWO Trace options")

CRP(Code Read Protection) と `src` ディレクトリに加えて `inc` ディレクトリを作成するチェックを入れたら完了です。

[<img width="100%" src="files/005-my-project-7.png" />](files/005-my-project-7.png "Other options")

#### 2. プロジェクト・プロパティの設定
新規プロジェクトを作成後は、プロジェクトのプロパティを修正し、エミュレータ経由で実行するための ARM ELF ファイル `.axf`（ARM Executable Format）を USB 経由の ISP（[In-System Programming]）でフラッシュに書き込むための `.bin` 形式に変換する設定を行います。

作成したプロジェクトのソースコード（何でも良い）をメイン画面に表示させ、メニューから「Project → Properties」を選択します。

[<img width="100%" src="files/005-my-project-8.png" />](files/005-my-project-8.png "Project properties")

「C/C++ Build → Settings」と進み、① All Configuration を選択、② Build steps のタブを選択、③ Post-build steps の Edit ボタンをクリックします。

[<img width="100%" src="files/005-my-project-9.png" />](files/005-my-project-9.png "Build steps")

テキストボックス内の下２行先頭についている「#」（コメント記号）を削除して OK を押したら設定完了です。

[<img width="100%" src="files/005-my-project-a.png" />](files/005-my-project-a.png "Post-build steps")  

[LPCOpenライブラリ]:https://www.nxp.jp/design/design-center/software/development-software/mcuxpresso-software-and-tools-/lpcopen-libraries-and-examples:LPC-OPEN-LIBRARIES "LPCOpenライブラリと例 | NXP Semiconductors"

[C Project (Semihosted)]:https://community.nxp.com/t5/LPCXpresso-IDE-FAQs/What-is-Semihosting/m-p/475390 "What is Semihosting? - NXP Community"

[In-System Programming]:https://ja.wikipedia.org/wiki/In-System_Programming "In-System Programming - Wikipedia"

--------------------------------------------------------

次は [USBシリアル通信プロジェクトのインポート] です。

[USBシリアル通信プロジェクトのインポート]:https://github.com/embedded-kiddie/beauto-rover-arm/wiki/123_USBCDC "USBシリアル通信プロジェクトのインポート"

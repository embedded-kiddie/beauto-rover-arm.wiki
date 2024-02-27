### 1.2.1 CMSIS_CORE_LPC13xxのインポート

#### 1. LPCXpresso の起動
LPCXpressoでワークスペースを開きます。ここでは空のワークスペースからはじめていますが、ヴイストン社の [VS-WRC103LV取扱説明書] の「6-4 サンプルプロジェクトのインポートとビルド」が終了したところからでOKです。  

[<img width="100%" src="files/001-welcome.png" />](files/001-welcome.png "Welcomeページ")

[VS-WRC103LV取扱説明書]:https://www.vstone.co.jp/products/vs_wrc103lv/download.html#02 "VS-WRC103LV - ダウンロード | ヴイストン株式会社"

#### 2. 既存プロジェクトの検索
右下の「Quickstart Panel」から「Import project(s)」を選択し「Project archive(zip)」から「Browse…」をクリックします。

[<img width="100%" src="files/002-import-project.png" />](files/002-import-project.png "プロジェクト・アーカイブのブラウジング")

あるいはメニューより「File → Import…」を選択し、

[<img width="100%" src="files/002-import-project-1.png" />](files/002-import-project-1.png "ファイルのインポート")

「General → Existing Projects into Workspace」を選択後、「Next >」をクリックすることでもたどり着けます。

[<img width="100%" src="files/002-import-project-2.png" />](files/002-import-project-2.png "既存プロジェクトのワークスペースへの取り込み")  

#### 3. CMSISの選択
次に LPCXpressoのインストールフォルダ（デフォルトは `C:\nxp\LPCXpresso_8.2.2_650`）から「lpcxpresso → Examples → Legacy」とディレクトリをたどり、

[<img width="100%" src="files/003-import-archive-1.png" />](files/003-import-archive-1.png "プロジェクト・サンプル（レガシー）")

「CMSIS_CORE」から「CMSIS_CORE_Latest.zip」を選択すると、

[<img width="100%" src="files/003-import-archive-2.png" />](files/003-import-archive-2.png "CMSIS_CORE_Latest.zipを選択")

アーカイブを解凍する準備ができたので「Next >」をクリックします。

[<img width="100%" src="files/003-import-archive-3.png" />](files/003-import-archive-3.png "アーカイブの解凍へ")

#### 4. LPC1343用プロジェクトのインポート
解凍されたアーカイブ中の多数のプロジェクトの中から「`CMSIS_CORE_LPC13xx(CMSIS_CORE_LPC13xx)`」だけを選択（LPC13Uxxではないので注意）し、「Option」の「Copy projects into workspace」にチェックがついていることを確認したら「Finish」です。

[<img width="100%" src="files/003-import-archive-4.png" />](003-import-archive-4.png "LPC1343用CMSISの選択")

以上で `CMSIS_CORE_LPC13xx` のインポートは完了です。左上の「Project Explore」で `inc` と `src` の中身を確認しておきましょう。

[<img width="100%" src="files/003-import-archive-5.png" />](files/003-import-archive-5.png "インポートの完了")
--------------------------------------------------------

次は [ビュートローバー用新規プロジェクトの作成] です。

[ビュートローバー用新規プロジェクトの作成]:https://github.com/embedded-kiddie/beauto-rover-arm/wiki/122_MyProject "ビュートローバー用新規プロジェクトの作成"

<meta name="robots" content="noindex, nofollow">

<style>
  body {
    max-width: 900px;
    margin: 0 auto;
    padding: 40px 20px;
    font-family: 'Helvetica Neue', Arial, 'Hiragino Kaku Gothic ProN', 'Hiragino Sans', Meiryo, sans-serif;
    line-height: 1.8;
    color: #333;
    background-color: #fafafa;
    word-wrap: break-word;
  }
  img {
    display: block;
    margin: 30px auto;
    max-width: 100%;
    height: auto;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  }
  h1 {
    border-bottom: 3px solid #333;
    padding-bottom: 10px;
    margin-top: 2em;
    margin-bottom: 1em;
    color: #111;
  }
  h1:first-child {
    margin-top: 0;
  }
  h2 {
    border-bottom: 2px solid #ddd;
    padding-bottom: 8px;
    margin-top: 2.5em;
    margin-bottom: 1em;
    color: #1a1a1a;
  }
  h3 {
    margin-top: 2em;
    margin-bottom: 0.8em;
    color: #0078D7;
    border-left: 4px solid #0078D7;
    padding-left: 10px;
  }
  p {
    margin-bottom: 1.2em;
  }
  ul, ol {
    margin-bottom: 1.5em;
    padding-left: 1.5em;
  }
  li {
    margin-bottom: 0.5em;
  }
  blockquote {
    margin: 1.5em 0;
    padding: 10px 20px;
    border-left: 5px solid #ff9800;
    background-color: #fff8e1;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin-bottom: 30px;
    background-color: #fff;
    box-shadow: 0 2px 5px rgba(0,0,0,0.05);
  }
  th, td {
    border: 1px solid #ddd;
    padding: 12px 15px;
    text-align: left;
    vertical-align: top;
  }
  th {
    background-color: #f5f5f5;
    font-weight: bold;
    text-align: center;
  }
  td:first-child {
    text-align: center;
    font-weight: bold;
    color: #0078D7;
    width: 50px;
  }
  .info-box {
    background-color: #eaf2f8;
    padding: 15px;
    border-radius: 8px;
    margin-bottom: 30px;
    border-left: 5px solid #0078D7;
  }
  
  /* --- リンク用のスタイル設定 --- */
  h1, h2, h3, h4, strong[id] {
    scroll-margin-top: 30px;
  }
  a.internal-link {
    color: #0078D7;
    text-decoration: none;
    border-bottom: 1px dashed #0078D7;
    font-weight: bold;
    transition: all 0.2s;
  }
  a.internal-link:hover {
    background-color: #eaf2f8;
  }
  a.external-link {
    color: #d84315;
    text-decoration: underline;
    font-weight: bold;
  }
  a.external-link:hover {
    color: #bf360c;
  }
</style>

# 5D+ AUTO TAG - ユーザーマニュアル

<div class="info-box">
  <strong>🌐 公式リンク</strong>
  <ul style="margin-top: 8px; margin-bottom: 0;">
    <li>公式サイト: <a href="https://5dplus.info" target="_blank" class="external-link">https://5dplus.info</a></li>
    <li>Facebookページ: <a href="https://www.facebook.com/5dplus.sketchup/" target="_blank" class="external-link">facebook.com/5dplus.sketchup</a></li>
  </ul>
</div>

## はじめに (Introduce)
5D+ Auto Tagは、タグの適用と管理を簡略化するための拡張機能です。

## 主な機能 (Key features)
* 線種、色、テクスチャを含めて、タグをSketchUpファイルにエクスポート/インポートします。
* 線種と色を含めて、タグをExcelファイルにエクスポート/インポートします。
* タグの命名規則を定義することで、タグフォルダを自動的に作成します。
* グループ/コンポーネントの名前に基づいて、タグを自動的に割り当てます。
* タグのクイック割り当て機能。
* サンプル（抽出・適用）ツール。

---

<h1 id="features-ui">機能とユーザーインターフェース (FEATURES & USER INTERFACE)</h1>

<h2 id="a-menus">A. メニュー (MENUS)</h2>

### A.1. ツールバーアイコン
ツールバーのアイコンをクリックすると、**「メインダイアログ (Main Dialog)」** が開きます。（詳細: <a href="#b1-main-dialog" class="internal-link">👉 B.1 を参照</a>）

### A.2. 拡張機能メニュー
`拡張機能メニュー > 5D+ > 5D+ Auto Tag` には以下のメニューが含まれます：

* **Main Dialog (メインダイアログ):** メインダイアログを開きます。（詳細: <a href="#b1-main-dialog" class="internal-link">👉 B.1 を参照</a>）
* **Color by Tag (タグ別カラー):** 「タグ別カラー」モードをオンにします。
* **Sample Tool (サンプルツール):** タグまたはマテリアルのプロパティを一致（コピー＆ペースト）させます。（詳細: <a href="#d-sample-tool" class="internal-link">👉 D. サンプルツール を参照</a>）
* **Create Tag Folder (タグフォルダの作成):** タグフォルダを自動的に作成します。
* **Tag Object by Name (名前でオブジェクトにタグ付け):** エンティティ（オブジェクト）の名前に基づいてタグを自動的に割り当てます。
* **Custom Tag Mapping (カスタムタグマッピング):** 「カスタムタグマッピング」ダイアログを開きます。（詳細: <a href="#b2-custom-tag-mapping" class="internal-link">👉 B.2 を参照</a>）
* **Tag Entities (エンティティにタグ付け):** ネストされたグループを開くことなく、エンティティにタグを付けます。

これらのメニューにあるすべてのコマンドは、ショートカットキーに割り当てることができます。

---

<h2 id="b-dialogs">B. ダイアログ (DIALOGS)</h2>

この拡張機能には2つのメインダイアログがあります：
1. **メインダイアログ** （詳細: <a href="#b1-main-dialog" class="internal-link">👉 B.1 を参照</a>）
2. **カスタムタグマッピング** （詳細: <a href="#b2-custom-tag-mapping" class="internal-link">👉 B.2 を参照</a>）

<h3 id="b1-main-dialog">B.1. メインダイアログ (Main Dialog)</h3>
このダイアログには、「<a href="#b1-1-tags-in-model" class="internal-link">Tags in model（モデル内のタグ）</a>」と「<a href="#b1-2-tags-from-excel" class="internal-link">Tags from Excel（Excelからのタグ）</a>」の2つのタブが含まれています。

<h4 id="b1-1-tags-in-model">1.1. Tags in model (モデル内のタグ)</h4>
このタブには、モデル内のすべてのタグが含まれています。

<img src="https://paper-attachments.dropboxusercontent.com/s_0CD12A1BF2B52F6C528FA3712FA413A91493F4876CDF0DE334EA5DB57C45ECCF_1724395544161_note_1_dialog_main.png" width="90%">

このタブの機能リストは以下の通りです：

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>Tags in model</strong><br>このタブを開きます。</td></tr>
    <tr><td>2</td><td><strong>Tags from Excel</strong><br>「Tags from Excel」タブを開きます。（詳細: <a href="#b1-2-tags-from-excel" class="internal-link">👉 B.1.2 を参照</a>）</td></tr>
    <tr><td>3</td><td><strong>Sample Tool (サンプルツール)</strong><br>あるオブジェクトから別のオブジェクトへサンプルのプロパティをコピーします。（詳細: <a href="#d-sample-tool" class="internal-link">👉 D. サンプルツール を参照</a>）<br><br><ul><li>「タグ別カラー」が<strong>オン</strong>の場合、ツールは「サンプルタグツール」として機能します。</li><li>「タグ別カラー」が<strong>オフ</strong>の場合、ツールは「サンプルマテリアルツール」として機能します。</li></ul>これが主要機能の一つです。</td></tr>
    <tr><td>4</td><td><strong>Search box (検索ボックス)</strong><br>タグ名の一部を入力してタグを検索できます。<br>入力後、「Enter」キーを押すと新しいタグを作成できます。</td></tr>
    <tr><td>5</td><td><strong>Settings (設定)</strong><br>「設定」パネルを開きます。（詳細: <a href="#c1-settings" class="internal-link">👉 C.1 を参照</a>）</td></tr>
    <tr><td>6</td><td><strong>Pinned Tags (ピン留めされたタグ)</strong><br>ユーザーによってピン留めされたタグです。<br><br><ul><li>このタグはユーザーが解除するまで保存されます。</li><li>クリックすると、オブジェクトにそのタグを割り当てることができます。</li><li>タグがモデル内に存在する場合、「目のアイコン」をクリックしてタグの表示/非表示を切り替えることができます。</li></ul></td></tr>
    <tr><td>7</td><td><strong>Highlight Tag (ハイライトタグ)</strong><br>現在の選択範囲のタグ、または最近使用したタグを表示します。<br><br><ul><li>オブジェクトが選択されている場合は、そのタグが表示されます。</li><li>オブジェクトが選択されていない場合は、最近使用したタグが表示されます。</li></ul></td></tr>
    <tr><td>8</td><td><strong>Tags List (タグリスト)</strong><br>モデル内のすべてのタグのリストです。<br><br>機能は以下の通りです：<br><ul><li>ヘッダーをクリックすると、色、表示/非表示、名前、破線、ピン留め状態で列をソート（並べ替え）します。</li><li>「目のアイコン」をクリックしてタグの表示/非表示を切り替えます。</li><li><code>Ctrl</code> + 「目のアイコン」をクリックして、そのタグの分離（Isolate）を切り替えます。</li><li>オブジェクトを選択した状態でタグ名をクリックすると、タグを素早く割り当てられます。</li><li>タグ名をダブルクリックすると名前を変更できます。</li><li>「Default」をクリックすると線種を変更できます。</li><li>「ピンのアイコン」をクリックしてタグをピン留めします。</li></ul></td></tr>
    <tr><td>9</td><td><strong>Context Menu (コンテキストメニュー)</strong><br>タグ名の上で右クリックするとメニューが表示されます。<br><br>機能は以下の通りです：<br><ul><li>「すべてのタグをオンにする (Turn on all tags)」を選択すると、すべてのタグが表示されます。</li><li>「すべてのタグをオフにする (Turn off all tags)」を選択すると、「Untagged」以外のすべてのタグが非表示になります。</li><li>「選択したタグを分離 (Isolate selected tag)」を選択すると、選択したタグと「Untagged」以外のすべてのタグが非表示になります。</li><li>「すべてのシーンで表示にする (Set visible all scenes)」を選択すると、選択したタグをすべてのシーンでオン/オフにします。</li><li>「タグの削除 (Delete tag)」を選択すると、モデルからタグを削除します。</li></ul></td></tr>
    <tr><td>10</td><td><strong>Color by Tag (タグ別カラー)</strong><br>タグ別カラーモードをオンにします。</td></tr>
    <tr><td>11</td><td><strong>Auto Tag Folder (自動タグフォルダ)</strong><br>「Tag to Tag Folder」のルールに従ってタグ用のフォルダを自動作成します。（詳細: <a href="#b2-1-tag-to-tag-folder" class="internal-link">👉 2.1 を参照</a>）</td></tr>
    <tr><td>12</td><td><strong>Auto Tag By Name (名前による自動タグ付け)</strong><br>「Object Name to Tag」のルールに従って、オブジェクトの名前に基づいてタグを自動的に割り当てます。（詳細: <a href="#b2-2-object-name-to-tag" class="internal-link">👉 2.2 を参照</a>）</td></tr>
    <tr><td>13</td><td><strong>Import Tags from SketchUp (SketchUpからタグをインポート)</strong><br>モデルにタグをインポートするためのSketchUpファイルを選択するパネルを開きます。<br><br>これは主要機能の一つです。SketchUpファイルからすべての線種、色、タグの画像（テクスチャ）を現在のモデルに取り込み、同じ名前のタグが存在する場合はその属性を上書きします。</td></tr>
    <tr><td>14</td><td><strong>Export Tags (タグのエクスポート)</strong><br>「タグのエクスポート」パネルを開きます。（詳細: <a href="#c2-export-tags" class="internal-link">👉 C.2 を参照</a>）</td></tr>
    <tr><td>15</td><td><strong>Compact Mode / Full Mode (コンパクトモード / フルモード)</strong><br>UIのコンパクトモードとフルモードを切り替えます。</td></tr>
  </tbody>
</table>

<h4 id="b1-2-tags-from-excel">1.2. Tags from Excel (Excelからのタグ)</h4>
このタブには、デフォルトのExcelファイルからのタグのリストが含まれています。

<img src="https://paper-attachments.dropboxusercontent.com/s_0CD12A1BF2B52F6C528FA3712FA413A91493F4876CDF0DE334EA5DB57C45ECCF_1724393805772_note_3_dialog_excel.png" width="90%">

このタブの機能リストは以下の通りです：

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>Browse File (ファイルを参照)</strong><br>データを読み込むためのExcelファイルを選択するパネルを開きます。</td></tr>
    <tr><td>2</td><td><strong>Save (保存)</strong><br>ファイルの読み込み後の内容をデフォルトデータとして保存します。<br><br>読み込み後のファイルの内容は、ユーザーが「設定」パネルで「すべてリセット (Reset All)」を選択するまでデフォルトとして使用されます。（詳細: <a href="#c1-settings" class="internal-link">👉 C.1 を参照</a>）</td></tr>
    <tr><td>3</td><td><strong>List of Data (データのリスト)</strong><br>最近読み込んだExcelファイル、または以前にデフォルトとして保存されたデータのリストを表示します。<br><br>機能は以下の通りです：<br><ul><li>チェックボックスをクリックして、モデルにインポートするタグを選択します。</li><li>オブジェクトを選択した状態でタグの行をクリックすると、タグを素早く割り当て、モデルにタグをインポートします。</li></ul>Excelファイルの最初の列がタグ名として使用されます。Excelファイルの構造に応じて、このリストは異なる内容を表示できます。参考として、「設定」パネルの「サンプルのダウンロード」からサンプルExcelファイルをダウンロードしてください。（詳細: <a href="#c1-settings" class="internal-link">👉 C.1 を参照</a>）</td></tr>
    <tr><td>4</td><td><strong>Import (インポート)</strong><br>チェックを入れたタグをモデルにインポートします。<br><br>「Tags in model」タブに切り替えると、インポートされたすべてのタグを確認できます。（詳細: <a href="#b1-1-tags-in-model" class="internal-link">👉 1.1 を参照</a>）</td></tr>
  </tbody>
</table>

<h3 id="b2-custom-tag-mapping">B.2. Custom Tag Mapping (カスタムタグマッピング)</h3>
このダイアログには、「Tag to Tag Folder」と「Object Name to Tag」の2つのタブが含まれています。

<h4 id="b2-1-tag-to-tag-folder">2.1. Tag to Tag Folder (タグからタグフォルダへ)</h4>
このタブは、タグからタグフォルダへのマッピングルールをカスタマイズするためのものです。
ユーザーが「自動タグフォルダ作成」機能を使用すると、これらのルールが適用されてタグがタグフォルダに移動します。

<img src="https://paper-attachments.dropboxusercontent.com/s_0CD12A1BF2B52F6C528FA3712FA413A91493F4876CDF0DE334EA5DB57C45ECCF_1724393827131_note_6_tag_folder.png" width="90%">

このタブの機能リストは以下の通りです：
*(画像の上にマウスを置くと、表内の対応する機能が表示されます)*

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>Folder &lt; Tag</strong><br>「Tag to Tag Folder」タブ（このタブ）を開きます。</td></tr>
    <tr><td>2</td><td><strong>Tag &lt; Name</strong><br>「Object Name to Tag」タブを開きます。（詳細: <a href="#b2-2-object-name-to-tag" class="internal-link">👉 2.2 を参照</a>）</td></tr>
    <tr><td>3</td><td><strong>Load (読み込み)</strong><br>以前にエクスポートしたファイルからルールを読み込みます。</td></tr>
    <tr><td>4</td><td><strong>Export (エクスポート)</strong><br>ルールをファイルにエクスポートします。</td></tr>
    <tr><td>5</td><td><strong>Folder name (フォルダ名)</strong><br>ルールに一致した場合にタグが移動されるフォルダの名前です。</td></tr>
    <tr><td>6</td><td><strong>Tag name includes (タグ名に含まれる文字)</strong><br>タグ名に含まれる文字列です。<br><br>複数のタグを同じフォルダに入れる場合、スペースを入れずにカンマ（<code>,</code>）で文字列を区切ることができます。<br><br>小文字・大文字のすべての文字が受け入れられます。</td></tr>
    <tr><td>7</td><td><strong>Remove (削除)</strong><br>行を削除します。</td></tr>
    <tr><td>8</td><td><strong>Add (追加)</strong><br>新しい行を追加します。</td></tr>
    <tr><td>9</td><td><strong>Reset (リセット)</strong><br>ルールをデフォルトに戻します。</td></tr>
    <tr><td>10</td><td><strong>Save (保存)</strong><br>ルールをデフォルトとして保存します。</td></tr>
  </tbody>
</table>

<h4 id="b2-2-object-name-to-tag">2.2. Object Name to Tag (オブジェクト名からタグへ)</h4>
このタブは、オブジェクト名からタグへのマッピングルールをカスタマイズするためのものです。
ユーザーが「名前による自動タグ付け」機能を使用すると、これらのルールが適用されてエンティティに自動的にタグが割り当てられます。

<img src="https://paper-attachments.dropboxusercontent.com/s_0CD12A1BF2B52F6C528FA3712FA413A91493F4876CDF0DE334EA5DB57C45ECCF_1724393930681_note_7_tag_name.png" width="90%">

このタブの機能リストは以下の通りです：

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>Folder &lt; Tag</strong><br>「Tag to Tag Folder」タブを開きます。（詳細: <a href="#b2-1-tag-to-tag-folder" class="internal-link">👉 2.1 を参照</a>）</td></tr>
    <tr><td>2</td><td><strong>Tag &lt; Name</strong><br>「Object Name to Tag」タブ（このタブ）を開きます。</td></tr>
    <tr><td>3</td><td><strong>Load (読み込み)</strong><br>以前にエクスポートしたファイルからルールを読み込みます。</td></tr>
    <tr><td>4</td><td><strong>Export (エクスポート)</strong><br>ルールをファイルにエクスポートします。</td></tr>
    <tr><td>5</td><td><strong>Tag name (タグ名)</strong><br>ルールに一致した場合にオブジェクトに割り当てられるタグの名前です。</td></tr>
    <tr><td>6</td><td><strong>Object name includes (オブジェクト名に含まれる文字)</strong><br>オブジェクトのインスタンス名（定義名ではありません）に含まれる文字列です。<br><br>小文字・大文字のすべての文字が受け入れられます。</td></tr>
    <tr><td>7</td><td><strong>Remove (削除)</strong><br>行を削除します。</td></tr>
    <tr><td>8</td><td><strong>Add (追加)</strong><br>新しい行を追加します。</td></tr>
    <tr><td>9</td><td><strong>Save (保存)</strong><br>ルールをデフォルトとして保存します。</td></tr>
    <tr><td>10</td><td><strong>Reset (リセット)</strong><br>ルールをデフォルトに戻します。</td></tr>
  </tbody>
</table>

---

<h2 id="c-panels">C. パネル (PANELS)</h2>

<h3 id="c1-settings">C.1. Settings (設定)</h3>
このパネルは、ユーザーがグローバル設定を制御するためのものです。

<img src="https://paper-attachments.dropboxusercontent.com/s_0CD12A1BF2B52F6C528FA3712FA413A91493F4876CDF0DE334EA5DB57C45ECCF_1724394652672_note_4_settings.png" width="60%">

このパネルの機能リストは以下の通りです：

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>Select Language (言語の選択)</strong><br>以下の言語リストから選択します：<br><ul><li>Chinese (zh-CN) - 中国語</li><li>English (en-US) - 英語</li><li>Portuguese (pt-BR) - ポルトガル語</li><li>Spain (es-ES) - スペイン語</li><li>Thai (th-TH) - タイ語</li><li>Vietnamese (vi-VN) - ベトナム語</li></ul></td></tr>
    <tr><td>2</td><td><strong>Custom Tag Mapping (カスタムタグマッピング)</strong><br>「カスタムタグマッピング」ダイアログを開きます。（詳細: <a href="#b2-custom-tag-mapping" class="internal-link">👉 B.2 を参照</a>）</td></tr>
    <tr><td>3</td><td><strong>Download Sample (サンプルのダウンロード)</strong><br>拡張機能が正しくインポートできるファイルの参照構造を備えたExcelファイルや、おまけのカラーパレット（SketchUpファイル）をダウンロードするリンクを開きます。</td></tr>
    <tr><td>4</td><td><strong>User Manual (ユーザーマニュアル)</strong><br>ユーザーマニュアル（このドキュメント）へのリンクを開きます。</td></tr>
    <tr><td>5</td><td><strong>More Extensions (他の拡張機能)</strong><br>Lemon Squeezyの「5D+ SketchUp Store」にアクセスし、他のSketchUp拡張機能やテンプレートを探します。</td></tr>
    <tr><td>6</td><td><strong>Reset All (すべてリセット)</strong><br>メインダイアログのすべてのカスタマイズをデフォルトにリセットします。（詳細: <a href="#b1-main-dialog" class="internal-link">👉 B.1 を参照</a>）</td></tr>
    <tr><td>7</td><td><strong>Support (サポート)</strong><br>この拡張機能を気に入っていただけたら、コーヒーをおごってください。🥰</td></tr>
    <tr><td>8</td><td><strong>Version Name and Release date (バージョン名とリリース日)</strong><br>リリースノートへのリンクを開きます。</td></tr>
  </tbody>
</table>

<h3 id="c2-export-tags">C.2. Export Tags (タグのエクスポート)</h3>
このパネルは、タグをエクスポートする際のユーザーオプション用です。
「タグのエクスポート」は、シーン内のすべてのタグをSketchUpファイルやExcelテーブルにエクスポートして、後で再インポートしたり別のシーンに取り込んだりできるようにするために使用されます。

このパネルには「SketchUpへエクスポート (Export to SketchUp)」と「Excelへエクスポート (Export to Excel)」の2つの機能があります。

* **"Export to SketchUp"** を使用した場合、すべてのタグプロパティ（線種、色、テクスチャ）が保持されます。
* **"Export to Excel"** を使用した場合、線種と色は保持されますが、タグに適用された**テクスチャは保持されません**。

Curic Sectionを使用している場合は、断面のテクスチャを保持するために必ず「Export to SketchUp」を使用してください。

<img src="https://paper-attachments.dropboxusercontent.com/s_0CD12A1BF2B52F6C528FA3712FA413A91493F4876CDF0DE334EA5DB57C45ECCF_1724394956921_panel_export_tags.png" width="60%">

<h3 id="c3-import-tags">C.3. Import Tags (タグのインポート)</h3>
このボタンから、以前にエクスポートしたタグをインポートできます。ファイル内に現在存在するすべてのタグを上書き/更新し、残りのタグを追加します。

---

<h2 id="d-sample-tool">D. サンプルツール (SAMPLE TOOL)</h2>
あるエンティティから別のエンティティへプロパティをコピーします。
**「見たままのものが得られます（What you see is what you get）」**

**1. 使い方 (HOW TO USE?)**
サンプルツールは、あるオブジェクトから別のオブジェクトへマテリアルやタグのプロパティをコピーします。これはネイティブの「タグツール（Paintバケツなど）」と同じように機能しますが、追加の機能を備えています。

* 「タグ別カラー」が **オン** の場合、元のタグツールとして機能します。
* 「タグ別カラー」が **オフ** の場合、元のペイント（マテリアル）ツールとして機能します。

**① ツールを有効にした後、まずは「ピッカー（抽出）モード」になります。**
エンティティの上にマウスを置くと、ピッカーアイコンの横にある小さなボックスに以下の情報が表示されます：
* タグ名とタグの色。
* マウスが置かれているエンティティの種類。

> *エンティティの種類は、グループ、コンポーネント、動的コンポーネント、ライブコンポーネント、画像、面、エッジのいずれかです。*
> *ピッカーは選択したエンティティのすべてのプロパティ（マテリアルとタグ）を記憶するため、マテリアルとタグのピッカーモードを切り替える必要はありません。*

<img src="https://lemonsqueezy.imgix.net/uploads/picker_material_1_071352100_1703661787.png?ixlib=php-3.3.1&s=a27e7be9a4607692ad2c64a2c45f5bad" width="40%">
<img src="https://lemonsqueezy.imgix.net/uploads/dropper_material_1_025912000_1703661812.png?ixlib=php-3.3.1&s=30acba45e0bd10ea50abe360e360f8f6" width="40%">

**②「ソース（コピー元）」のエンティティをクリックすると、ツールは「スポイト（適用）モード」に切り替わります。**
ピッカーアイコンがスポイトアイコンに変わります。
スポイトモードでは、情報ボックスに以下のプロパティが表示されます：
* 「ソース」エンティティのタグの色の小さなプレビュー。
* 「ターゲット（適用先）」エンティティのタグ名とタグの色。
* マウスが置かれている「ターゲット」エンティティの種類。

`TAB` キーを押すことで、以下の3つのモードを切り替えることができます：
* **白い背景**: 最上位レベルのグループまたはコンポーネントを更新します。
* **青い背景**: 最も深くネストされた（入れ子になった）グループまたはコンポーネントを更新します。
* **黒い背景**: 面またはエッジのみを更新します。

サンプルのプロパティを変更したい場合は、`ALT` キーを押して「ピッカーモード」に戻ります。

**③ クリックすると、「ソース」エンティティのプロパティが「ターゲット」エンティティにコピー（適用）されます。**

---
*ユーザーマニュアルの終わり*
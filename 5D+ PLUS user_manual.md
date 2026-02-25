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

# 5D+ PLUS - ユーザーマニュアル

<div class="info-box">
  <strong>🌐 公式リンク</strong>
  <ul style="margin-top: 8px; margin-bottom: 0;">
    <li>公式サイト: <a href="https://5dplus.info" target="_blank" class="external-link">https://5dplus.info</a></li>
    <li>Facebookページ: <a href="https://www.facebook.com/5dplus.sketchup/" target="_blank" class="external-link">facebook.com/5dplus.sketchup</a></li>
    <li><a href="#v1-8-0-update" class="internal-link">v1.8.0のアップデートについて</a></li>
  </ul>
</div>

## “情報モデリングの自動化”
<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737698369393_update_01.png" width="90%">

## はじめに
5D+ Plusは、施工図面の作成を簡素化・同期化・自動化し、複数ファイルにまたがるプロジェクトのあらゆるフェーズにおいてモデルから情報を提供・取得できるSketchUp用拡張機能です。

## 主な機能
* ワンクリックで複数のシーンを自動作成。
* <a href="https://gumroad.com/a/749603283/XfPGm" target="_blank" class="external-link">Curic Section</a> と連携し、断面のハッチングを自動作成。
* 座標点から敷地境界を自動描画。
* 平面図、立面図、断面図用の建設グリッド（通り芯）を自動作成。
* 要素のラベルを自動作成。
* 建物要素をIFCクラスに自動分類。
* 原点とレイヤを保持したまま2D DXFファイルをエクスポート。
* ほぼすべての項目をカスタマイズ可能。

## クイックスタート
1. <a href="#a2-building-information" class="internal-link">建物情報ダイアログ</a> で建物の階高と名称を設定します。
2. <a href="#b5-auto-scene" class="internal-link">自動シーンパネル</a> を使ってシーンを作成します。複数のシーンを一度に作成可能です。
3. <a href="#b6-grids" class="internal-link">レベルグリッド＆柱グリッド</a> を使用してグリッドを追加します。
4. <a href="#b7-auto-annotation" class="internal-link">自動注釈パネル</a> で注釈を追加します。
5. 必要に応じて <a href="#b10-2d-drawing" class="internal-link">2D図面パネル</a> でDXFにエクスポートするか、LayOutに送信して図面を仕上げます。
6. 他のBIMツールと連携する必要がある場合は、<a href="#b9-auto-ifc" class="internal-link">自動IFCパネル</a> でIFCに変換し、エクスポートします。

この拡張機能は、<a href="#a-dialogs" class="internal-link">ダイアログ</a>、<a href="#b-panels" class="internal-link">パネル</a>、<a href="#e-menus-commands" class="internal-link">メニューとコマンド</a>からアクセスできる様々な機能を提供します。各インターフェース要素は、ワークフローを合理化し、SketchUpでの作業効率を向上させるように設計されています。各機能の詳細は以下をご覧ください。

---

<h1 id="a-dialogs">A. ダイアログ</h1>
5D+ Plusには5つのダイアログがあります: <a href="#a1-main-dialog" class="internal-link">メイン</a>、<a href="#a2-building-information" class="internal-link">建物情報</a>、<a href="#a3-draw-boundary" class="internal-link">境界の描画</a>、<a href="#d-customizing" class="internal-link">カスタム設定</a>、および<a href="#g-license" class="internal-link">ライセンス</a>。

<h2 id="a1-main-dialog">A.1. メインダイアログ</h2>
(1) をクリックすると5D+ SketchUpの公式サイトが開き、(2) をクリックすると <a href="#b1-settings" class="internal-link">設定パネル</a> が開きます。
ダイアログのメインエリア (3) は以下の3つのセクションで構成されています。
* <a href="#a1-1-scenes" class="internal-link">シーン</a>
* <a href="#a1-2-styles" class="internal-link">スタイル</a>
* <a href="#a1-3-information" class="internal-link">情報ツール</a>

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738817897423_images_01_main.png" width="90%">

<h3 id="a1-1-scenes">A.1.1. シーン</h3>
通常、図面を作成するには、カメラ位置と視線方向の選択、表示スタイルの選択、オブジェクトの表示/非表示を切り替えるタグのオンオフなど、一連の作業を組み合わせてシーンを作成します。これは反復的な作業であり、特に複数ファイルのプロジェクトで作業する場合、設定済みのSketchUpテンプレートファイルを使用していても、退屈で不整合が生じやすくなります。

<a href="#b5-auto-scene" class="internal-link">自動シーン</a> 機能を使用すると、SketchUpテンプレートファイルがなくても、事前設定された構成を使用してこれらのタスクを完全に自動化および同期できます。さらに、シーンの更新時に変更された可能性のあるカメラ位置の復元や、LayOutでのレイアウト表示時の図面のズレ防止など、一般的な問題を修正する便利な機能も含まれています。
このセクションでは、数回のクリックで施工図面用のシーンを作成できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738817926626_images_02_main_scenes.png" width="90%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>カスタムシーンの追加</strong><br>現在のビューからシーンをすばやく作成または複製します。</td></tr>
    <tr><td>2</td><td><strong>ビュー境界</strong><br>ビュー境界、クリッピングマスク、用紙に関連する <a href="#b2-view-bounds" class="internal-link">ビュー境界パネル</a> を開きます。</td></tr>
    <tr><td>3</td><td><strong>タグの表示設定</strong><br><a href="#b3-tags-visibility" class="internal-link">タグ表示設定パネル</a> を開き、リストからタグの表示状態を選択します。</td></tr>
    <tr><td>4</td><td><strong>シーンの更新</strong><br>現在のシーンのタグ表示設定を、<a href="#d2-scenes-customization" class="internal-link">シーンのカスタマイズ</a> で指定されたデフォルトに復元します。<br><br>シーンが断面シーンでCuric Sectionを使用している場合、このボタンはユーザーがスケールを変更したりモデルを変更した際に、ハッチングと断面カットの線幅も更新します。<br><br>ボタンの色はCuric Sectionハッチングの状態に応じて変化します:<br>1. <strong>黒</strong>: シーンはCuric Sectionを使用していません。<br>2. <strong>赤</strong>: シーンはCuric Sectionを使用しており、更新してハッチングを再描画できます。</td></tr>
    <tr><td>5</td><td><strong>Curic Section</strong><br>この機能は、<a href="https://curic.gumroad.com/l/curic_section" target="_blank" class="external-link">Curic Section</a> 拡張機能（フルバージョン）がインストールされ、有効になっている場合のみ利用可能です。<br><br>現在のシーンに対してCuric Sectionのオン/オフを切り替えます。この機能を使用するには、有料版のCuric Sectionがインストールされている必要があります。無料版(Lite)では5D+ Plusと連携するためのすべての機能が備わっていません。<br><br>初めてこのボタンをオンにした際、「Curic Sectionテンプレート」をモデルに読み込むかどうかを尋ねるメッセージが表示されます。カスタム設定で指定されていない場合は、デフォルトのテンプレートが使用されます。<br><br>独自のテンプレートをデフォルトとして使用するには、カスタム <a href="#d5-2-curic-section-folder" class="internal-link">Curic Sectionフォルダ</a> をセットアップする必要があります。</td></tr>
    <tr><td>6</td><td><strong>シーンスケール</strong><br>選択可能なスケール（メートル法）のドロップダウンリストを開きます。このリストのスケールは追加または削除できます。<br><br>選択したスケールは、Curic Sectionのハッチングのスケール、および <a href="#b6-1-level-grid" class="internal-link">レベルグリッド</a>、<a href="#b6-2-column-grid" class="internal-link">柱グリッド</a>、<a href="#b7-auto-annotation" class="internal-link">自動注釈</a> 機能で作成されるシンボルや寸法距離のスケールに影響します。<br><br>スケールはシーンごとに保存されます。</td></tr>
    <tr><td>7</td><td><strong>自動シーン</strong><br>数回のクリックでシーンを自動作成する <a href="#b5-auto-scene" class="internal-link">自動シーンパネル</a> を開きます。</td></tr>
    <tr><td>8</td><td><strong>建物の階の選択</strong><br>平面図シーンを作成する際にユーザーが選択できる建物の階層のドロップダウンリストを開きます。<br>これらの階は <a href="#a2-building-information" class="internal-link">建物情報ダイアログ</a> で作成されたものです。</td></tr>
    <tr><td>10</td><td><strong>建物情報</strong><br><a href="#a2-building-information" class="internal-link">建物情報ダイアログ</a> を開きます。</td></tr>
  </tbody>
</table>

<h3 id="a1-2-styles">A.1.2. スタイル</h3>
シーンの作成と同様に、表示スタイルの切り替えや、SketchUpのシーンへの迅速な適用と保存も、改善の余地がある領域です。
このセクションでは、ユーザースタイルボタンをクリックすると、プリセットスタイルが現在のシーンに適用され、保存されます。シーンを手動で更新する必要はありません。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738818882291_images_03_main_styles.png" width="90%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td>SketchUpのスタイルに関するチュートリアルドキュメントへのリンクを開きます。</td></tr>
    <tr><td>2</td><td>すばやく選択できる5つのプリセットスタイルボタン。<a href="#d3-styles-customization" class="internal-link">スタイルのカスタマイズ</a> から完全にカスタマイズ可能です。</td></tr>
    <tr><td>3</td><td><strong>断面の有効化？</strong><br>断面カットを有効にするかどうかを選択するスイッチです。</td></tr>
    <tr><td>4</td><td><strong>影をオフにする</strong></td></tr>
    <tr><td>5</td><td><strong>影 45°</strong><br>太陽の方向を左右から45度の角度で影をオンにするオプションを開きます。</td></tr>
  </tbody>
</table>

<h3 id="a1-3-information">A.1.3. 情報</h3>
現在、コンピュータグラフィックス技術により、平坦な2Dの紙に図面を表示するよりも、3D環境でモデルやオブジェクトの注釈を視覚化することがより簡単かつ直感的になっています。
3Dモデル空間をモデリング作業のみに使用し、2Dの紙空間を注釈と寸法のみに使用するという従来の考え方に従うのではなく、5D+ Plusは新しい概念を導入します。SketchUpの3Dモデル空間を注釈空間として使用し、注釈に2D紙空間のみを使用するという制限を打ち破り、より多くの利点をもたらします。

5D+ Plusは、SketchUpの描画エンティティ（Drawing Elements）から作成された「情報オーバーレイ」を利用します。これらのオーバーレイは関連するシーンでのみ表示され、他のシーンでは表示されないため、情報の管理とプレゼンテーションがより柔軟かつ直感的になります。
このセクションでは、様々なツールを使用してモデルから情報をすばやく提供または取得できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738818899094_images_04_main_information.png" width="90%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td>5D+のタグによる分類に関するドキュメントへのリンクを開きます。</td></tr>
    <tr><td>2</td><td><strong>分類 (v1.8.0からの新機能)</strong><br><a href="#c1-classification" class="internal-link">分類オーバーレイ</a> を表示または非表示にします。<br>この機能は、常に画面に表示されるオーバーレイを使用して、オブジェクトを簡単に分類するのに役立ちます。<br><br><em>注意: この機能にはSketchUp 2023以降が必要です。</em></td></tr>
    <tr><td>3</td><td><strong>その他のツール</strong><br><a href="#b11-other-tools" class="internal-link">その他のツールパネル</a> を開きます。<br>このパネルにはユーティリティツールのリストが含まれており、将来的にさらに拡張される可能性があります。</td></tr>
    <tr><td>4</td><td><strong>レベルグリッド</strong><br>立面図と断面図用の <a href="#b6-1-level-grid" class="internal-link">レベルグリッド</a> を自動作成します。</td></tr>
    <tr><td>5</td><td><strong>柱グリッド</strong><br>平面図、立面図、断面図用の <a href="#b6-2-column-grid" class="internal-link">柱グリッド（通り芯）</a> を自動作成します。</td></tr>
    <tr><td>6</td><td><strong>自動注釈</strong><br><a href="#b7-auto-annotation" class="internal-link">自動注釈パネル</a> を開きます。<br>「ワンクリック」で建物要素のラベルや記号を自動作成します。</td></tr>
    <tr><td>7</td><td><strong>自動命名</strong><br><a href="#b8-auto-name" class="internal-link">自動命名パネル</a> を開きます。<br>要素のタグに基づいて要素の名前付けを制御します。</td></tr>
    <tr><td>8</td><td><strong>自動IFC</strong><br><a href="#b9-auto-ifc" class="internal-link">自動IFCパネル</a> を開きます。<br>要素のタグに基づいてオブジェクトをIFCクラスに自動分類するのに役立ちます。</td></tr>
    <tr><td>9</td><td><strong>2D図面</strong><br><a href="#b10-2d-drawing" class="internal-link">2D図面パネル</a> を開きます。<br>複数のシーンについて図面を自動作成またはDXFファイルとしてエクスポートします。<br><br><em>注意: この機能にはSketchUp 2023以降が必要です。</em></td></tr>
  </tbody>
</table>

---

<h2 id="a2-building-information">A.2. 建物情報ダイアログ</h2>
このダイアログは、ユーザーが建物の情報をモデルに追加するためのものです。
階の名前 (Name)、階高 (Height)、および階の切断高さ (Cut Ht.) に関する情報は、<a href="#b6-1-level-grid" class="internal-link">レベルグリッド</a> 機能で使用されます。

> *注意: 自動ラベルが基準レベルに対して適切な建物の高さを表示できるように、原点（基準レベル）を適切に定義することが重要です。*

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739780469526_images_05_building_info.png" width="60%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>境界の描画</strong><br><a href="#a3-draw-boundary" class="internal-link">境界の描画ダイアログ</a> を開きます。</td></tr>
    <tr><td>2</td><td><strong>建物名</strong><br>IFCクラスとマッピングする際のプロジェクト名として使用されます。</td></tr>
    <tr><td>3</td><td><strong>読み込み</strong><br>以前にエクスポートしたファイルから建物情報を読み込みます。</td></tr>
    <tr><td>4</td><td><strong>エクスポート</strong><br>建物情報をファイルに出力します。</td></tr>
    <tr><td>5</td><td><strong>階リスト</strong><br>地上階と地下階の2つの部分に分かれた階のリスト。名前、高さ、レベル、切断高さ(Cut Ht.)の4つの列があります。</td></tr>
    <tr><td>6</td><td><strong>階を追加</strong><br>階リストに新しい階の行を追加します。</td></tr>
    <tr><td>7</td><td><strong>地上 / 地下</strong><br>階を追加する際に、「地上」または「地下」の2つのタイプから選択するためのドロップダウンリストを開きます。</td></tr>
    <tr><td>8</td><td><strong>名前</strong><br>平面図シーンを作成する際のシーン名の接頭辞として、またIFCクラスとマッピングする際の階の名称として使用されます。</td></tr>
    <tr><td>9</td><td><strong>高さ</strong><br>現在の床から上階までの高さ（階高）です。</td></tr>
    <tr><td>10</td><td><strong>レベル</strong><br>1階（地盤）から現在の床までの高さです。<br>階のレベルは、1階のレベルとそれ以下の階高に基づいて自動的に計算されます。<br>変更できるのは1階のレベルのみです。</td></tr>
    <tr><td>11</td><td><strong>切断高さ (Cut Ht.)</strong><br>現在の床からその階の断面カット平面までの高さです。<br>シーンを作成する前にこれを変更するか、シーン作成後に通常通り手動で断面カット平面を調整できます。</td></tr>
    <tr><td>12</td><td><strong>地盤レベル</strong><br>想定される基準です。地盤レベルはモデルの原点 (0, 0, 0) となります。</td></tr>
    <tr><td>13</td><td><strong>保存</strong><br>このダイアログ内のすべての情報を現在のSketchUpファイルに保存します。</td></tr>
    <tr><td>14</td><td><strong>リセット</strong><br>保存されたすべての情報が削除され、ダイアログUIがデフォルトにリセットされます。</td></tr>
  </tbody>
</table>

---

<h2 id="a3-draw-boundary">A.3. 境界の描画ダイアログ</h2>
このダイアログは、ポイント座標のリストから境界を自動描画するのに役立ちます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738819939246_images_38_draw_boundary_sample.png" width="90%">
<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738819959168_images_06_draw_boundary.png" width="60%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>ポイント座標リスト</strong><br>このリスト内のポイント座標（メートル単位）に基づいて境界が描画されます。</td></tr>
    <tr><td>2</td><td><strong>境界を描画</strong><br>座標によるポイントを接続するエッジを描画して閉じた境界を作成し、各ポイントのラベルと境界の名前・面積を表示します。</td></tr>
    <tr><td>3</td><td><strong>クリア</strong><br>リストをクリアします。</td></tr>
    <tr><td>4</td><td><strong>Excelエクスポート</strong><br>ポイント座標のリストをExcelファイルに出力します。</td></tr>
  </tbody>
</table>

---

<h1 id="b-panels">B. パネル</h1>

<h2 id="b1-settings">B.1. 設定パネル</h2>
このパネルは、ユーザーがグローバル設定を制御するためのものです。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738819994316_images_15_settings.png" width="60%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>言語の選択</strong><br>以下の言語リストから選択します：<br>- 中国語 (zh-CN)<br>- 英語 (en-US)<br>- ポルトガル語 (pt-BR)<br>- スペイン語 (es-ES)<br>- タイ語 (th-TH)<br>- ベトナム語 (vi-VN)</td></tr>
    <tr><td>2</td><td><strong>カスタム設定</strong><br>カスタマイズ用の <a href="#d-customizing" class="internal-link">カスタム設定ダイアログ</a> を開きます。</td></tr>
    <tr><td>3</td><td><strong>サンプルのダウンロード</strong><br>サンプルモデルがどのように見えるかを確認し、拡張機能の機能をテストするためのSketchUpモデルをダウンロードするリンクを開きます。</td></tr>
    <tr><td>4</td><td><strong>ユーザーマニュアル</strong><br>ユーザーマニュアル（このドキュメント）へのリンクを開きます。</td></tr>
    <tr><td>5</td><td><strong>他の拡張機能</strong><br>Lemon Squeezyの5D+ Storeにアクセスし、他のSketchUp拡張機能やテンプレートを探します。</td></tr>
    <tr><td>6</td><td><strong>ライセンス管理</strong><br>ライセンスを管理するための <a href="#g-license" class="internal-link">ライセンスダイアログ</a> を開きます。</td></tr>
    <tr><td>7</td><td><strong>リリース日</strong><br>リリースノート へのリンクを開きます。</td></tr>
  </tbody>
</table>

---

<h2 id="b2-view-bounds">B.2. ビュー境界パネル</h2>
このパネルは、ビュー境界に関連するタスクを実行するためのものです。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738820006271_images_16_view_bounds.png" width="60%">

**ビュー境界とは？**
ビュー境界は、事前定義された領域を囲む仮想的なボックスです。

**境界は何に使用されますか？**
* シーンを作成する際、カメラのビューを境界に合わせます（ビュー境界）。
* シーン内にグリッドを作成する際、オブジェクトからのオフセット距離を定義します。
* 境界の各辺の中点において、断面平面の位置を決定します。

**境界はどのように作成されますか？**
1. **オブジェクトを選択してシーンを作成する場合:**
   境界は、選択されたすべてのオブジェクトのバウンディングボックスを結合して1つのバウンディングボックスとして生成されます。その後、この境界は各シーンのビュー境界として保存されます。
2. **オブジェクトが選択されていない場合:**
   モデルに保存された境界が存在する場合はそれが使用され、新しい境界は作成されません。保存された境界が存在しない場合は、モデル内のすべての表示オブジェクトのバウンディングボックスを結合して、新しい境界が自動的に作成されます。これは通常、新しいファイルから開始する場合に発生します。

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>カスタム境界</strong><br>モデル全体または既存のシーンの境界を変更できます。境界はバウンディングボックスで表されます。<br><br><strong>カスタム境界はどのように機能しますか？</strong><br>ビュー境界のバウンディングボックスを調整した後、<strong>「Ctrl + Enter」</strong> を押して境界を確定し、現在のシーン用または新しいシーンの作成用（モデル全体用）に保存できます。<br><br>このツールを使用している間は、画面の左下隅にある指示に従ってください。</td></tr>
    <tr><td>2</td><td><strong>クリッピングマスク</strong><br>表示したくないモデルの部分を「隠す」ためのマスクを作成します。 <br>クリッピングマスクのバウンディングボックスを調整した後、「Ctrl + Enter」を押して境界を確定し、マスクを作成するオプションを選択できます。<br><br>このツールを使用している間は、画面の左下隅にある指示に従ってください。</td></tr>
    <tr><td>3</td><td><strong>ビューの復元</strong><br>シーンの現在のビューを元のビューに復元します。元のビューとは、この拡張機能によってシーンが作成された時点でそのシーンに保存されたビューです。この「元のビュー」は、「カスタム境界」機能でビュー境界を調整することで変更できます。<br><br><strong>標準のクローゼットビュー</strong><br>シーンがない場合は、現在のビューの「標準」のクローゼットビューが選択されます。<br>標準ビュー: 「正面、左、右、背面、上、下、およびアイソメトリックビュー」。</td></tr>
    <tr><td>4</td><td><strong>ビューを90度回転</strong><br>現在のビューを時計回りに90度回転させます。</td></tr>
    <tr><td>5</td><td><strong>用紙プレビュー</strong><br>シーンの現在のスケールに応じて用紙サイズをプレビューできます。</td></tr>
  </tbody>
</table>

---

<h2 id="b3-tags-visibility">B.3. タグ表示設定パネル</h2>
このパネルは、現在のビューのタグ表示状態を選択するために使用されます。現在のシーンが5D+のシーンである場合、タグ表示設定は現在のシーンに保存されます。
このパネルのすべてのタグ表示設定は、<a href="#d1-2-tags-visibility-customi" class="internal-link">タグ表示設定のカスタマイズ</a> で完全にカスタマイズできます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739773095763_images_19_tags_visibility.png" width="60%">

---

<h2 id="b4-scale">B.4. スケールパネル</h2>
このパネルは、シーンのスケールを設定するために使用されます。スケールの作成 (1)、削除 (2)、スケールリストの保存 (3) も可能です。
各シーンのスケールは、Curic Sectionのハッチングを作成・更新する際、またはシーンのグリッドや注釈を作成する際に自動的に適用されます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739773285305_images_20_auto_scale.png" width="60%">

---

<h2 id="b5-auto-scene">B.5. 自動シーンパネル</h2>
このパネルは、「ワンクリック」でシーンを自動作成するためのものです。
このパネルのすべてのシーンは、<a href="#d2-scenes-customization" class="internal-link">シーンのカスタマイズ</a> で完全にカスタマイズできます。
ユーザーがオブジェクトを選択しているかどうかによって、シーンの作成方法が若干異なる場合があります。シーン作成後も、断面カット平面はいつでも手動で調整できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739773650689_images_11_auto_scene.png" width="60%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>階の選択</strong><br>リストから建物の階を選択します。</td></tr>
    <tr><td>2</td><td><strong>ワンクリック</strong><br>リストでチェックされたすべてのシーンを作成します。</td></tr>
    <tr><td>3</td><td><strong>すべてチェック</strong><br>すべてのチェックボックスをオン/オフにします。</td></tr>
    <tr><td>4</td><td><strong>シーンの選択</strong><br>チェックボックスを使用しない場合、シーンタイプの名前をクリックすると、単一のシーンを即座に作成できます。</td></tr>
  </tbody>
</table>

**シーン作成オプション**
これらのオプションは、シーンを作成する前にオブジェクトを選択した場合にのみ表示されます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737888047475_images_33_options_scenes.png" width="60%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>シーンタイプの選択</strong><br><strong>A. 建物</strong><br>- シーンのビューは、選択したすべてのオブジェクトが収まるように設定されます。<br>- 平面図シーンの断面カットは、<a href="#a2-building-information" class="internal-link">建物情報ダイアログ</a> で指定された<strong>階の切断高さ (Cut Ht.) に作成されます</strong>。<br><br><strong>B. 詳細</strong><br>- シーンのビューは、選択したすべてのオブジェクトが収まるように設定されます。<br>- 断面カットは、<strong>選択範囲のバウンディングボックスの中点</strong>から作成されます（平面図シーンも同様）。</td></tr>
    <tr><td>2</td><td><strong>モデルの残りを非表示にするか？</strong><br><strong>A. いいえ</strong>: 選択範囲を分離しません。<br><strong>B. はい</strong>: 選択範囲を分離します。選択したもの以外のすべてのオブジェクトを非表示にします。</td></tr>
    <tr><td>3</td><td><strong>シーン名</strong><br>作成後のシーン名に表示される名前です。<br>- 1つのオブジェクトのみを選択した場合、これは選択したオブジェクトの名前になります。<br>- 複数のオブジェクトを選択した場合、この入力ボックスには「Assembly（アセンブリ）」が推奨名として表示されます。</td></tr>
  </tbody>
</table>

---

<h2 id="b6-grids">B.6. レベルグリッド＆柱グリッド</h2>
これらの機能は、レベルグリッドと柱グリッド（通り芯）を含む建設グリッドを作成するために使用されます。すべてのグリッドタイプは <a href="#d4-1-grids" class="internal-link">グリッドのカスタマイズ</a> で完全にカスタマイズできます。

> *注意: すべての寸法設定は、**モデル情報** の **単位** と **寸法** によって制御されます。*

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1717520573502_sample_grids.png" width="90%">

<h3 id="b6-1-level-grid">B.6.1. レベルグリッド</h3>
この機能は、<a href="#a2-building-information" class="internal-link">建物情報ダイアログ</a> から収集したデータに基づいて、立面図と断面図にレベルグリッドを自動的に描画します。オプションボックスは次のように表示されます：

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737885619990_images_34_options_grid_level.png" width="60%">

1. **オフセット**: <a href="#b2-view-bounds" class="internal-link">ビュー境界</a> の端からグリッドまでのオフセット距離です。
2. **ラベルを表示**: グリッドのラベルを表示する側を選択します。
3. **レベルの接頭辞**: 階レベルのZ値と一緒に表示される接頭辞を選択します。
4. **寸法を表示**: 寸法の表示設定を制御するオプションです。
5. **単位**: 表示する単位を選択します。これは **モデルの単位** 設定の影響を受けません。
6. **精度**: 表示する精度を選択します。これは **モデルの単位** 設定の影響を受けません。

<h3 id="b6-2-column-grid">B.6.2. 柱グリッド</h3>
この機能は、既存のデータまたは事前定義された設定に基づいて、平面図、立面図、および断面図の柱グリッド（通り芯）を自動的に描画します。オプションボックスは次のように表示されます：平面図用の柱グリッドを作成する場合 (A) と、立面図および断面図用の柱グリッドを作成する場合 (B)。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737885976130_images_34_options_grid_column.png" width="80%">

1. **オフセット**: <a href="#b2-view-bounds" class="internal-link">ビュー境界</a> の端からグリッドまでのオフセット距離です。
2. **グリッドデータ**: 既存のデータでグリッドを作成する場合は **現在**、最初から再作成する場合は **クリア** を選択します。
3. **ラベルを表示**: グリッドのラベルを表示する側を選択します。
4. **ラベルの回転**: グリッドのバブルを通常の角度で回転させます。
5. **V軸の接頭辞**: **V**グリッドID（垂直軸）の接頭辞を選択します。
6. **V軸ラベル**: **V**グリッドID（垂直軸）の増分タイプを選択します。
7. **U軸の接頭辞**: **U**グリッドID（水平軸）の接頭辞を選択します。
8. **U軸ラベル**: **U**グリッドID（水平軸）の増分タイプを選択します。
9. **寸法を表示**: 寸法の表示設定を制御するオプションです。

**柱グリッド作成の原則:**
1. **オブジェクトが選択されている場合:** グリッド線は、選択した各オブジェクトのバウンディングボックスの中心を通って描画されます。
2. **オブジェクトが選択されていない場合:** 現在のグリッドデータ（存在する場合）から再作成します。存在しない場合は、タグ名に「column」が含まれるタグが割り当てられたオブジェクトを通るグリッド線を描画します。

**モデルごとに存在できる柱グリッドは1つだけ**であることに注意してください。

**既存のグリッドの編集**
既存のグリッドを編集するには: 
* グリッド線を選択できるようになるまで、既存グリッドのグループを開きます。
* グリッド線をコピー、削除、または希望の位置にドラッグして、既存のグリッド線を変更します。グリッドのバブルや寸法を編集する必要はありません。これらは完了時に自動的に更新されます。
* ルートまですべてのグループを終了し、再度 **「Column Grid（柱グリッド）」** をクリックして、編集したグリッドを使用するかどうかの確認に **Yes** を選択します。
これにより、アクティブなシーン上の既存のグリッドが変更内容で更新されます。最初から新しいグリッドを作成したい場合は、任意のオブジェクトを選択してから再度 **「Column Grid」** をクリックするだけです。

---

<h2 id="b7-auto-annotation">B.7. 自動注釈パネル</h2>
このパネルは、建物要素または任意のオブジェクトのラベルを自動作成するために使用されます。このパネルのすべてのラベルは、<a href="#d4-annotations-customization" class="internal-link">注釈のカスタマイズ</a> で完全にカスタマイズできます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739773068785_images_20_auto_annotation.png" width="60%">

このセクションには、デフォルトとカスタムの2種類のラベルがあります。
**カスタムラベル** はパネルに追加・削除できますが、**デフォルトラベル** は削除できず、いくつか特別な要件と機能があります。

<h3 id="b7-1-default-labels">B.7.1. デフォルトラベル</h3>
1. **レベルラベル:** 先に少なくとも1つのオブジェクトを選択する必要があります。このラベルは、選択したオブジェクトのバウンディングボックスの最大Z値を表示します。
2. **勾配ラベル**: 先に平面図シーンから少なくとも1つの面を選択する必要があります。このラベルは、面の勾配方向と、XY平面と比較した値（パーセント、角度、または比率）を表示します。
3. **マテリアルラベル**: 先に少なくとも1つの面を選択する必要があります。このラベルは、選択した面の表面に適用されているマテリアル名を表示します。面にマテリアルが適用されていない場合は、親（グループ/コンポーネント）のマテリアルが表示されます。
4. **スペースラベル**: オブジェクトがネストされたグループに含まれている場合、最も深いグループ/コンポーネントを事前に選択する必要があります。SketchUpのラベルファイルに「@linked_area」（<a href="#b7-4-general-principles" class="internal-link">一般原則</a> 参照）が含まれている場合、トップビューから計算されたオブジェクトのフットプリント/投影面積を表示します。
5. **外観立面図**: 何も選択する必要はありません。平面図シーンの <a href="#b2-view-bounds" class="internal-link">ビュー境界</a> の各辺の中点に4つのシンボルを配置し、方向は中心を向きます。
6. **内観立面図**: 先に少なくとも1つのオブジェクトを選択する必要があります。オブジェクトのバウンディングボックスの中心にシンボルを配置します。
7. **断面記号:** 何も選択する必要はありません。モデル内で見つかったすべての断面平面の位置にシンボルを配置し、断面記号の内側に表示される断面平面のシンボルを使用します。
8. **座標**: <a href="#a3-draw-boundary" class="internal-link">境界の描画ダイアログ</a> で作成された境界を先に選択する必要があります。境界がモデル内のどこに移動されても、敷地境界のポイントラベルを正確な座標値で再作成するのに役立ちます。
9. **境界**: <a href="#a3-draw-boundary" class="internal-link">境界の描画ダイアログ</a> で作成された境界を先に選択する必要があります。敷地境界のラベルを名前と面積とともに再作成するのに役立ちます。
10. **カスタム注釈**: 空のグループを生成し、その中に自由に描画することで、カスタム注釈を作成できます。このグループは現在のシーンにタグ付けされ、その内容がそのシーンでのみ表示され、他のシーンでは表示されないようにします。

<h3 id="b7-2-custom-labels">B.7.2. カスタムラベル</h3>
1. オブジェクトを事前選択した場合、オブジェクトがカメラビューから隠れているかどうかに関係なく、各オブジェクトの位置にラベルが自動作成されます。ラベルのタイプはクリックしたボタンによって異なります。オブジェクトが正しいタグタイプにあるかどうかは関係ありません。
2. オブジェクトを事前選択しない場合、<a href="#d4-2-labels" class="internal-link">ラベルのカスタマイズ</a> セクションで設定された規則に従って、タグによって自動的に選択されます。現在のビューでカメラに見えるオブジェクトに対してのみラベルが作成されます。

<h3 id="b7-3-label-options">B.7.3. ラベルオプション</h3>
<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737958503089_images_36_options_label_1.png" width="80%">

* A: 平面図用の **レベルラベル** 作成オプション
* B: 立面図・断面図用の **レベルラベル** 作成オプション
* C: **勾配ラベル** 作成オプション
* D: **マテリアルラベル** 作成オプション

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737983519429_images_37_options_label_2.png" width="80%">

* E: **外観立面図** 作成オプション
* F: **断面記号** 作成オプション
* G: 平面図用の **カスタムラベル** 作成オプション
* H: 立面図・断面図用の **カスタムラベル** 作成オプション

<h3 id="b7-4-general-principles">B.7.4. 一般原則</h3>
1. 平面図、立面図、または断面図のシーンにあるオブジェクトに対してのみラベルを作成します。
2. すべてのラベルは、Curic Single-Line Text (Curic-Text) によって作成されたSketchUpファイルです。これらはCuric-Textを「**メイングループ**」とし、その「**メイングループ**」内に他のCuric-Textやシンボルを含めることができます。Curic-Textが特殊変数（@で始まる）である場合、オブジェクトにリンクできます。例: デフォルトのラベルはよく「**@linked_definition_name**」という変数を使用するため、この変数はオブジェクトの「**定義名**」とリンクします。
3. オブジェクトから変更された情報を更新する必要がある場合は、ラベルを再作成するか、<a href="#e3-context-menu" class="internal-link">5D+のコンテキストメニュー</a> から「**選択した注釈の更新**」コマンドを使用するか、現在のシーンのラベルグループを選択した状態でCuric Single-Line Textの「**再描画**」機能を使用するだけです。
4. ラベルは完全にカスタマイズ可能です。まず、<a href="#d5-3-sample-folder" class="internal-link">サンプルフォルダ</a> からラベルファイルをダウンロードし、必要に応じて編集します。次に、<a href="#d4-2-labels" class="internal-link">ラベルのカスタマイズ</a> セクションで、編集したSketchUpファイルを含むフォルダを指すようにフォルダパスを指定し、デフォルトとして設定します。

---

<h2 id="b8-auto-name">B.8. 自動命名パネル</h2>
このパネルは、「ワンクリック」で建物要素に自動的に名前を付けるためのものです。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738820173298_images_21_auto_name.png" width="60%">

この機能は、次の2つのケースでグループおよびコンポーネントの **インスタンス名** を自動生成します。
1. オブジェクトにすでに名前が付いているが、次のような一般的な名前である場合：
   (Component, Group, Difference, Outershell, Union, Object, Profile, Assembly, Element Part)
2. オブジェクトに名前がない場合。

命名の原則は次のとおりです。
1. **定義名** を一時名として使用します。
2. 次の場合、オブジェクトに割り当てられたタグ名を一時名として使用します：
   * オブジェクトに階層タグがタグ付けされている場合。
   * オブジェクトにマテリアルタグがタグ付けされている場合。

処理された名前がオブジェクトの **インスタンス名** として使用されます。処理された名前とは、一時名から特定の特殊文字を削除し、すべての文字を大文字に変換したものです。

---

<h2 id="b9-auto-ifc">B.9. 自動IFCパネル</h2>
このパネルは、<a href="#d1-3-ifc" class="internal-link">IFC分類のカスタマイズ</a> のプリセットマッピングに基づいて、「ワンクリック」で建物要素をIFCクラスに自動分類するためのものです。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738820183625_images_22_auto_ifc.png" width="60%">

---

<h2 id="b10-2d-drawing">B.10. 2D図面パネル</h2>
このパネルには2つのエクスポートオプションがあります：
* **作成**: 現在のシーンの2D図面を新しいSketchUpシーンとして作成します。
* **DXF**: 選択したシーンをDXFファイルにエクスポートします（以下の説明を参照）。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738820216691_images_23_2d_drawing.png" width="60%">

**DXFエクスポート**
エクスポートされたDXFファイルには以下が含まれます：
* SketchUpのタグは、ACIカラーと線種を持つDXFレイヤに変換されます。
* SketchUpモデルの原点が保持されます。
* SketchUpの単位が保持されます。
* エクスポートされたすべてのエンティティはブロックに変換されます。
* Curic Sectionが使用されている場合、断面カットは適切なハッチングに変換されます。
* Curic Sectionのエンティティはブロックに変換されます。

DXFファイルをDWGに変換し、AutoCADファイル内のXREF（外部参照）ファイルとして使用することをお勧めします。この方法なら、いつでもSketchUpから新しいバージョンを発行し、XREFを更新するだけで最新バージョンに反映できます。
エクスポートしたDXFファイルを一括でDWGに変換したい場合は、こちらの無料のODAコンバーターを使用できます: <a href="https://www.opendesign.com/guestfiles/oda_file_converter" target="_blank" class="external-link">https://www.opendesign.com/guestfiles/oda_file_converter</a>

---

<h2 id="b11-other-tools">B.11. その他のツールパネル</h2>
このパネルにはユーティリティツールが含まれており、将来的に拡張される可能性があります。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738820224139_images_24_other_tools.png" width="60%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>Curic Sectionの再読み込み</strong><br>ユーザーがモデル内のタグやマテリアルをパージしてCuric Sectionのカットでエラーが発生した場合に、設定を復元するために使用されます。<br>この機能は <a href="#d5-2-curic-section-folder" class="internal-link">Curic Sectionフォルダ</a> のプリセットに関連しています。</td></tr>
    <tr><td>2</td><td><strong>タグの変換</strong><br>古いテンプレートから現在のバージョンのタグに変換するための機能です。</td></tr>
    <tr><td>3</td><td><strong>複数オブジェクトの名前変更</strong><br>モデル内の位置に対応した順序に従って、複数のオブジェクトの名前を一度に変更するのに役立つツールです。<br><a href="https://www.youtube.com/watch?v=jO31m_LJSp0" target="_blank" class="external-link">ビデオチュートリアルを見る</a>。</td></tr>
    <tr><td>4</td><td><strong>複数オブジェクトの保存</strong><br>選択した複数のオブジェクトを別々のSketchUpファイルとして保存するために使用されます。</td></tr>
    <tr><td>5</td><td><strong>複数オブジェクトの回転</strong><br>複数のオブジェクトをX、Y、またはZ軸を中心に回転させるために使用されます。</td></tr>
    <tr><td>6</td><td><strong>壁のペイント</strong><br>上部、下部、および幅に基づく側面をペイントすることなく、「壁」にマテリアルをペイントする機能です。<br><br>まず、任意のオブジェクトを選択し、「壁のペイント」を使用して、XY平面に垂直なすべての面にマテリアルをペイントできます。オブジェクトの「上」、「下」、「側面」にはペイントされません。<br><br>何が「側面」であるかはどのように定義されるのでしょうか？それは入力した「壁の厚さ」に依存します。面の幅が壁の厚さよりも小さい場合、その面は無視されます。</td></tr>
    <tr><td>7</td><td><strong>中央へ戻す</strong><br>開いているすべての拡張機能ダイアログをメイン画面の中央に戻す機能です。これは、何らかの理由でダイアログがアクティブにならない場合に、セカンドスクリーンにあるダイアログを元に戻すのに役立ちます。</td></tr>
  </tbody>
</table>

---

<h1 id="c-overlays">C. オーバーレイ</h1>
<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737780057829_classification_overlay.jpg" width="90%">

<h2 id="c1-classification">C.1. 分類オーバーレイ</h2>
これはモデル内のオブジェクトをカテゴリ分けし、整理するための新しいアプローチです。どのツールを使用していても常に画面に表示されるユーザーインターフェースを通じて、素早い分類を可能にする直感的でわかりやすい方法を提供します。

この分類システムの中心にあるのは、カスタムタグシステムです。タグを割り当てる従来のタグツールに依存するのではなく（従来のタグ名には接頭辞や略語が含まれたり、母国語とは異なる言語で書かれたりすることがよくあります）、この新しいアプローチでは、日常的な言語の使いやすい名前を使用してオブジェクトを分類できます。各タグにどのようなラベルを付けるかを事前に定義するだけで、オブジェクトを選択したときに、タグではなく名前によって分類されます。

分類は <a href="#d1-1-tags-classification" class="internal-link">分類のカスタマイズ</a> で完全にカスタマイズできます。
<a href="https://www.youtube.com/watch?v=D0rK97nMZ3I" target="_blank" class="external-link">分類オーバーレイの動作ビデオを見る</a>。

<h2 id="c2-breadcrumbs">C.2. オブジェクトのパンくずリストオーバーレイ</h2>
この機能は、パンくずリスト形式で情報を表示します。ネストされたグループの階層内での選択オブジェクトの位置を強調表示するだけでなく、分類名、割り当てられたタグ名、オブジェクトタイプ、モデル内の数量など、選択オブジェクトの追加の重要な詳細も提供します。
それだけでなく、パンくずリストからダブルクリックで直接名前を変更することも可能です。

---

<h1 id="d-customizing">D. カスタマイズ</h1>
v1.8.0以降、5D+の**タグ**、**シーン**、**スタイル**、**注釈**などは完全にカスタマイズ可能です。このセクションでは、それぞれのカスタマイズ方法について説明します。
**カスタム設定** ダイアログには、<a href="#a1-main-dialog" class="internal-link">メインダイアログ</a> の **設定** > **カスタム設定** ボタンからアクセスできます。

最初から始める場合は、オンラインの サンプルフォルダ からダウンロードするか、**アセットタブ > サンプルフォルダ** ボタンをクリックして、5D+のデフォルトアセットフォルダから始めるのが最適です。
ウィンドウ下部の緑色の **エクスポート** ボタン (2) をクリックすると、カスタム設定を保存できます。これにより「custom_settings.json」ファイルが作成され、後で **読み込み** ボタン (1) からロードできます。

> **重要: タブを切り替えたり、カスタム設定ダイアログを閉じたりする前に、加えた変更を保存するために各タブの上部にある「保存」ボタンをクリックする必要があります。**

<h2 id="d1-tags-customization">D.1. タグのカスタマイズ</h2>
**タグタブ** (3) からタグシステムに関連するすべてをカスタマイズできます。

<h3 id="d1-1-tags-classification">D.1.1. タグ分類のカスタマイズ</h3>
**分類** タブ (4) では、<a href="#c1-classification" class="internal-link">分類オーバーレイ</a> (E) で使用されるタグを定義できます。これにより独自の名前を定義できるため、オブジェクトに適切なタグを割り当てやすくなります。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729109096_images_07_custom_tags_classification.png" width="90%">

デフォルトのカテゴリ (a) にはカスタマイズに制限がありますが、その他の部分 (b) は完全にカスタマイズ可能です。
各カテゴリから、**要素タイプ** 列 (c) にボタンに表示したい名前を入力し、**タグ名** (d) にボタンをクリックしたときに選択したオブジェクトに適用したいタグを入力します。

*例:*
* *「**要素タイプ**」列に「**ドア**」、「**タグ名**」列に「**A. DOOR**」というタグを割り当てることができます。オーバーレイの「**ドア**」ボタンをクリックすると、現在選択されているオブジェクトに「**A. DOOR**」タグが割り当てられます。*
* *階の名前がチェックされている場合、オーバーレイの「ドア」ボタンをクリックすると、「A. DOOR」タグが割り当てられるだけでなく、オブジェクトがその階のグループに自動的にネストされます。*

既存のタグシステムに基づいてカスタム分類システムを簡単に設定するために、このセクションでは **ファイルを選択** ボタン (A) を介してExcelファイルからデータをインポートできます。サンプルフォーマットファイルは、ボタン (B) をクリックしたときの「samples」フォルダにある「tags_settings.xlsx」です。
**リセット** ボタン (C) はデフォルト設定に戻し、**保存** ボタン (D) は加えた変更を保存するために使用され、**カテゴリを追加** ボタン (G) は新しいカテゴリを追加するためのものです。

<h3 id="d1-2-tags-visibility-customi">D.1.2. タグ表示設定のカスタマイズ</h3>
**表示** タブ (4) では、<a href="#b3-tags-visibility" class="internal-link">タグ表示設定パネル</a> (E) でビューの表示設定を切り替えるために使用したり、<a href="#d2-scenes-customization" class="internal-link">シーンのカスタマイズ</a> でシーンに対してどのタグをオン/オフにするかを制御するために使用したりできる、タグの表示設定を事前に定義できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729121437_images_08_custom_tags_visibility.png" width="90%">

表示設定は、**「タグに含まれる文字」** 列 (a) にタグ名の一部またはすべてを入力し、**「表示状態」** 列 (b) でONまたはOFFを選択することで制御されます。

*例:*
*ビューまたはシーンで、電気設備に関連するすべてのタグをオフにしたいとします。すべての電気オブジェクトに「**E.**」で始まるタグが割り当てられている場合、「タグに含まれる文字」列の入力ボックスに「E.」と入力し、「表示状態」列からOFFを選択して設定を表示設定に保存します。これにより、この表示設定が適用されたとき、名前に「E.」が含まれるすべてのタグ（**E.** Socket、**E.** Lights、Appliance_**E.**、My**E.**Tagなど）がオフになります。*

簡単に設定するために、このセクションでは **ファイルを選択** ボタン (A) を介してExcelファイルからデータをインポートできます。サンプルフォーマットファイルは、ボタン (B) をクリックしたときの「samples」フォルダにある「tags_settings.xlsx」です。
**リセット** ボタン (C) はデフォルト設定に戻し、**保存** ボタン (D) は加えた変更を保存するために使用され、**表示設定を追加** ボタン (F) は新しい表示設定を追加するためのものです。

<h3 id="d1-3-ifc">D.1.3. タグとIFCクラスのカスタマイズ</h3>
**IFC** タブ (4) では、任意のタグを任意のIFCクラスにマッピングできます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729130592_images_09_custom_tags_ifc.png" width="90%">

**「タグに含まれる文字」** 列 (a) にタグを入力し、**「IFCクラス」** 列 (b) に適切なIFCクラスを割り当てます。
<a href="#a1-main-dialog" class="internal-link">メインダイアログ</a> の <a href="#b9-auto-ifc" class="internal-link">自動IFCパネル</a> (E) を使用すると、選択したすべてのオブジェクトに、設定で指定された対応するIFCクラスが割り当てられます。

簡単に設定するために、このセクションでは **ファイルを選択** ボタン (A) を介してExcelファイルからデータをインポートできます。サンプルフォーマットファイルは、ボタン (B) をクリックしたときの「samples」フォルダにある「tags_settings.xlsx」です。
**リセット** ボタン (C) はデフォルト設定に戻し、**保存** ボタン (D) はこのセクションで加えた変更を保存するために使用されます。

<h3 id="d1-4-tags-converter">D.1.4. タグコンバーターのカスタマイズ</h3>
**コンバーター** タブ (4) では、古いタグから新しいタグへ変換できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729137762_images_10_custom_tags_converter.png" width="90%">

<a href="#b11-other-tools" class="internal-link">その他のツールパネル</a> (E) の **タグの変換** ボタンをクリックすると、**古いタグ** 列 (a) に表示される名前を持つモデル内のすべてのタグが、**新しいタグ** 列 (b) の新しい名前に名前変更されます。

簡単に設定するために、このセクションでは **ファイルを選択** ボタン (A) を介してExcelファイルからデータをインポートできます。サンプルフォーマットファイルは、ボタン (B) をクリックしたときの「samples」フォルダにある「tags_settings.xlsx」です。
**リセット** ボタン (C) はデフォルト設定に戻し、**保存** ボタン (D) はこのセクションで加えた変更を保存するために使用されます。

<h2 id="d2-scenes-customization">D.2. シーンのカスタマイズ</h2>
**シーン** タブ (3) では、<a href="#b5-auto-scene" class="internal-link">自動シーンパネル</a> (C) からシーンを自動作成するための独自の設定を定義できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739727183247_images_11_custom_scenes.png" width="90%">

各シーンにはデフォルトとして次の情報が必要です：
* 略称 (a): シーン名の最後に追加される短い名前/接尾辞。
* タグの表示設定 (b): <a href="#d1-2-tags-visibility-customi" class="internal-link">タグ表示設定のカスタマイズ</a> で事前に定義されたタグの表示設定。
* タイプ (c): シーンタイプ（ビュー、平面図、立面図、断面図）。
* ビュー (d): 視線方向（アイソメトリックビュー、上、下、正面、背面、左、右）。
* スタイル (e): <a href="#d3-styles-customization" class="internal-link">スタイルのカスタマイズ</a> で事前に定義され、使用されるスタイル。

**リセット** ボタン (A) はデフォルト設定に戻し、**保存** ボタン (B) はこのセクションで加えた変更を保存するために使用され、**シーンを追加** ボタン (D) は新しいシーン設定を追加するためのものです。

<h2 id="d3-styles-customization">D.3. スタイルのカスタマイズ</h2>
**スタイル** タブ (3) では、視覚スタイルをすばやく切り替えるためのメイン5D+インターフェースボタンにマッピングされる独自のスタイルを使用できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729154974_images_12_custom_styles.png" width="90%">

**フォルダを参照** ボタン (A) を使用して、カスタムフォルダの場所を選択します。このフォルダ内のすべての *.style ファイルがドロップダウンリスト (b) に表示されます。
スタイルを表す文字 (a) はカスタマイズできます。ドロップダウンリスト (b) で、現在のボタンに割り当てたいスタイルを選択します。
変更を確認するには **保存** ボタン (B) をクリックします。デフォルトに戻すには **リセット** ボタン (C) をクリックします。

<h2 id="d4-annotations-customization">D.4. 注釈のカスタマイズ</h2>
**注釈** タブ (3) を通じて、独自のグリッドとラベルを定義できます。

<h3 id="d4-1-grids">D.4.1. グリッドのカスタマイズ</h3>
<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729169240_images_13_custom_annotations_grids.png" width="90%">

事前に定義されたSketchUpファイルは、<a href="#b6-1-level-grid" class="internal-link">レベルグリッド</a> および <a href="#b6-2-column-grid" class="internal-link">柱グリッド</a> を作成する際に使用されます。
**フォルダを参照** ボタン (A) を使用してカスタムフォルダの場所を選択することで、カスタマイズしたファイルを含むフォルダを指定できます。このフォルダ内のすべての *.skp ファイルがドロップダウンリスト (d) に表示されます。
グリッドタイプの名前 (a) はカスタマイズできます。グリッドタイプが異なる側面（上、下、左、右）(c) を表示するために複数のファイル (b) を使用する場合、ドロップダウンリスト (d) から単一の *.skp ファイルまたは別々の *.skp ファイルを選択できます。これにより、各側面で同じファイルを共有するか、必要に応じて個別のファイルを使用できます。
**リセット** ボタン (B) はデフォルトにリセットするために使用され、**保存** ボタン (C) はこのグリッドセクションで加えたすべての変更を保存するために使用されます。

<h3 id="d4-2-labels">D.4.2. ラベルのカスタマイズ</h3>
<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729178807_images_14_custom_annotations_labels.png" width="90%">

事前に定義されたSketchUpファイルは、<a href="#b7-auto-annotation" class="internal-link">自動注釈パネル</a> でラベルを作成する際に使用されます。
**フォルダを参照** ボタン (A) を使用してカスタムフォルダの場所を選択することで、カスタマイズしたファイルを含むフォルダを指定できます。フォルダ内のすべての *.skp ファイルがドロップダウンリスト (e) に表示されます。
**リセット** ボタン (B) はデフォルトにリセットするために使用され、**保存** ボタン (C) はこのラベルセクションで加えたすべての変更を保存するために使用されます。

グレーアウトされているデフォルトボタンを除き、すべてのボタンを追加 (D)、削除 (E)、または変更できます。以下のことが可能です：
* ボタン (a) にカーソルを合わせてドラッグし、順序を並べ替えます。
* **チェックボックス** (b) のオン/オフを切り替えて、自動注釈パネル (4) でラベルを表示/非表示にします。
* ラベルの名前 (c) を変更します。
* カスタムファイル (e) を選択して外観を変更します。
* タグによってオブジェクトを自動選択するためのキーワード (f) を定義します。

**「タグに含まれる文字」** 列 (f) は、自動的に事前選択できるオブジェクトを識別するために使用されます。ボタンをクリックしたときの動作には2つのタイプがあります：
1. ボタンをクリックしたときに **オブジェクトが選択されていない** 場合：
   * 設定で設定されたキーワードと一致する適切なタグに配置されているオブジェクトのみが、ラベル付けのために選択されます。
   * 5D+は、階層に関係なく（ネストされたオブジェクトにも適用されます）、各オブジェクトに1つのラベルを選択して適用します。これは、たとえば異なるグループ内に配置されている可能性のあるドアや窓にラベルを付けるのに非常に便利です。
   * 現在のビューから見えるオブジェクトのラベルのみが作成されます。外側（たとえば現在の断面平面の上）にあるオブジェクトは無視されます。
2. **オブジェクトが選択されている** 場合：
   * オブジェクトに関連付けられているタグに関係なく、選択したオブジェクトにラベルが適用されます。
   * 階層は無視されます（1つのオブジェクトにつき1つのラベル）。
   * オブジェクトのすべてのラベル（カメラから見えないオブジェクトも含む）が作成されます。

<h2 id="d5-assets-customization">D.5. アセットのカスタマイズ</h2>
このセクションは、<a href="#d5-1-tags-folder" class="internal-link">タグフォルダ</a> (A)、<a href="#d5-2-curic-section-folder" class="internal-link">Curic Sectionフォルダ</a> (B) の場所をカスタムするために使用されます。<a href="#d5-3-sample-folder" class="internal-link">サンプルフォルダ</a> (C) はユーザーがサンプルアセットをダウンロードするためのものです。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1739729198499_images_15_custom_assets.png" width="90%">

<h3 id="d5-1-tags-folder">D.5.1. タグフォルダ</h3>
シーンで使用したい独自のタグセットを作成した場合、ボタン (A) を使用してローカルドライブ上の適切なフォルダの場所を開き、そこからタグファイルを読み込むことができます。
その後、オブジェクト上で右クリックのコンテキストメニュー (4) を使用して、利用可能なタグのリスト (D) を表示できます。詳細は <a href="#e3-context-menu" class="internal-link">コンテキストメニュー</a> をご覧ください。

<h3 id="d5-2-curic-section-folder">D.5.2. Curic Sectionフォルダ</h3>
独自のCuric Sectionプリセットを作成した場合、このセクションを使用してファイルが保存されているフォルダを選択できます。フォルダには以下の2つのファイルが含まれている必要があります：
* crs_materials.skp
* crs_tags.skp

これらのファイルの作成方法：
<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737885038818_images_31_curic_section.png" width="80%">
Curic Section用に完全に設定したファイルから：
1. Curic Sectionのマテリアルダイアログを使用して、関連するすべてのマテリアルを「crs_materials.skp」という名前のSketchUpファイルにエクスポートします。
2. 5D+ Auto Tag拡張機能を使用して、Curic Sectionに関連するすべてのタグを「crs_tags.skp」という名前のSketchUpファイルにエクスポートします。

<h3 id="d5-3-sample-folder">D.5.3 サンプルフォルダ</h3>
* 「tags」フォルダには以下のようなファイルが含まれています：
  <img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737814378339_images_30_sample_folder.png" width="60%">
* 「grids」フォルダには、「style 1」と「style 2」の2つの子フォルダ内に以下のシンボルが含まれています。
  <img src="https://paper-attachments.dropboxusercontent.com/s_C4E4BB32764A97A9FC561D2879D2D3F4BC2534FDEC1D3BB0AD3D5435EE10941E_1737955222186_grids_style1.png" width="80%">
  <img src="https://paper-attachments.dropboxusercontent.com/s_C4E4BB32764A97A9FC561D2879D2D3F4BC2534FDEC1D3BB0AD3D5435EE10941E_1737955233539_grids_style2.png" width="80%">
* 「labels」フォルダには、「style 1」と「style 2」の2つの子フォルダ内に以下のシンボルが含まれています。
  <img src="https://paper-attachments.dropboxusercontent.com/s_C4E4BB32764A97A9FC561D2879D2D3F4BC2534FDEC1D3BB0AD3D5435EE10941E_1737955243000_labels_style1.png" width="80%">
  <img src="https://paper-attachments.dropboxusercontent.com/s_C4E4BB32764A97A9FC561D2879D2D3F4BC2534FDEC1D3BB0AD3D5435EE10941E_1737955285076_labels_style2.png" width="80%">

---

<h1 id="e-menus-commands">E. メニューとコマンド</h1>
<h2 id="e1-toolbar-icon">E.1. ツールバーアイコン</h2>
最初のアイコン **5D+** は <a href="#a1-main-dialog" class="internal-link">メインダイアログ</a> を開きます。
2番目のアイコンは <a href="#f-selector" class="internal-link">セレクタダイアログ</a> を開きます。

<h2 id="e2-extension-menu">E.2. 拡張機能メニュー</h2>
5D+ Plusは、メインウィンドウの **拡張機能 > 5D+ > 5D+ Plus** からもアクセスできます。
このメニューにあるすべてのコマンドは、ショートカットキーに割り当てることができます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738647548566_images_24_extension_menu.png" width="60%">

1. **メインダイアログ**: <a href="#a1-main-dialog" class="internal-link">メインダイアログ</a> を開きます
2. **分類**: <a href="#c1-classification" class="internal-link">分類オーバーレイ</a> を表示または非表示にします
3. **セレクタ**: <a href="#f-selector" class="internal-link">セレクタダイアログ</a> を開きます
4. **ライセンス**: <a href="#g-license" class="internal-link">ライセンスダイアログ</a> を開きます
5. **その他のツール:**
   1. **カメラを90度回転**: ビューを時計回りに90度回転させます。
   2. **複数オブジェクトの名前変更**: 複数のオブジェクトの位置に基づいて、増分する名前を生成します。
   3. **複数オブジェクトの保存**: 選択したオブジェクトを別々のSketchUpファイルとして保存します。
   4. **複数オブジェクトの回転**: 複数のオブジェクトをX、Y、またはZ軸を中心に回転させます。
   5. **オブジェクトの回転をリセット**: 複数のオブジェクトの向きをリセットします。
   6. **壁のペイント**: 壁の側面にマテリアルを自動的に適用し、タグを割り当てます。
   7. **中央へ戻す**: すべての拡張機能ダイアログをメイン画面の中央に戻します。これは、複数のモニターを使用していてダイアログが消えてしまった場合に役立ちます。

<h2 id="e3-context-menu">E.3. コンテキストメニュー</h2>
オブジェクトを選択して右クリックするとコンテキストメニューが表示され、便利な5D+のコマンドを見つけることもできます。以下のメニューが利用可能です：

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1738647886137_images_25_context_menu.png" width="60%">

1. **5D+ Classification (5D+ 分類)**: <a href="#c1-classification" class="internal-link">分類オーバーレイ</a> を表示または非表示にします
2. **5D+ Load Tags (5D+ タグの読み込み):** このメニューには、フォルダからのタグファイルのリストが含まれています。事前に設定されたSketchUpファイルがモデルに読み込まれると、線種、色、タグに割り当てられたテクスチャなど、ファイル内の同名の既存タグの属性が上書きされます。
   コンテキストメニュー (A) に表示される定義済みのタグファイルは、**カスタム設定** の <a href="#d5-1-tags-folder" class="internal-link">タグフォルダ</a> を介してカスタマイズできます。
   *注意: この機能に使用できるのは、5D+ Auto Tagの **タグのエクスポート** 機能でエクスポートされたSketchUpファイルのみです。*
3. **5D+ Other Tools (5D+ その他のツール):** <a href="#e2-extension-menu" class="internal-link">拡張機能メニュー</a> からのいくつかのクイックコマンドが含まれています。
4. **5D+ Grid (5D+ グリッド)**:
   a. 選択したグリッドの更新: 選択したグリッドを最新のグリッドデータに更新します。
   b. すべてのシーンのグリッドを更新: ワンクリックですべてのシーンのグリッドを更新します。
   c. 他のシーンへグリッドをコピー: 平面図シーン間でのみグリッドのコピーが可能です。
5. **5D+ Annotation (5D+ 注釈)**:
   a. 選択した注釈の更新: 選択した注釈を最新のオブジェクトデータに更新します。
   b. すべてのシーンの注釈を更新: ワンクリックですべてのシーンのすべての注釈を更新します。
   c. 他のシーンへ注釈をコピー: 平面図シーン間でのみ注釈のコピーが可能です。

---

<h1 id="f-selector">F. セレクタ</h1>
このダイアログは、ユーザーが「ワンクリック」でオブジェクトを選択するためのものです。

<a href="https://www.youtube.com/watch?v=3lS4FvwqEVg" target="_blank" class="external-link">ビデオチュートリアルを見る</a>

これは強力な選択ツールです。タグやマテリアルに基づいてフィルター処理するルールを設定し、グループや子グループ（ネストされたグループ）を開くことなく要素を選択できます。選択したすべての要素は、5D+ Auto Infoを使用して即座にレポートを作成するために使用できます。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737774144112_images_27_selector.png" width="90%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>A</td><td><strong>セレクタエリア</strong><br>デフォルトのセレクタを含む、すべてのセレクタを表示します。デフォルトのセレクタを編集・削除したり、独自のセレクタを作成したりする場合は、2番のボタンを使用します。</td></tr>
    <tr><td>B</td><td><strong>編集エリア</strong><br>すべてのセレクタを表示し、セレクタの作成、編集、削除、インポート、エクスポート、リセットを行うことができます。</td></tr>
    <tr><td>1</td><td><strong>検索ボックス</strong><br>検索ボックスに入力してセレクタのフィルタリングを開始します。</td></tr>
    <tr><td>2</td><td><strong>編集モード</strong><br>UIを編集モードに切り替えます。</td></tr>
    <tr><td>3</td><td><strong>クリア</strong><br>現在の選択をクリアします。</td></tr>
    <tr><td>4</td><td><strong>分離＆分離終了</strong><br><a href="https://curic.gumroad.com/l/isolate" target="_blank" class="external-link">Curic Birdcage - True Isolate</a> がインストールされている場合にのみ表示されます。これは、現在の選択を分離するのに役立つSketchUpプラグインです。選択したものだけを表示して他を隠すことで、オブジェクトを見やすくします。</td></tr>
    <tr><td>5</td><td><strong>新しいセレクタの作成</strong><br>セレクタ設定ダイアログを開き、新しいセレクタを作成します。</td></tr>
    <tr><td>6</td><td><strong>セレクタの編集</strong><br>セレクタボタンの横にある「3つの点」をクリックすると表示されます。<br>セレクタ設定ダイアログを開いてセレクタを編集します。</td></tr>
    <tr><td>7</td><td><strong>セレクタの削除</strong><br>セレクタボタンの横にある「3つの点」をクリックすると表示されます。<br>リストからセレクタを削除します。</td></tr>
    <tr><td>8</td><td><strong>完了モード</strong><br>UIを完了モード（Complete mode）に切り替えます。</td></tr>
    <tr><td>9</td><td><strong>インポート</strong><br>ファイル (JSON) からセレクタをインポートします。</td></tr>
    <tr><td>10</td><td><strong>エクスポート</strong><br>セレクタをファイル (JSON) にエクスポートします。</td></tr>
    <tr><td>11</td><td><strong>リセット</strong><br>デフォルトのセレクタにリセットします。</td></tr>
  </tbody>
</table>

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737774168134_images_28_selector_settings.png" width="90%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>A</td><td><strong>選択ルールの設定エリア</strong><br>選択ルールを設定するためのエリアです。複数の選択ルールを作成し、それらを1つのセレクタに組み合わせることができます。<br><br>ルールは「モデル全体」「現在の選択範囲」「自動選択」に適用できます。<br><br>「自動選択」のままにした場合、ルールは自動的に適用されます。選択範囲がない場合は「モデル全体」からオブジェクトを検索し、それ以外の場合は現在の選択範囲からオブジェクトを検索します。<br><br>ネストされたグループの各レベルで選択できる2つのレベルオプション「すべてのネストレベル」と「現在のレベル」があります。<br>- <strong>すべてのネストレベル</strong>: 現在のアクティブなグループレベルから開始して、すべてのグループ内のすべてのネストレベルで一致するオブジェクトを検索します。<br>- <strong>現在のレベル</strong>: 現在のグループレベルでのみ条件に一致するオブジェクトを検索します。</td></tr>
    <tr><td>B</td><td><strong>レベル1（ネストされたグループの）</strong><br>このセクションは、ネストされたグループの最初のレベル（モデルまたは現在の選択範囲からカウント）のルールを設定するために使用されます。</td></tr>
    <tr><td>C</td><td><strong>レベル2（ネストされたグループの）</strong><br>このエリアは、ネストされたグループの2番目のレベル（最初のグループの子グループなど）のルールを設定するために使用されます。</td></tr>
    <tr><td>1</td><td><strong>セレクタ名</strong><br>セレクタのカスタム名を定義します。</td></tr>
    <tr><td>2</td><td><strong>ボタンスタイル</strong><br>利用可能なスタイルのリストからセレクタボタンのスタイルを選択します。</td></tr>
    <tr><td>3</td><td><strong>ネストレベルの追加</strong><br>ルールを設定するために、さらに深いネストされたグループのレベルをもう1つ追加します。</td></tr>
    <tr><td>4</td><td><strong>選択を追加</strong><br>別の選択ルールをセレクタに追加します。</td></tr>
    <tr><td>5</td><td><strong>プレビュー</strong><br>セレクタが期待通りに機能するかどうかをプレビューします。</td></tr>
    <tr><td>6</td><td><strong>保存</strong><br>セレクタ設定を保存/適用します。</td></tr>
  </tbody>
</table>

---

<h1 id="g-license">G. ライセンス</h1>
このダイアログは、ユーザーがライセンスを管理するためのものです。

<img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737774178457_images_14_license.png" width="60%">

<table>
  <thead><tr><th>#</th><th>機能</th></tr></thead>
  <tbody>
    <tr><td>1</td><td><strong>ライセンスタイプ</strong><br>有効化されているライセンスのタイプ。</td></tr>
    <tr><td>2</td><td><strong>ライセンス情報</strong><br>ライセンス情報には以下が含まれます：<br>- 顧客: 顧客名<br>- 拡張機能名: 5D+ Plus<br>- アクティブ化済み: アクティブなシート数/総シート数<br>- 有効期限: 有効期限日</td></tr>
    <tr><td>3</td><td><strong>ライセンスメール</strong><br>顧客のメールアドレス。</td></tr>
    <tr><td>4</td><td><strong>ライセンスキー</strong><br>ユーザーがライセンスキーを入力するための入力ボックス。</td></tr>
    <tr><td>5</td><td><strong>ライセンスの購入 (Purchase License)</strong><br>ユーザーがライセンスを購入するためのウェブサイトを開きます。</td></tr>
    <tr><td>6</td><td><strong>ライセンスに問題がありますか？</strong><br><strong>ステップ 1: ライセンスの問題を確認する</strong><br>- SketchUpのインターフェースでライセンスキーに問題が発生した場合、ライセンスキーセクションの下にある「Your license has problem? Click here」ボタンをクリックします。<br>- このボタンをクリックすると、Lemon Squeezyのオーダー管理ページに移動します。<br><br><strong>ステップ 2: 顧客の確認</strong><br>- 本当の顧客であることを確認するため、ウェブサイトは注文時に使用したメールアドレスの入力を求めます。<br>- 正しいメールアドレスを入力すると、ログインリンクが記載されたメールが届きます。このリンクは60分間有効です。<br><br><strong>ステップ 3: 確認してログイン</strong><br>- 受信トレイを確認し、Lemon Squeezyから送信された最新のメールを探します。<br>- 「Sign in」ボタンをクリックして所有権を確認し、アカウントにログインします。<br><br><strong>ステップ 4: 注文の管理</strong><br>- 正常にログインすると、左側の列に注文リストが表示されます。<br>- このリストから <strong>5D+ Plus</strong> の注文を見つけて選択します。<br><br><strong>ステップ 5: ライセンス詳細ページを開く</strong><br>- 注文を選択すると、右側の列に注文の管理ページが表示されます。<br>- <strong>ライセンスキー</strong> (2) をクリックして、ライセンスの詳細を開きます。<br><img src="https://paper-attachments.dropboxusercontent.com/s_26823F384C91EBC672CBFE24B6D8C2FB026BB83797C175AE8BFF85F459EAD3D4_1737825444987_images_32_lemon_squeezy.png" width="80%"><br><br><strong>ステップ 6: シートを無効化する</strong><br>- ライセンスの詳細から、<strong>無効化 (Deactivate)</strong> ボタン (3) をクリックします。<br>- これにより、ライセンスに保持されている1つのシートが解放されます。<br><br><strong>ステップ 7: SketchUpでライセンスを再有効化する</strong><br>無効化が完了したら、SketchUpに戻り、ライセンスの再有効化を進めます。これで有効化プロセスが成功するはずです。<br><br><strong>まとめ</strong><br>上記のプロセスにより、他人に頼ることなくライセンスキーを自身で管理・保護できるようになります。資産を常に安全に保つために、手順に慎重に従ってください。</td></tr>
    <tr><td>7</td><td><strong>有効化</strong><br>ライセンスを有効化します。<br>有効化が成功すると、ボタンは「無効化」に切り替わります。このアクションにより、Lemon Squeezyのサーバーでライセンスに使用された「01」シートが追加されます。<br><br><strong>無効化</strong><br>ライセンスを無効化します。<br>無効化が成功すると、ボタンは「有効化」に切り替わります。このアクションにより、Lemon Squeezyのサーバーでライセンスに使用されていた「01」シートが削除されます。</td></tr>
    <tr><td>8</td><td><strong>ユーザーマニュアル</strong><br>ユーザーマニュアル（このドキュメント）へのリンクを開きます。</td></tr>
    <tr><td>9</td><td><strong>Facebook</strong><br><a href="https://www.facebook.com/5dplus.sketchup" target="_blank" class="external-link">5D+ SketchUpの公式Facebookページ</a> に移動します。</td></tr>
    <tr><td>10</td><td><strong>メール</strong><br>5D+サポートチームにメールを送信します。</td></tr>
  </tbody>
</table>

---

<h1 id="v1-8-0-update">v1.8.0のアップデートについて</h1>
バージョン1.8.0はメジャーアップデートです。以前よりもはるかに多くのカスタマイズが可能になりました。ユーザーは、カスタムタグを使用してカスタムシーンを定義し、5D+で利用可能な各ラベルのラベルモデルをカスタマイズできるようになりました（リリースノート を参照）。

バージョン1.8.0では、カスタマイズされた「分類 (Classifications)」の助けを借りて、オブジェクトにタグを割り当てる新しい方法も導入されています（SketchUp 2023以降で利用可能）。

以前のバージョンをカスタマイズしていた場合、ニーズに合わせて新しいバージョンを再設定する必要があります：
* 適切なラベル/グリッドモデルを適切なラベルに割り当てる（いくつか新しいラベルが導入されています）。
* どのシーンでどのタグを表示するかを定義する。
* タグ分類をどのように表示するかをカスタマイズする。
* IFC構成パネルを介してタグとIFCの関係を定義する。

新しいバージョンでは、タグをIFCメンバーにマッピングすることも可能になり、IFCエクスポートの準備が整ったモデルを簡単に作成できるようになりました。

---
*貢献者: Jure Judež*
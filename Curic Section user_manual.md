<meta name="robots" content="noindex, nofollow">

<style>
  body {
    max-width: 850px;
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
    margin-bottom: 1em;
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
    margin-bottom: 20px;
    background-color: #fff;
  }
  th, td {
    border: 1px solid #ddd;
    padding: 12px;
    text-align: center;
  }
  th {
    background-color: #f5f5f5;
    font-weight: bold;
  }
  .important-note {
    background-color: #fee;
    border-left: 5px solid #e53935;
    padding: 15px;
    margin: 20px 0;
    border-radius: 4px;
  }
  .important-note strong {
    color: #c62828;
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

# Curic Section ドキュメンテーション

<div style="background-color: #eaf2f8; padding: 15px; border-radius: 8px; margin-bottom: 30px; border-left: 5px solid #0078D7;">
  <strong>📄 公式参考資料 (PDFリンク)</strong>
  <ul style="margin-top: 8px; margin-bottom: 0;">
    <li><a href="https://cdck-file-uploads-global.s3.dualstack.us-west-2.amazonaws.com/sketchup/original/3X/0/d/0dbc49deeb4a70982d73b59c87483e0a0b9bdcbd.pdf" target="_blank" class="external-link">Curic Section manual - WIP (英語公式マニュアル)</a></li>
    <li><a href="https://cdck-file-uploads-global.s3.dualstack.us-west-2.amazonaws.com/sketchup/original/3X/f/b/fb49faa8ff2d436cd4f100fa0783d45808657ce6.pdf" target="_blank" class="external-link">Curic Section UI 図解資料 (フランス語＋英語)</a></li>
  </ul>
</div>

## はじめに (Introduction)
Curic Sectionは、断面カットにおける手間のかかる「ハッチング作成」を簡略化するためのSketchUp拡張機能です。ユーザーの設定に基づいて断面にジオメトリ（面）を生成し、適切なマテリアルを適用します。また、生成されたジオメトリやベクターハッチングをDXF形式でエクスポートする機能も備えています。

**バージョン比較**
| 機能リスト | Curic Section (有料版) | Curic Section Lite (無料版) |
| :--- | :---: | :---: |
| シーンごとの断面作成/管理 | ✅ | ☑️ |
| タグ/マテリアルごとの断面塗りつぶし | ✅ | ❌ |
| タグ/マテリアル マネージャー | ✅ | ☑️ |
| 図面スケールの設定 | ✅ | ☑️ |
| Multimat (マルチマテリアル) | ✅ | ❌ |
| カスタム断面線幅 | ✅ | ❌ |
| DXFエクスポート | ✅ | ❌ |

---

<div class="important-note">
  <strong>🚨 重要な注意事項 (IMPORTANT NOTES)</strong>
  <ul>
    <li>断面平面（Section plane）は、モデルのツリー構造の<strong>ルート（最上位の階層）</strong>に配置する必要があります（Skalpと同様です）。</li>
    <li>複数の断面平面を同時にアクティブにすることはできません（異なるコンテキストであっても不可です。Skalpは可能です）。</li>
    <li><strong>結果として：</strong>立面図（Elevation）を作成するには、2つのシーンを作成する必要があります。
      <br>1つ目は「見えている部分」用で、Curicを有効にし、奥行きを表現するためにFog（霧）や白背景を設定します。2つ目は「背面のカット」を利用したサンドイッチモードで、スタイルを「面なし（without faces）」に変更します。そしてLayOut上で、後者を線画として重ね合わせることで「エンジニアタイプ」の立面図を得ることができます。2つのシーン間でカメラの位置が完全に一致していることに注意してください。</li>
  </ul>
</div>

---

<h2 id="quick-start">1. クイックスタート (Quick start)</h2>
できるだけ早くCuric Sectionを使い始めたい場合は、以下の手順に従ってください。

1. 断面カットを **「タグ（Tag）」** で作成するか、**「マテリアル（Material）」** で作成するかを決定します。「タグ」を選択する場合は、オブジェクトが適切なタグに配置されていることを確認してください。
2. <a href="#materials-window" class="internal-link">Materials window (マテリアルウィンドウ)</a> で断面用のマテリアルを準備するか、<a href="#materials-window" class="internal-link">ライブラリからインポート</a>します。
  <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154045.png" width="50%">
3. Curic Sectionのメインウィンドウ（Settings）を開きます。
  <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154055.png" width="50%">
4. ボタンをクリックして新しいセクションを作成します。
5. 「Cut by（カットの基準）」で、Tag または Material を選択します。
6. スケール（Scale）を選択します。
7. 「Tags（またはMaterials）」タブに移動し、各タグ/マテリアルを、手順2で作成した対応するCuric断面マテリアルにマッピング（関連付け）します。
8. ツールバーの「Apply（適用）」または「Refresh（更新）」ボタンをクリックして、モデル内にセクションを作成または更新します。

---

<h2 id="what-does-it-do">2. Curic Sectionの裏側の仕組み (What does it actually do?)</h2>
セクションを作成した時、ツールは裏で以下のタスクを実行しています（理解しておくとトラブルシューティングに役立ちます）。

1. Curic Sectionによって作成されるすべてのタグ用の**新しいフォルダ**を作成します。
   * `Materials` フォルダ: `SMat-<マテリアル名>` および `SMat-linewidth`
   * `Scenes` フォルダ: `SScene-<シーン名>`
   * `Section Planes` フォルダ: `SPlan-<シーン名>`
2. 断面カットによって作成されるすべてのオブジェクトを入れる「親グループ」を作成します（このグループは `SScene-<シーン名>` タグに割り当てられます）。
3. その親グループの中に、種類ごとに分けられた「面のグループ」を作成します（カットされたオブジェクトと同じタグが割り当てられます）。
   * **塗りつぶし面:** マテリアルで塗りつぶされ、`SMat-<マテリアル名>` にタグ付けされます。
     （詳細: <a href="#table-editor" class="internal-link">👉 Table editor を参照</a>）
   * **線幅の面:** 黒色（`#[Curic]Default1`）で塗りつぶされ、`SMat-linewidth` にタグ付けされます。
   * **境界エッジ:** 設定に従い `SLinesnap` にタグ付けされます。
4. 最後に、そのグループを**「ロック」**します。

> **💡 ヒント:** Curic Sectionが何を行ったかをよく理解するには、生成されたハッチングオブジェクトを選択して「ロックを解除（Unlock）」し、どのマテリアルとタグが割り当てられているかをよく観察してみてください。なぜなら、Curic SectionはSketchUpの特別な表示モード「タグ別カラー（Color by Tag）」をサポートしているからです。<br>
> スタイルがどのように機能するかについての詳細は、こちらのPDFを参照してください: <a href="#" class="external-link">01. vbo_sketchup_style (en).pdf</a>（※外部リンク）

---

<h2 id="toolbar">3. ツールバーとコンテキストメニュー</h2>

### ツールバーボタン
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154113.png" width="80%">

1. **Section cut settings:** <a href="#section-cut-window" class="internal-link">Section cut パネル</a>を開きます。
2. **Material settings:** <a href="#materials-window" class="internal-link">Material settings パネル</a>を開きます。
3. **Option 1, 2, 3:** マルチマテリアル（1つのオブジェクトに3種類のマテリアルを定義できる機能）のオプション1〜3を切り替えます。（詳細: <a href="#multis" class="internal-link">👉 Multis を参照</a>）
4. **Create Call-out Section/Region (詳細図の作成):** 選択した領域から新しいセクションを作成します。詳細図（ディテール）の作成に便利です。
5. **Create/Edit Interior Elevation (室内展開図の作成):** 室内展開図を自動作成します。選択した領域のすべての壁、床、天井を表示するためのセクションとシーンを自動的に作成します。
6. **Make/Edit Model bounding box (境界ボックス):** ビューとクリッピングを計算するための境界ボックス（バウンディングボックス）を作成/編集します。
7. **Select Tool (選択ツール):**
   * 断面の面をクリックすると、直接カット設定にアクセスできます。
   * ドラッグすると、特定のエリアの断面カットの変更を更新します。
8. **Send to Layout (LayOutへ送信):** シーンを選択して、新しいLayOutドキュメントに送信するためのメニューを開きます。
9. **Update Section (セクションの更新):** 現在アクティブなシーンのハッチングを再計算し、変更を更新します。

### コンテキストメニュー (右クリックメニュー)
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154125.png" width="50%">

断面平面を右クリックすると `Curic Section >` から以下のメニューにアクセスできます。
* **Deactivate / Remove:** 選択した断面平面におけるCuric Sectionのオン/オフを切り替えます。（Removeはセクションとシーンを削除します）。
* **Duplicate:** Curic Sectionの設定を維持したまま、現在のシーンを複製します（同じ断面平面を使用）。
* **Create CallOut/Section Region:** 選択した断面平面から詳細図セクションを作成します（ツールバーの4番と同じ）。
* **Update:** 断面カットの強制更新を行います（ツールバーの9番と同じ）。

---

<h2 id="section-cut-window">4. Section cut window (メイン設定画面)</h2>

### Scene (シーン) タブ
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154135.png" width="50%">

* **Cut by... (カット基準):** オブジェクトの表示方法に基づいて選択します。
  * **Tag (タグ):** オブジェクトが配置されているタグに基づいてハッチングを作成します。SketchUpの「タグ別カラー（Color by Tag）」オプションと併用するのに便利です（すべてのオブジェクトを白く表示し、断面にのみテクスチャを適用する建築図面など）。
  * **Material (マテリアル):** 「最上位のグループの面」に適用されているマテリアルに基づいてハッチングを作成します。面に直接適用されたマテリアルは無視されます。これにより、例えば壁の面にレンガのテクスチャを適用し、断面の塗りつぶしには別のテクスチャを適用するような詳細設定が可能です。
  <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154142.png" width="60%">
* <strong id="scale">Scale (スケール):</strong> 断面カット用に作成されるテクスチャのカスタムスケールを選択できます。スケールを変更すると、新しいスケールに合わせて断面の塗りつぶしが再調整されます。
* **Material (マテリアル):** 断面カットに適用されるデフォルトのマテリアルを選択します。有料版では同じオブジェクトに対して3つの異なる塗りつぶしを定義でき、ツールバーのボタン（白、黒、赤）で切り替えられます。（詳細: <a href="#toolbar" class="internal-link">👉 ツールバーのオプション3を参照</a>）
* **Clipping (クリッピング):** <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154154.png" width="50%">
断面平面の奥にクリッピングプレーン（またはFog）を作成します。指定した距離より奥にあるオブジェクトを表示したくない場合に便利です。
  * **Plane:** 指定距離より奥を隠す白い平面を作成します。
  * **Fog:** 平面の代わりにSketchUpのFog（霧）を使用します。
  * **Distance / Opacity:** 距離と不透明度（Fogの場合はフォールオフ距離）を設定します。
* <strong id="line-snap">Line Snap:</strong> Curic Sectionは線幅を表示するために「新しい面」を作成するため、これがLayOutでのオブジェクトへのスナップを妨げることがあります。Line Snapをオンにすると、ハッチングのすぐ上に「新しい断面カット線」を作成し、SketchUpおよびLayOutでのスナップを容易にします。（詳細: <a href="#line-width" class="internal-link">👉 Line Width を参照</a>）
* <strong id="create-thin-line-width">Create thin Line Width:</strong> オフの場合、0.18mm未満の線幅は生成されません。
* **Fit View to bounds:** カットされているオブジェクトに合わせてカメラビューを自動的にフィットさせます。

---

<h2 id="tags-material-tab">5. Tags / Material タブ と Table Editor</h2>

「Cut by」の設定に応じて、タグまたはマテリアルのリストが表示されます。
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 162532.png" width="80%">
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 162540.png" width="80%">

1. 断面カットを適用するタグまたはマテリアルを選択します。
2. **`+ / -` ボタン:** ドロップダウンリストにタグ/マテリアルを追加・削除します。
3. **グリッドボタン:** 詳細なテーブルエディター（Table Editor）を開きます。
4. **トグルスイッチ:** そのタグ/マテリアルにおける断面塗りつぶしをオン/オフにします。

<h3 id="table-editor">Table editor (テーブルエディター)</h3>
プロパティを一括で編集・割り当てができる一覧表です。（※変更した際は必ず `Apply` をクリックしてください）
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154253.png" width="80%">

* <strong id="line-width">Line Width (線幅):</strong> マテリアルごとにカスタムの線幅を指定できます。
* **Z-Index (Zインデックス):** 複数のオブジェクトが重なっている場合、どのマテリアルを前面に表示するかを指定します。「数値が大きい」ほど、他のマテリアルの「後ろ」に隠れます（0 = 一番上）。この数値は、断面平面からハッチング面までの「距離（単位の1/10）」を意味します。
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154304.png" width="80%">

* **Multimat (マルチマテリアル):** 追加のジオメトリを描画することなく、単一の断面カットに複数のハッチング（例：プラスター層を持つレンガの壁など）を作成できます。
  * これを使用するには、見かけの厚みを作成したい表面（側面）にタグまたはマテリアルを割り当てます。
  * Multimatの数値に、表示させたい厚みの値（単位）を入力します。（※マイナスの値にすると、実際のジオメトリの「外側」に拡張されます）
  * Curic設定で<a href="#use-level-of-details" class="internal-link">Level of detail</a>がオンになっており、2つのエッジ間の距離が適切に表示できないほど小さい場合（現在の<a href="#scale" class="internal-link">スケール</a>による）、Multimatセクションは生成されません。
  <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154315.png" width="60%"> 
  <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154323.png" width="60%">

  
* **Merge border (境界の結合):** オンにすると、同じ種類の塗りつぶし同士の間にある境界線（エッジ）が作成されず、一体化して表示されます。
  <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154332.png" width="60%">
* **Follow object axis (オブジェクトの軸に従う):** X, Y, Zの各軸に対して異なるテクスチャを定義し、ハッチングの向きをオブジェクトの軸に合わせることができます。
  <img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154338.png" width="80%">

---

<h2 id="entity-tab">6. Entity (エンティティ) タブ と 全体設定</h2>

### Entity タブ
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154347.png" width="40%">
「Instance」トグルを使用すると、選択したオブジェクトごとにCuric Sectionのオン/オフを切り替えることができます。オフの場合、そのオブジェクトには断面カットが作成されません。
シーンセクションが選択されている場合、ウィンドウが変化し、選択したセクションオブジェクトをグループに「Explode（分解）」するオプションが表示されます。
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154354.png" width="40%">

<h3 id="settings-window">Settings window (全体設定)</h3>
メインウィンドウ右上の歯車アイコンからアクセスします。
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154401.png" width="60%">

* **Cut object:** 断面カットを「Solid（ソリッド）のみ」に作成するか、「All（すべての閉じたオブジェクト）」に作成するかを選択します。
* **Limit object's faces:** 生成される面の数を設定した数値に制限します。
* **Alert complex object:** 上記の制限を超える面を持つオブジェクトが存在する場合に、警告ポップアップを表示するかどうかを設定します。
* **Cut hidden objects / Cut invisible layers:** 非表示のオブジェクトやレイヤをカットするかどうか。パフォーマンス向上のためには「No（オフ）」にしておくのがベストです。
* **Always create LineSnap on new Section:** 新しいセクションごとに常にLine Snapオブジェクトを作成します。（詳細: <a href="#line-snap" class="internal-link">👉 Line snap を参照</a>）
* **Update all Section Page when change Section Plane:** 断面平面が変更（移動など）された場合、同じ断面平面を使用している関連シーンをすべて自動的に更新します。
* **DXF Export:** エクスポート時の線幅（Line weight）と線種スケール（Line style scale）を指定します。
* <strong id="use-level-of-details">Use Level of Details (LOD):</strong> オブジェクトが非常に薄い場合、断面線の幅がオブジェクトの幅よりも太くなってしまうことがあります。これをオンにすると、そのような面でのハッチングや断面線の作成をスキップします。
* **LOD Scale:** LODが有効な場合の乗数をカスタム設定できます。<a href="#use-level-of-details" class="internal-link">Use Level of Details</a> がオンの時に機能します。数値を上げると、断面線幅よりも厚い面であってもスキップされるようになります。

---

<h2 id="materials-window">7. Materials window (マテリアルウィンドウ)</h2>

<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154440.png" width="40%">

<ul>
  <li><img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154415.png" alt="Material tool icon" style="display: inline-block; margin: 0 5px 0 0; box-shadow: none; height: 1.6em; vertical-align: middle;"><strong>Material tool (塗りつぶしツール):</strong> 選択したマテリアルで断面を「直接塗りつぶす（フィル）」ことができます。これはタグやマテリアルから自動作成された塗りつぶしを上書き（オーバーライド）します。
    <ul>
      <li><em>注意:</em> これを使用した場合、セクションは自動的に更新されません。手動でUpdateボタンを押す必要があります。</li>
    </ul>
  </li>
  <li><img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154449.png" alt="Sample tool icon" style="display: inline-block; margin: 0 5px 0 0; box-shadow: none; height: 1.6em; vertical-align: middle;"><strong>Sample tool (スポイト):</strong> モデルからマテリアルを抽出してプロパティを編集します。</li>
  <li><img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154458.png" alt="Save / Load materials icon" style="display: inline-block; margin: 0 5px 0 0; box-shadow: none; height: 1.6em; vertical-align: middle;"><strong>Save / Load materials:</strong> Curicの「Multis」マテリアルをディスクに保存し、別のファイルで読み込んで使用できます。</li>
</ul>

<h3 id="multis">Multis (マルチマテリアル) の設定</h3>
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154507.png" width="40%">
1つのオブジェクトに対して3種類の異なるマテリアル（Optional 1, 2, 3）を定義できる特別なマテリアルです。ツールバーの「白・黒・赤」のボタンで瞬時に切り替えられます。
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154516.png" width="80%">
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154526.png" width="80%">

* **Texture fit size:** 適用先のオブジェクトのサイズに合わせてテクスチャを引き伸ばします。
* **Align with object:** テクスチャの軸をオブジェクトの軸に合わせます（※現在バグにより機能しません）。
* **Pattern CAD:** DXFエクスポート時の対応するCADハッチングパターンとスケールを指定します。

---

<h2 id="known-issues">8. 既知の問題と制限事項 (Bugs & Limitations)</h2>

* **Settings > Tags/Materials:** 変更を行った際は、必ず **「Apply（適用）」** ボタンをクリックしてください。
* Tags/MaterialsタブのApplyボタンをクリックしても、断面カットは自動的に更新（リフレッシュ）されません。Scenesタブに移動してそこから適用するか、ツールバーのRefreshボタンを使用する必要があります。
* 0.18mm未満の線幅は、"<a href="#create-thin-line-width" class="internal-link">Create thin line widths</a>" が有効になっていない限り表示されません。
* DXFのエクスポートはSketchUpをクラッシュさせる可能性があります。
* **マテリアル作成時のバグ:** 新しいSketchUpマテリアルを作成した際、Curic Materialパレットが開いていると、ウィンドウを一度閉じて再度開くまで新しいマテリアルが表示されません。
* **Defaultマテリアルから作成すること:** 新しいマテリアルを作成する際は、必ず他のマテリアルからではなく「Default」マテリアルから開始してください。そうしないとCuric Sectionが正しく認識しません。
<img src="C:\Users\PC-92\Desktop\manual-site\images\2026-02-25 154536.png" width="40%">
* 「Align with object（オブジェクトに合わせる）」機能は現在機能しません。
* 「Pattern CAD」を選択した際、選択した内容が記憶されないバグがあります（非マルチマテリアルの場合）。
* 断面塗りつぶしのテクスチャに使用されているマテリアルを変更しても、「タグ別カラー（Color by Tag）」/「隠線（Hidden line）」モードの断面塗りつぶしは自動的には更新されません（タグテクスチャを手動で更新する必要があります）。
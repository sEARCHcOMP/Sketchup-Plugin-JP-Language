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
  
  /* --- 疑似動画プレイヤー --- */
  .yt-link {
    position: relative;
    display: block;
    margin: 20px auto;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 4px 10px rgba(0,0,0,0.15);
    transition: transform 0.2s;
    background-color: #000;
    max-width: 500px;
  }
  .yt-link:hover {
    transform: scale(1.02);
  }
  .yt-link img {
    width: 100%;
    margin: 0;
    opacity: 0.9;
    display: block;
  }
  .play-btn {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: rgba(255, 0, 0, 0.8);
    width: 68px;
    height: 48px;
    border-radius: 12px;
  }
  .play-btn::after {
    content: "";
    position: absolute;
    top: 50%;
    left: 53%;
    transform: translate(-50%, -50%);
    border-top: 10px solid transparent;
    border-bottom: 10px solid transparent;
    border-left: 16px solid #fff;
  }
  .video-title {
    font-size: 0.85em;
    font-weight: bold;
    text-align: center;
    margin-top: 12px;
    color: #444;
    line-height: 1.4;
  }
  
  /* モード比較用のハイライト */
  .mode-box {
    background-color: #fff;
    border: 1px solid #ddd;
    padding: 15px;
    margin-bottom: 10px;
    border-radius: 6px;
  }
  .mode-box strong {
    color: #0078D7;
  }
</style>

# Curic DIO 2 ユーザーマニュアル

@curic4su の拡張機能スイートがどのように機能し、どのようにワークフローに組み込むのが最適なのかを解明する道に進むことに決めました。
昨日、Curic OI (Offset / Intersect) を含む Curic DIO 2 (Draw in Object) を深く掘り下げました。
TutorialsUpの動画を（50%の速度で）見ながら自分でも実験したところ、基本的に自分のためのチュートリアルをNotionに書いている状態になったので、ここで共有するのもそれほど手間ではないと考えました。どれくらい興味を持ってもらえるかはわかりませんが、フィードバックをもらう価値はあると思ったのです。

市販されている製品のリンクを貼るルールがよくわからないので、とりあえず今はYouTubeの動画へのリンクだけを貼っておきます。

**参考動画（TutorialsUpによる解説）：**

<div class="video-grid" style="margin-bottom: 30px;">
  <div class="video-card">
    <a href="https://www.youtube.com/watch?v=4SpC0cgxB5U" target="_blank" class="yt-link">
      <img src="https://img.youtube.com/vi/4SpC0cgxB5U/hqdefault.jpg" alt="TutorialsUp DIO Video">
      <div class="play-btn"></div>
    </a>
    <div class="video-title">長編で非常に密度の濃い<br>DIO 2 チュートリアル</div>
  </div>
  
  <div class="video-card">
    <a href="https://www.youtube.com/watch?v=Kqgod1pukJ8" target="_blank" class="yt-link">
      <img src="https://img.youtube.com/vi/Kqgod1pukJ8/hqdefault.jpg" alt="TutorialsUp OI Video">
      <div class="play-btn"></div>
    </a>
    <div class="video-title">少し短めな<br>OI チュートリアル</div>
  </div>
</div>

*(注：深く掘り下げすぎて時間が足りなくなったため、一部の項目は作成途中（WIP）です)*

---

## DRAW IN OBJECT (ツール概要)

<img src="https://global.discourse-cdn.com/sketchup/original/3X/a/4/a410125a2e3a39a1d31593095b0dfcec7a082ba7.png" width="80%">

* **注意:** 最初の4つのボタンはDIOコマンドの実行中にのみ表示され、通常は表示されません。私は表示されたときにツールバー全体がズレないよう、ツールバーに空白のスペースを空けています。Curic Stretchの設定ボタンも同じ場所に置いています（同じように表示・非表示が切り替わるため、同時に画面に出ることはありません）。

* **"Draw in object" (オブジェクト内に描画) トグル:** このツールはすべてのDIOツールに影響します。オフにすると、これらは多かれ少なかれネイティブの描画ツールになります。オフの状態では、すべての描画は現在作業しているトップレベルのコンテキストで行われます。オンの状態では、描画はオブジェクトの**最も低いコンテキストレベル**で行われるか、`CTRL + 左クリック` で「Get Object」して描画対象として選択したオブジェクトのレベルで行われます。すべてのツールにおいて、これは `CTRL + TAB` で切り替え可能です。
* **"Create New Object" トグル:** Trowel専用の設定。詳細は後述の「Trowel」にて。
* **"Create Thickness" トグル:** Trowel専用の設定。詳細は後述の「Trowel」にて。
* **"Enable Offset" トグル:** Trowel専用の設定。詳細は後述の「Trowel」にて。

### Line (線)
コンテキストの外側からオブジェクト内に線を描画できます。
デフォルトでは、DIOは「線の描き始めの位置」に基づいて、どのオブジェクト内に描画するかを自動的に決定します。
赤と青で表示されるのは **SnapDims** で、描画している形状の最も近いエッジを参照します。キーボードで正確なオフセットを入力して形状を開始したり、ネイティブのオブジェクトスナップを使用したり、単純にフリーハンドでクリックして描き始めることができます。

テスト中、DIOツールがネイティブの描画ツールを完全に置き換えられるか検証しました。DIO Lineで線を描き始めるとき、最初のポイントをクリックする前はネイティブのLineのようには `SHIFT` キーで推論をロックできないことが分かりました（描き始めた「後」なら機能します）。そのため、ネイティブのLineやRectangleツールも残しておく価値があると考えています。

**【Inferences with Native Tools vs DIO tools:】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/9/8/981c73ab07e6577b052df2a9a4acd01b3016103c.gif" width="80%">
<img src="https://global.discourse-cdn.com/sketchup/original/3X/8/1/81decca10535fdfe908d10dd4fcb5c11f34cdf36.gif" width="80%">

SnapDimsを使用して描画を開始する機能は、"Draw in Object"モードがオンでもオフでも実行できます。これにより、DIOのLineツールはおそらくネイティブよりも優れていますが、推論については上記のようにネイティブの方が優れています。
カンマ（`,`）を使用して、2番目のSnapDimのみを入力することも可能です。

**【カンマを使用したSnapDimの入力:】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/8/c/8c6d46ff70e8871dc82bc2f8b1a99ed6de7e3164.gif" width="80%">

左上には **Object Info（オブジェクト情報）オーバーレイ** があり、描画しているオブジェクトの名前、レイヤ（タグ）、マテリアル、およびそのオブジェクトに関するアウトライナーの階層情報（レベル数や、それらのレベルに割り当てられたレイヤ・マテリアルなど）が表示されます。どれだけ深くネストされていても追跡し続けるようです。

**【Object Info オーバーレイ:】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/a/4/a4ea019b5c89f00ad249451e1e0ac340944b62ac.png" width="50%">

Lineツールを最初に起動したとき、そのまま描画を開始するか、`CTRL + 左クリック` で **Get Object** を行うことができます。`CTRL` を使用すると、DIOの自動的な挙動を上書きし、描画するオブジェクトを自分で選択できます。これは、多数のグループを持つ複雑なモデルに役立ちます。

> **Get Object に関するもう一つの注意点:**
> 私の解釈では、この機能は 1) DIOの内蔵フェースピッカー（自動選択）を上書きする方法であり、2) あるグループから別のグループへジオメトリを転写する方法でもあります。
> 重要なのは、DIOの操作中に `CTRL + 左クリック` を実行して、あるオブジェクトでの描画から別のオブジェクトでの描画に切り替えたり、あるいはそのオブジェクトの外側であるルートレベルに描画を切り替えたりできるということです。

Lineツールは、エッジ上で終了するか `ENTER` を押すまで、複数の線分に対してアクティブなままになります。完了後、「Continue with Trowel」オプションがオンになっていると、Trowelツールがアクティブになります。オフの場合は線を引き続けることができます。これはすべてのDIO描画ツールに適用されます。

### Rectangle (長方形)
コンテキストの外側から2点指定の長方形を描画できます。DIO Lineと同じ注意事項が適用されます。SnapDimsを使ってキーボードから初期オフセットを入力したり、`CTRL + 左クリック` で「Get Object」したりできます。ネイティブの長方形ツールには `SHIFT` キーでの推論がありますが、DIOにはありません。
描画を開始する前に、`TAB` キーで **2D / 3D** を切り替えることができます。3Dモードでは、長方形が描画されると即座に Trowel 操作が開始されます。2Dモードでは長方形を描画するだけです。

### Rotated Rectangle (回転長方形)
コンテキストの外側から3点指定の長方形を描画できます。DIO Rectangleと同じ注意事項が適用されます。

### Polyline (ポリライン)
コンテキストの外側からポリラインを描画します。「Line」との違いは、別のエッジに接続しても描画を停止しないことです。これは連続した境界線（閉じた形状）を描こうとします。実際、2つの点だけを描いて `ENTER` を押しても何も起こりません。3つの点を描いて `ENTER` を押すと、線が閉じられます。
線が閉じられると、Rectangleツールのように機能します。2Dモードの場合はそれで終了し、3Dモードの場合はTrowelに移行します。線の描画中に `ESC` を押すとポイントを元に戻せます。

### Circle (円)
コンテキストの外側から円を描画できます。

> **2Dモードと3Dモードに関する補足:**
> まず、2D形状を描画する唯一の方法は2Dモードにすることです。3Dモードに切り替えている場合、DIOでは「Trowelで厚みを0にして2D形状を作成する」ことは許可されていません。なぜそうなのかはわかりません。Trowel中にOffsetをアクティブにしてVCBでオフセットを0にすればある程度回避できますが、基本的には2D形状を描くには2Dモードに切り替える必要があります。
> 第二に、LineとArcを除くすべてのDIO描画ツールには3Dモードがあります。Polylineツールは常に閉じた形状を描画する必要があるため、実質的にはPolygon（多角形）ツールであり、そのため3Dモードが存在します。

ツールチップには「`CTRL` + `+` または `-` を押してセグメント数を増減する」と書かれていますが、私の環境では常にこの通りには機能しませんでした。バグのようです。セグメント数を直接入力して `ENTER` を押すことで変更することはできました。

### Arc (円弧)
コンテキストの外側から2点指定の円弧を描画できます。セグメント数の事前調整についてはCircleツールと同じです。開始後はネイティブの2点円弧のように機能します。

---

## TROWEL (コテ) ツール
*プッシュ/プルとソリッドツールの操作を一つにまとめ、任意のコンテキストから別の任意のコンテキストへ適用します*

Trowelツールは非常に奥が深く、他のすべてのDIOツールを合わせたよりも複雑であると言えます。上級者が使えば、とてつもなく強力で多面的なツールになります。

`Create New Object`, `Create Thickness`, `Enable Offset` のトグルは、このツールにのみ影響します。
オプションとして「Continue with Trowel」がオンの場合、DIOの Line, Polyline, Rectangle, Circle, Arc が完了した後、自動的に Trowel が有効になります。3Dモードを持つツールについては即座にプッシュ/プルが始まります。それ以外の場合は、ツールは選択されますが、特定のオブジェクトをもう一度クリックするまではプッシュ/プル操作は開始されません。

### Trowelツールをアクティブにした際の初期オプション：
* **`CTRL + 左クリック`:** 他のツールで説明した通り「Get Object」を行います。
* **面を左クリック:** その面でプッシュ/プル操作を開始します。
* **エッジを左クリック:** そのエッジで `Chalkline` 操作を開始します（※OIツールの解説参照）。
* **`SHIFT + 面を左クリック`:** **Select Border** または **Select Hole** を実行します。これにより、面に穴が開いている場合でもそれを無視して「面の一番外側の境界（Border）」からボックスを作成したり、逆に「穴の境界（Hole）」からボックスを作成したりできます。これにより、通常のプッシュ/プル操作をより高速に行うことができます。
  * *(注：Select Holeについて。これはプッシュ/プルのメカニズムを反転させ、押し込むとユニオン（結合）になり、引っ張ると減算になります。詳しくは後述の動画解説で触れます)*
* **`SHIFT + エッジを左クリック`:** **Filter Face** または **Filter Loop** を実行します。最初は少し戸惑いましたが、基本的には「裏側の面（バックフェース）」を選択できるようにするための機能です。マウスを重ねているエッジに隣接する面のうち、「カメラから最もよく見えている面」を判断し、見えにくい方の面を選択対象としてフィルター（抽出）するという気の利いた処理を行います。このようなUIの繊細な工夫こそが、Curicを天才（G）たらしめている要素だと思います。
<img src="https://global.discourse-cdn.com/sketchup/original/3X/3/4/34253a6733cdda81faafd1eb77ca3d212fa67128.gif" width="50%">


### Trowelでプッシュ/プル操作を開始した後のオプション：
* 距離を入力するか、クリックして操作を完了させます。Trowelのトグル設定に応じて、面を押し引きする、面に穴を開ける、穴を開けてその場所にボックスを作成する、または穴を開けずにボックスを作成する、といった動作になります。
* **`SHIFT` をタップ:** プッシュ/プル操作を始める「前」に、コテで塗る対象となる**境界を移動**させることができます。SHIFTを押した後に2回クリックするだけの直感的な操作で、Sketchupの推論やキーボード入力を使って正確に移動できます。うまく活用すれば、既存のオブジェクトを参照して新しいオブジェクトを作成するための強力なツールになります。
* **`TAB` をタップ:** ソリッドツールの操作を**反転**させます。デフォルトでは押し込むと「減算」、引っ張ると「結合」ですが、これを反転させます。これはクールです。
* **`CTRL + TAB`:** DIOモードをオフに切り替えます。気が変わって、オブジェクトの外側（トップレベル）に新しいボックスを作りたくなった時に使えます。
* **`CTRL + 左クリック`:** 前述の Get Object です。現在のオブジェクト選択を上書きします。これも活用すれば非常に強力です。
* プッシュ/プルを**実行している最中**に、ネイティブの「移動」「回転」「スケール」ツールへのショートカットを使用できます。これらのツールが完了すると、プッシュ/プルに戻ります。

### Trowelの右クリックメニューで利用できるその他のオプション：

* **Create New Object トグル:** Trowelの形状が「新しいオブジェクト」になるか、描画しているオブジェクトの「一部」になるかを決定します。オンになっていると、元のオブジェクトと同じ階層に、独立した新しいオブジェクトが作成されます。デフォルトでは新しいオブジェクトはグループですが、オプションで "Object#x" という名前のコンポーネントにすることも可能です。
  * DIOの右クリック設定にある "Mode Style" が「Continue the Current」に設定されている場合、このトグルは一度アクティブになるとオンのまま維持されます。「Return Edit Mode」に設定されていると、Trowelを使用するたびにオフに戻るため、もう一度やりたい場合は再度アクティブにする必要があります。**（これに気づくのに永遠の時間がかかりました）**。この設定は "Create Thickness" にも適用されます。

* **Create Thickness トグル:** プッシュ/プルでマイナス方向の「カット（穴あけ）」操作を行う際に、その場所に新しいオブジェクトを作成します。これをオンにすると "Create New Object" がオフになり、逆もまた然りです。この新しいオブジェクトは常にグループになります。"New Object" とは異なり、元のオブジェクトにはしっかりと穴が開きます。

**【Normal mode, Create New Object mode, Create Thickness mode の違い:】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/f/4/f448db16cab6336c2112460e7591694079797c39.gif" width="80%">
<img src="https://global.discourse-cdn.com/sketchup/original/3X/c/b/cba8d0e5ab8c2ea536257ddc61634ff3f71f61dc.gif" width="80%">


* **Enable Offset:** オンにすると、プッシュ/プル操作中にコテの境界エッジにホバーし、左クリックすることで `Curic Offset` ツールに切り替えてオフセットを実行できます。これがオン・オフどちらであっても、Trowelを開始する前にエッジにホバーして `Chalkline` を実行することは常に可能です。これをオフにする理由は見当たりません。
<img src="https://global.discourse-cdn.com/sketchup/original/3X/4/f/4f42a3a91f16a4abc9a0f7a70799206737056b76.gif" width="80%">


**【Enable Offset のオンとオフの違い:】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/3/9/397b2d25927ba40c74fd155295d8ac3812067330.gif" width="80%">

* **Slice Face:** Trowelのプッシュ/プル「中」に実行するコンテキストメニューオプションです。手短に言えば、コンテキストの階層に関係なく、Trowelの面と見えているすべてのコンテキストを交差（インターセクト）させます。結果として生じた新しい境界を、再度Trowelでプッシュすることができます。
* **Coplanar Intersection:** 面と、それに隣接する同一平面上（コプレーナ）の面をコンテキスト階層に関係なく選択し、簡易的なストレッチ移動を試みます。ソリッドが面を貫通している場合は機能せず、同一平面である場合にのみ機能します。

---

## PICK ZONE と BOUNDING BOX

* **Pick Zone:** モデルのすべての階層にまたがる既存のコンテキストから、複雑な境界線を生成する方法です。平面（プレーン）を入力として受け取り、その平面で**モデル全体**をスライスし（用途によっては非常に広範囲になります）、その平面から交差するすべてのソリッドを差し引きます。結果として、Trowelでプッシュ/プル可能な1つ以上の境界が作成されます。目的の境界を選択すると、通常のTrowelとして機能します。

**【Examples of Pick Zone】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/c/2cb50f0a412e33ddfe05057a32dc12ff582f67c6.gif" width="80%">
*(Vertical plane with no closed loop)*
<img src="https://global.discourse-cdn.com/sketchup/original/3X/1/4/149996327fc6b0df2cfc76f8ff2621bbfa7533eb.gif" width="80%">
*(Horizontal plane with no closed loop)*
<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/8/285711dbcc1b69f7c186d6ffd33ae61f3167c209.gif" width="80%">
*(Horizontal plane with closed loop)*

* **BoundingBox:** このツールはかなり複雑で、ソリッドではない複雑なコンポーネントを使用して減算操作を行うことができます。要するに、バウンディングボックスの「ソリッドボリューム」を利用して、任意のコンテキストのオブジェクトから形状を差し引くことができます。UI上のハンドルをドラッグしたり、数値入力でオフセットを設定できます。また、直線的ではない（円やアーチ型などの）カスタム・カッティング・コンポーネントを設定することも可能です。

---

## ERASE (消去) ツール と隠し機能

* **Erase:** どの階層からでも、最下層のコンポーネントレベルにある面やエッジを消去します。`SHIFT` 修飾キーを使うと、消去ではなく「非表示（Hide）」に変更されます。
  * **【巧妙な隠し機能1】** ダブルクリックすると、オブジェクト全体を消去または非表示にします。
  * **【巧妙な隠し機能2】** `CTRL + ダブルクリック` をすると、同じ階層にあるすべてのソリッドオブジェクトに対して「Get Object」を実行します。時々動作が不安定になることがありましたが、選択したいすべてのオブジェクトを一時的にグループ化しておくと、計算が単純化されてうまくいきやすくなります。

これにより、以下のように多くの個別のオブジェクトを同時に複数カットすることが可能になります：
**【複数カットの例:】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/7/2/723a14d0477f2aab6bfea00a76e75e3257b5286c.gif" width="80%">

---

## その他のメモ・バグ報告

* DIOモードで作成された新しいオブジェクトは、常に描画しているオブジェクトと**同じコンテキストレベル**に存在し、**同じマテリアルとタグ**が適用された状態で作成されるようです。ただし、オブジェクトの各面に個別に適用されているマテリアルやタグについては考慮しないようで、予測不可能な結果をもたらすことがあります。
<img src="https://global.discourse-cdn.com/sketchup/original/3X/f/e/fee74c3dd8e2e929717d43250292f720320a6a4f.gif" width="80%">

* 今回は `Copy Layer`, `Copy Material`, `Copy Definition` については検証していません。
* `Isolate Object` と `Deselect Object` については理解できているつもりですが、私は普段 Curic Focus や Birdcage をアイソレーションに使っているので、誰か良いユースケースを教えてほしいです。
* **【バグと回避策】** ルート/モデル「以外」のコンテキストからDIOを使用しようとしたときに、ピッカーにバグが発生しました。また、最下層の「生のジオメトリ」レベルでTrowelを使用したときにクラッシュしたこともありました。基本的には、**最良の結果を得るためには可能な限り「ルートレベル」からDIOの作業を行い、それ以外の場合はこまめに保存する**ようにしてください。

---

## YouTube動画 (TutorialsUp) タイムスタンプ解説

動画内の重要なシーンと操作の意味を解説します。
*(※動画ではTutorialsUp氏を「she」より1文字少ないので「he（彼）」と呼びます)*

<div class="video-card main-video">
  <a href="https://www.youtube.com/watch?v=4SpC0cgxB5U" target="_blank" class="yt-link">
    <img src="https://img.youtube.com/vi/4SpC0cgxB5U/hqdefault.jpg" alt="TutorialsUp DIO Video">
    <div class="play-btn"></div>
  </a>
  <div class="video-title">Curic DIO 2 Plugin For SketchUp<br>(TutorialsUp 総合解説)</div>
</div>

* **0:40** - "Draw in object" モードを使用してトップレベルからグループ内に線を引き、その後そのグループにダブルクリックで入り、ネイティブのプッシュ/プルを使用して表面を0に押し込みます。
* **1:00** - "Continue with Trowel" モードをオンにして前回と同じことを行いますが、今回はトップレベルのまま表面を押し込むことができています。また、表面を「背面の奥」まで押し込むことができることも示しています。これは、ネイティブのプッシュ/プルでソリッドの領域を減算するよりもはるかに高速で簡単です。
* **1:10** - この部分は少し奇妙です。なぜなら彼の "Draw in object" ボタンはまだ押されたままだからです。オブジェクトの外側に描画するデモをしようとしているのだと思いますが、私は完全に再現できませんでした。私が彼と同じことをやろうとすると、こうなります：
  <img src="https://global.discourse-cdn.com/sketchup/original/3X/1/9/19dfbccf635eb23731b68a313a9280681c780e6c.gif" width="80%">
  DIOモードをオンにしたままモデル（トップコンテキスト）に描画できる唯一の方法は以下の2つだと考えています：
  * a) 線の描画を開始した後、終了する前に、オブジェクトの外側で `CTRL + 左クリック` をする（トリッキー！）
    <img src="https://global.discourse-cdn.com/sketchup/original/3X/7/8/78cee7ff57eec9e38cfd39e8cfd4cc0504a5262e.gif" width="80%">

  * b) SnapDimsが消えるまで中点から少し外れた位置をホバーする（トリッキー！おそらく意図しない挙動）
      <img src="https://global.discourse-cdn.com/sketchup/original/3X/4/2/4232b726c90ec0da059f1ce7915038f1bdbace16.gif" width="80%">

  方法(a)は100%機能することを確認しており、DIOツールを使いながら一時的にDIOモード外のモデリングを行う際の標準手順（SOP）になると思います。とてもクールです。2つ目の方法は、他の種類のスナップポイントでは確実に機能させることができませんでした。
* **1:25** - `CTRL + 左クリック` を使用した **Get Object** のデモ。複雑なモデルにおいて、作業したいグループ/コンポーネントを分離（アイソレート）するのに役立ちます。
* **1:50** - `TAB` キーを使用した **2Dモードと3Dモード** の違い。
* **2:30** - 3Dモードの**2点Rectangle（長方形）**ツールでオブジェクトに穴を開け、その後**trowel**ツールでその穴を元に戻しています。
* **2:40** - Rectangleツールの1点目と2点目のための**SnapDims** VCB（数値）入力。
* **3:05** - **3点Rectangle**ツールと**polyline**ツールによる穴の作成。
* **3:25** - **circle**と**arc**ツール。Arcには3Dモードがないため、手動でtrowelを行う必要があります。
* **3:45** - エッジ上でtrowelを使用して **chalkline** ツールを起動し、面上のエッジをコピーします。その後、trowelを続行します。
* **4:10** - **二重線 (double line)** モード（`CTRL`で切替）を使用したchalkline。右クリックのパイメニューから二重線の間隔を設定します。
  * ※このパート全般で、trowelツールが「引っ張る」と全体のオブジェクトに対する**ユニオン（結合）**として機能し、「押し込む」と**減算**操作として機能することを実演しています。この概念は後で再び登場します。
* **4:50** - **Chalkline** を使用した巧妙なクリック＆ドラッグ操作。Chalklineを開始し、頂点を推論してからクリック＆ドラッグして角度を設定しています。
  * 面の境界内であれば、スナップ可能なポイントであってもなくても角度機能が使用できるようです。テスト中、Chalklineの最初のクリックからドラッグした場合、ドラッグの終了時に操作が完了することも発見しました。まあ、1クリック節約できるという程度です。
        <img src="https://global.discourse-cdn.com/sketchup/original/3X/c/0/c08e576f6a7e21190b70976dfb3d7d73892a4c09.gif" width="80%">

* **5:30** - **Chalkline** と **Trowel** の一般的なデモ。5:45で、`TAB` を使って二重線の基準点を「左・右・中央」に変更する方法を示しています。
* **6:05** - アスタリスク `*` を使用したChalklineの**乗算 (Multiply)** VCB入力。スラッシュ `/` による**除算 (Divide)** も同様に機能します。
* **6:35** - trowelの「プッシュ」がオブジェクト全体からの減算操作であることを示す追加デモ。
* **6:55** - **Enable Offset** トグル機能のデモ。面をクリックしてtrowelを開始し、trowelの対象となっている境界のエッジをクリックして Curic Offset ツールを起動しています。そこからtrowelを続行します。
* **7:10** - 彼が何をしたのか理解するために何度も見直さなければなりませんでした。彼は**3点Rectangle**を使用して開口部の上に長方形を描きます。**3Dモード**なので自動的に新しい形状で**trowel**が始まります。次に、ショートカットでネイティブの**scale**ツールに切り替えます。`CTRL` を押してScale操作の基準を中央に変更し、幅を拡大します。その後、初めて **Create Thickness** トグルのデモを行います。このトグルは、trowelのプッシュで減算操作が実行された際に、同じコンテキストレベルのその場所に「新しいオブジェクト」を作成するモードをオンにします。

  **【要約すると：】**
  * **Enable Offset** を使用すると、trowel中のエッジをクリックしてCuric Offsetを実行できます。
  * trowelの**最中に**、ネイティブの**移動、回転、スケール**ツールを実行できます。つまり、trowelを開始する1回目のクリックの「後」で、trowelを終了する2回目のクリックの「前」の段階です。
  * **Create Thickness** を使用すると、trowelで減算したソリッドを「新しいオブジェクト」に置き換えることができます。
  * TutorialsUpは15秒の間に3つの全く新しい概念をデモするという意地悪なトリックを使いました（笑）。こちらの方が分かりやすい Create Thickness のデモです。
  <img src="https://global.discourse-cdn.com/sketchup/original/3X/3/8/38c28eb8c079b42d1a4fd000461350d1f12b6e4e.gif" width="80%">

* **7:55** - まず壁のグループに長方形を描き、trowelで引き出してそれがオブジェクトの一部であることを示します。次に、**“Create New Object”** をオンにして同じ操作を行います。すると、その面の形状を使用して、壁のオブジェクトとは「別の」新しいオブジェクトが作成されます。

  すでに「Normal」、「Create New Object」、「Create Thickness」モードの違いについては深く掘り下げました。**プッシュ操作**においては、これらには大きな違いがあります。
  <div class="mode-box">
    <ul>
      <li><strong>Normal + プッシュ</strong> = 純粋な減算</li>
      <li><strong>Create New Object + プッシュ</strong> = 境界を使用して新しいオブジェクトを作成し、元の境界はそのまま残す</li>
      <li><strong>Create Thickness + プッシュ</strong> = Normalのように減算しつつ、Create New Objectのように新しいオブジェクトを追加する</li>
    </ul>
  </div>
  **プル操作**の場合、これら3つのモードの違いはより微妙になります。
  <div class="mode-box">
    <ul>
      <li><strong>Normal + プル</strong> = オブジェクトへの純粋なユニオン（結合）</li>
      <li><strong>Create New Object + プル</strong> = 通常のユニオン操作が行われる場所に「別のオブジェクト」を作成し、元の境界はそのまま残す</li>
      <li><strong>Create Thickness + プル</strong> = まったく同じことを行うが、古い境界を削除する：</li>
    </ul>
  </div>
  <img src="https://global.discourse-cdn.com/sketchup/original/3X/d/c/dc1f17dbc4fac8fcb4db2f7ebd7f3204957a67e1.gif" width="80%">
  これら3つのモードをプッシュ操作とプル操作で実際に試してみて、前景または背景にあるオブジェクト（同じグループ/コンポーネント内）への影響を観察して、ロジックを理解してください。非常に予測しやすい動きです。

* **8:50** - **Chalkline Angle** ツールを使用し、その後プッシュしてソリッド全体から減算します。
* **9:10** - DIOを使用するには「ソリッド」で作業する必要があることを示しています。
* **10:30** - Trowel中の **Slice Face** コンテキストメニューオプション。Trowelの面と交差するすべての面のエッジを転写するだけのようなので、非常にシンプルだと思います。
* **11:00** - **Coplanar Intersection**、これは非常に興味深いです。互いに接している（＝同一平面上にある）オブジェクトに対してのみ機能します。彼の例では、もし柱が床板に1mmでも埋まっていればこの操作は機能しません。もう1つ興味深いのは、全く異なるコンテキストのオブジェクトに対しても機能することです。柱が1つのグループ（各柱もそれぞれグループ）になっていて、床板が次のレベル（あるいは複数のレベル先）にあったとしても機能します。
  * ※これに関する唯一のトリッキーな点は、trowelの最初のクリックを「する前」に面を右クリックする必要があるということです。つまり、trowelツールを選択しているが、まだ何もクリックしていない状態です。右クリックしてCoplanar Intersectionを選択すると、交差する面を特定した「後」でtrowelツールが開始されます。
* **12:40** - **Reverse Solid Tool**、プッシュ/プルのメカニズムをマスターしていれば簡単です。プッシュ操作をユニオンに、プル操作を減算に変更するだけです。
* **13:05** - DIO Rectangleと3Dモード＋プルを巧みに使い、壁の外側の角に対して迅速に減算操作を行っています。その後、もう一方の角でReverse Solidツールを使用してプッシュで同じことを行います。
* **13:30** - trowelのピック中の **`SHIFT`** により、**境界 (purple)** または **穴 (cyan)** を選択できます。これをプルと組み合わせることで、開口部の上にジオメトリを追加できます。TutorialsUpは新しいボックスを作成するために「Draw in Object」をオフに切り替えていることに注目してください。境界と穴を扱う際のトリッキーな点は、穴に対してはプッシュ/プルのデフォルトの性質が「反転」することです。穴の場合、プッシュがユニオン（結合）になり、プルが減算になります。彼は **Make New Object** または **Create New Thickness** をオンにして同様の操作を行うこともできました。
  テスト中に発見したのですが、新しいジオメトリを作成する際、「Create New Object」と「Draw In Object（オフ）」の間には非常にわずかな違いがあります：
  * **Draw In Object をオフ**にして任意のコンテキストの面をtrowelすると、その面をコピーして、現在作業しているコンテキストレベル（つまりトップレベル）に新しいボックスを作成します。
  * **Draw In Object をオン、かつ Create New Object をオン**にして任意のコンテキストの面をtrowelすると、効果はほぼ全く同じですが、作成されるグループ/コンポーネントが、trowelの対象となったグループ/コンポーネントと「同じコンテキストレベル」に配置されるという違いがあります。
* **14:00** - Draw In ObjectをオフにしたDIOとChalklineの使用デモ。すべての新しいジオメトリはトップレベルに別個のものとして作成されます。
* **15:15** - `SHIFT` キーを使用した、参照するtrowel面の移動。「trowelは本質的に、面に基づいて様々なソリッド操作を実行する『高性能な面ピッカー』である」という考え方を補強するものです。`SHIFT` によってその面を他のオブジェクトにコピー/移動/転写したり、新しいオブジェクトにしたりできます。`CTRL + 左クリック` による新しいオブジェクトの選択と組み合わせると、こんな面白いことができます：
  <img src="https://global.discourse-cdn.com/sketchup/original/3X/1/0/10a99b1b95e50ad53f2879238e10a7d76b51eb67.gif" width="80%">
* **15:30** - これらは本質的に、ネイティブのソリッドツールを使用するためのショートカットのように見えます。私はあまり使いませんが、オブジェクトと同じコンテキストで作業する必要がなく、またオブジェクト同士が同じコンテキストにある必要もないため、ネイティブのソリッドツールよりも優れているようです。これについてはもっと試してから報告します。
* **17:00** - **Fixit 101** が利便性のためにtrowelのコンテキストメニューにあります。私は試していません。SketchUp 2025でもまだサポートされているか確認できますが、私は一般的に最初からソリッドを保つことを好みます。
* **17:10** - 彼は非常に手短に **isolate object**（オブジェクトの分離）と **deselect object**（オブジェクトの選択解除）をデモしています。これら2つについては一旦保留にして、後で別に取り上げようと思います。
* **18:10** - ここから **Bounding Box** のウサギの穴（深い探求）が始まります。Bounding boxを使うと、複雑なグループやコンポーネントを持ったまま、そのバウンディングボックスを使って減算操作を行うことができます。事前選択（1つ以上のオブジェクト）が必要で、どのソリッドから減算しようとしているかを推測する組み込みロジックがあります。`CTRL + 左クリック` でオブジェクトをピックすることでそのロジックを上書きできます。その後、何もない空間をダブルクリックするか `ENTER` を押して減算を実行します。彼はまず1つのドアコンポーネントでこれを始めます。
* **19:10** - 彼はドアを移動し、再度操作を実行します。ネガティブスペース（穴）がコンポーネントの新しい位置に移動します。
* **19:20** - 複数のコンポーネントを事前選択して実行する様子を示します。次にそれらを移動し、空洞（穴）を新しい位置に移動する同じ操作を示します。その後、コンポーネントを切り抜かれたコンポーネントの外に移動し、最後に1回操作を実行して切り抜きを「削除」するデモを行います。
* **20:30** - ドアよりも厚い壁からドアを切り抜く様子を示しています。これには、右クリックのコンテキストメニューを使用してバウンディングボックスのオフセットを調整する必要があります。バウンディングボックスのハンドルを調整して別の方法でこれを行うこともできます。
* **21:20** - 新しいコンポーネントを作成する様子を示します。コンポーネントの軸がコンポーネントに揃っていることが重要そうですが、テストはしていません。
* **21:30** - 回転したコンポーネントでBounding boxを実行します。期待通りに機能します。次にコンポーネントをスケールし、その切り抜きを更新します。これも期待通りに機能します。
* **21:50** - **Bounding box** + **To Opening**。彼はまず、直線的ではないオブジェクト（円形の窓）に対してバウンディングボックスを使用する際の制限を示します。
* **22:30** - 次に、ネイティブのsketchupツールを使って円形窓のばらばらのジオメトリをグループ化し、そのフットプリントを使用してソリッドにする「カッティング（切り抜き）コンポーネント」を作成する手順を説明します。
* **23:10** - コンポーネントを選択し、右クリックして CuricDIOコンテキストメニューから **To Opening** を選択します。次にそのコンポーネントを非表示にし、窓のグループ＋非表示のカッティングコンポーネントを選択して、それらを1つのコンポーネントにします。その後、窓枠の内側の面の中点に軸を設定し、赤/青の軸を窓の前面（ただしカッティングコンポーネントの内側）に揃えます。
* **24:00** - 彼は以前の窓と同じように壁に新しいコンポーネントを配置し、通常通りBounding Boxを使用して円形の切り抜きを作成します。
* **24:30** - アーチ型ドアのコンポーネントで同じプロセスを繰り返します。
* **24:30** - *(※訳注: タイムスタンプ重複)* 曲面の壁にあるアーチ型ドアのコンポーネントで同じプロセスを繰り返します。今回は完全な切り抜きを作るために、カッティングコンポーネントを深くサイズ調整する必要があります。これはカッティングコンポーネントの内部から標準のプッシュ/プルで行われます。
* **26:10** - **DIO Erase** ツールの簡単なデモ。どの階層からでも、最下層のコンポーネントレベルにある面やエッジを消去します。`SHIFT` 修飾キーを使うと、消去ではなく「非表示（Hide）」に変更されます。
* **27:10** - **DIO Select** ツール。面やエッジをホバーして左クリックし、アウトライナーのどのレベルを選択するかを選ぶコンテキストメニューを開きます。動画では「グループ/コンポーネント」モードを使用していますが、彼がデモしていない「フェース/エッジ」モードも存在します。
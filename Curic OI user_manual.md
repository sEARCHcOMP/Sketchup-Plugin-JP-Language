<meta name="robots" content="noindex, nofollow">

<style>
  body {
    max-width: 800px;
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
  }
  h3 {
    margin-top: 2em;
    margin-bottom: 0.8em;
    color: #222;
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
    border-left: 5px solid #0078D7;
    background-color: #eaf2f8;
  }
  
  /* --- 動画カード＆グリッドの魔法のコード --- */
  .yt-link {
    position: relative;
    display: block;
    border-radius: 8px;
    overflow: hidden;
    background-color: #000;
    transition: transform 0.2s;
  }
  .yt-link:hover {
    transform: scale(1.03); /* カーソルを乗せるとフワッと浮く */
  }
  .yt-link img {
    width: 100%;
    margin: 0;
    opacity: 0.85;
    display: block;
    box-shadow: none;
  }
  .play-btn {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: rgba(255, 0, 0, 0.9);
    width: 60px;
    height: 42px;
    border-radius: 10px;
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
  
  .video-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); /* 画面幅に合わせて自動整列 */
    gap: 20px;
    margin-top: 15px;
  }
  .video-card {
    display: flex;
    flex-direction: column;
    background: #fff;
    border: 1px solid #eee;
    border-radius: 10px;
    padding: 12px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  }
  .video-title {
    font-size: 0.85em;
    font-weight: bold;
    text-align: center;
    margin-top: 12px;
    color: #444;
    line-height: 1.4;
  }
  .main-video {
    max-width: 500px;
    margin: 0 auto 30px auto;
  }
  
  details {
    background: #fff;
    padding: 15px;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.05);
    margin-bottom: 20px;
  }
  summary {
    font-weight: bold;
    cursor: pointer;
    color: #0078D7;
  }
</style>

# Curic OI ユーザーマニュアル

**参考情報・操作動画：**

### TutorialsUpの長編解説動画
OIの基本から応用までを網羅した詳細な解説動画です。

<div class="video-card main-video">
  <a href="https://www.youtube.com/watch?v=Kqgod1pukJ8" target="_blank" class="yt-link">
    <img src="https://img.youtube.com/vi/Kqgod1pukJ8/hqdefault.jpg" alt="TutorialsUp Video">
    <div class="play-btn"></div>
  </a>
  <div class="video-title">Curic OI Plugin for SketchUp<br>(TutorialsUp 総合解説)</div>
</div>

<details>
  <summary>▶ Curic公式 ショートデモ動画集（ここをクリックして展開）</summary>
  <p>特定の機能や操作のニュアンスを掴むための短いデモ動画集です。（クリックするとYouTubeが別タブで開きます）</p>
  
  <div class="video-grid">
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=YyA2W14oajQ" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/YyA2W14oajQ/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">1. CuricOI: Offset Intersect</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=ciuiV5HFFdY" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/ciuiV5HFFdY/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">2. CuricOI: Single Line</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=_-GvTKyviqk" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/_-GvTKyviqk/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">3. CuricOI: Double click</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=Sudq0zm45C4" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/Sudq0zm45C4/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">4. CuricOI: Offset Line: Double Line</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=Q4GFpnhIq48" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/Q4GFpnhIq48/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">5. CuricOI: Shift = lock face</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=3Sh8iF3uSKI" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/3Sh8iF3uSKI/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">6. CuricOI: Offset Loop</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=UokSQ83a9Fc" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/UokSQ83a9Fc/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">7. CuricOI: Intersect face</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=KDI9tOO8Vvg" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/KDI9tOO8Vvg/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">8. Curic OI v2.0: Say hello ChalkLine Tool</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=sP43VYb0t3w" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/sP43VYb0t3w/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">9. CuricDIO + CuricOI</div>
    </div>
  </div>
</details>

---

## CURIC OFFSET / INTERSECT
<img src="https://global.discourse-cdn.com/sketchup/original/3X/e/f/ef51ab3388600b66b876ee80de36a1efc7fbe497.png" width="80%">

このツールは主に `Curic Draw in Object` (DIO) のコンパニオン（補助）ツールです。モデルのトップレベルから最も深くネストされた階層にジオメトリを作成したり、あるコンテキストから別のコンテキストへ参照線を転写（コピー）したりできる機能を提供します。前のスレッドで議論したように、`ChalkLine` と `Offset` ツールは、実際にはDIOの `Trowel` ツールに直接組み込まれています。

私がこれらのツールを使用した限りでは、OIツールバーから呼び出しても、Trowelから呼び出しても、機能に違いは見られませんでした。唯一の違いは、完了した際に `ChalkLine` や `Offset` を繰り返し使用できるか、あるいは `Trowel` ツールに戻ってしまうかという点だけです。DIOを使用している場合は、Trowelを使ってChalkLineを引くことが多くなるでしょうが、ChalkLineを連続して使いたい場合は、専用のショートカットを使う方が効率的です。Trowelを使ってOffsetを呼び出すのはちょっと面倒なので、Offsetには絶対にショートカットを設定しておくべきです。

---

## CHALKLINE (チョークライン) ツール
*参照エッジやガイドを使用して、単一の面に単一の線を描画する*

* このツールは、オブジェクトを事前選択していても、していなくても機能に違いはないようです。
* ツールをアクティブにすると、次のツールチップが表示されます：
  `Pick an edge or face to offset, Double click = split all, Ctrl = Double line, Tab = Offset by distance, Ctrl+Tab = Make Cline`

* **修飾キーは長押しではなく、トグル（切り替え）式です。**
  * **`CTRL`**: 単一線 (single line) / 二重線 (double line) モードを切り替えます。
  * **`CTRL` + `TAB`**: Clineモードを切り替えます。この機能は最初は少し戸惑いましたが、ChalkLineツールを終了せずにメジャー（Tape Measure）ツールのガイド線を作成するための方法のようです。ネイティブ機能と違いがないようですし、YouTubeの動画でも使用例が示されていないため、これ以上深くは掘り下げません。そもそも「Cline」が何なのか、何の略なのかもよくわかりません。

**【Cline mode:】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/4/1/417a2502cddd4c8203f49b7630f462394c1bba77.gif" width="80%">

**【ChalkLine single line mode】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/5/6/569570f0578f1c8264c4e1aa5fe625fbe7eac6e7.gif" width="80%">

* **`TAB`**: 距離によるオフセット（Offset by Distance）モードを切り替えます。（つまり、40歳以上の方にとってはAutoCADスタイルのオフセットです）。

**【ChalkLine double line mode】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/7/8/788f3f5eedcb1ed191b2eec8255423cbced708ef.gif" width="80%">

* **二重線モードの時は、ツールチップが少し異なります：**
  `Pick point to define offset or enter value, drag to rotate, Ctrl = Single line, Tab = Change location, Ctrl+Tab = Make Cline`
* **`TAB`**: 位置変更（Change Location）モードを切り替えます。
  * **Centered（中心）** - 中心となる参照線を基準にして二重線を引きます。
  * **First line（第1線）** - 1本目の線を参照にして二重線を引きます。
  * **Second line（第2線）** - 2本目の線を参照にして二重線を引きます。

### ChalkLine 右クリック パイメニュー

**【ChalkLine Right Click Pie Menu】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/d/c/dcd39067cfa2349551589357633b889df0dfeaf9.png" width="50%">

* **Double line distance (12時の方向)** - 二重線モード使用時に、二重線の間の距離を設定できるダイアログを開きます。二重線モードがアクティブであれば、ツールを使用する前にVCB（数値入力ボックス）に距離を入力することも可能です。
* **One segment (2時の方向)** - 面全体を横断（交差）させずに、単一のセグメントのみを作成できるトグルです。
* **Multi faces (4時の方向)** - その反対のトグルです。デフォルトでは、ChalkLineはこのモードになっています。
  > *(※なぜCuricがこれを単なるトグルではなく、2つの別々のボタンにしたのかはよくわかりません。右クリックしてボタンを探し左クリックするのではなく、ALTキーをこのトグルの修飾キーとして使ってほしかったなとも思います。)*

**【One segment vs Multi faces】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/a/5/a5f3abb3d5ae721d57f2ff7bca8bbe33426c4fe8.gif" width="80%">

* **Push line (6時の方向)** - 単一の線を、既存の面から離れた2D面へと「プッシュ/プル」できるようにするトグルです。面白いツールですが、現状あまり使い道が思いつかないので、誰かユースケースを教えてほしいくらいです。

**【Push line mode】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/8/a/8abf2d668d6c62ef4142a5cde6a49599a0e8d768.gif" width="80%">

* **Show opposite distance (8時の方向)** - 赤いSnapDim（寸法線）を切り替えます。デフォルトではChalkLineはこのモードです。これをオフにする理由は全く思い当たりません。
* **Erase edge and auto fix vertex (10時の方向)** - 何か反応させるには、エッジの上にカーソルを置く必要があります。カーソルでハイライトされたエッジを削除し、面の境界を分割していたポイントを溶接（結合）します。たぶん？私はこれを使ったことがありません。

### ChalkLine を開始する最初のクリック後のオプション：
* マウスカーソルと推論（インファレンス）を使って、オフセット線を配置します。このステップでは、**どの面に線を引くかを選択できます。操作を開始した面である必要はありません。** これこそがまさにCuric OIの真の力が宿る部分です。

**【Drawing ChalkLines on different groups】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/8/b/8b88545685685a2155a2a14d19cfdbe9acf5b5e7.gif" width="80%">

* **`SHIFT` を押し続ける**と、推論が特定の面にロックされます。この機能はどのツールチップにも記載されていません。微調整や複雑なモデルでの作業に非常に役立ちます。

**【Using shift to isolate faces...】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/0/5/051ce37354747001749695cd8e2df564a2510691.gif" width="80%">

* オフセットの距離を設定するために、**SnapDims**（DIOのドキュメントスレッドで説明済み）が利用できます。
* **VCBにオフセット距離を入力**すると、その距離で単一線または二重線が引かれ、ツールが終了します。どちらのSnapDimも入力できることに注意してください。デフォルトでは青色の寸法が設定されますが、VCB入力の前に**カンマ (`,`)** を付けることで、代わりに赤色を設定できます。

**【VCB input of red SnapDim】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/b/2b9f4fb2f4f9e40e08c7ca36b2c6e59c34fbb8f5.gif" width="80%">

* **左クリックしてドラッグ (LEFT CLICK and DRAG)** すると回転モードに入り、角度のついた単一線や二重線を作成できます。クリックを離した瞬間に線が描画されます。この時点でVCB入力を行えば正確な角度を指定できます。
  > **【ここでの重要な注意点】**: 角度を設定するためのVCB入力は、**単一線モードでのみ**機能します。二重線のオフセット線を回転させることは可能ですが、クリック＆ドラッグを離したときの角度に固定されてしまいます。バグが原因で、システムが「二重線の間隔をVCB入力している」と勘違いしてしまうのです。角度のついたChalkLineを作成する場合は、常に単一線モードを使用することをお勧めします。

**【ChalkLine Rotate and VCB】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/b/2b79a8ea6b70fabe26e5481f444e31844cba2c84.gif" width="80%">

### ChalkLine 使用後：
* ここでのVCB入力はトリッキーです。**単一線モード**を使用した場合、意図した通りに機能します。（新しい入力値へとオフセット距離が変更されます）。**二重線モード**を使用した場合、次のChalkLineのための「二重線の間隔」が設定されてしまいます。これは前述したバグに関連するものです。
* ChalkLineは乗算（`*`）と除算（`/`）の**配列コピーに対応**しています。回転させた線に対しては、乗算のみに対応しています。

**【Linear array multiply and divide】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/b/2b9f4fb2f4f9e40e08c7ca36b2c6e59c34fbb8f5.gif" width="80%">

**【Polar array multiply】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/d/5/d5a9034b406308fccb2c4151c21925930b035f77.gif" width="80%">

TrowelがDIOの主役だったように、**ChalkLineはOIの主役**です。OffsetとIntersectツールは、理解するのも使うのもはるかに簡単です。

---

## OFFSET (オフセット) ツール
*面にオフセット境界を描画する*

* **初期のツールチップ：** <img src="https://global.discourse-cdn.com/sketchup/original/3X/1/a/1a244b97975d0364e12fa42b4c4d2d76035e7b1c.png" width="80%">
* Offsetは事前選択を気にしません。

ここにはそれほど多くのオプションはありません。面をクリックして、その面のオフセット境界を作成できます。ツールのUIは、マウスカーソルの下にある面をハイライトします。

* **`TAB`**: **Inside face（面の内側）モード**を切り替えます。UI上でどちらがどのモードなのか明確ではないため、これは少し混乱します。一方のトグル設定では、オフセット線が面の外側にある場合、UI上で破線で示されます。このモード中に境界の外側に線をオフセットしようとしても、マウスが別の同一平面上の面（コプレーナ面）の上にない限り何も起こりません（はい、ややこしいですね）。ツールが反対のトグル状態にある場合、ネイティブのオフセットのように、参照面の外側に2D面を作成できます。この状態では、Offsetは選択されたオブジェクトの内側にしか描画できません（はい、これもややこしいです）。
TutorialsUpの動画の6:20で2つのモードを実演しようとしていますが、ニュアンスの一部を伝えきれていないと思います。

**【Toggling Normal mode vs Inside face mode, then drawing in normal mode】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/8/b/8b088529145baec0d710feb7c8c23578d2c9ec97.gif" width="80%">

**【Interior offset in Inside face mode, then normal mode】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/4/d/4db1a13fbb381f02e1398493b4cf25f449b12655.gif" width="80%">

**【Offset onto separate object's coplanar face with each mode setting】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/0/7/071a4d321c99dba4e696e965da5730ee031073b4.gif" width="80%">
*(注：前半では新しい面が右側のオブジェクトのジオメトリの一部になりますが、後半では新しい線が左側のオブジェクトのジオメトリの一部になります。)*

理解しておくべき重要な点は、ChalkLineツールとは異なり、Offsetツールでオフセット線を他のソリッドに転写するには**同一平面（コプレーナ）である必要がある**ということです。私の見解では、この制限によりOffsetはChalkLineよりもはるかに非力でニッチなものになっています。

**【Can't offset to non-coplanar face】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/7/d/7d1841455261580e7eeeb1a933a624179570c443.gif" width="80%">

Offsetは面を選択する必要がありますが、寸法の測定に使用する「エッジ」も、どの境界がオフセットされるか、そしてどのオブジェクトに線を転写できるかに影響を与えます。UI上では、どのエッジが参照されているかが青いドットとして確認できます。

**【Inside boundary vs outside boundary】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/f/e/fe3479e848c340739ffe0755526812585811e5e6.gif" width="80%">

オフセットのために選択した面のエッジに対して、垂直な線に沿ってのみオフセットを転写できます。
<img src="https://global.discourse-cdn.com/sketchup/original/3X/c/1/c1779ae1946485f9b16ee1178f52e8960498b7d9.gif" width="80%">

また、Offsetの右クリックのコンテキストメニューにはオプションがほとんどありません。今回はパイメニューはなく、LengthSnapping（長さのスナップ）と UI Scale（UIスケール）を変更する機能があるだけです。これはIntersectも同様です。

### Offset を開始する最初のクリック後：
* マウスカーソルを使用して描画する面を選択します。これによりSnapDimの方向も設定されます。今回は青色の1つの寸法のみが表示されます。
* この時点で、**VCB入力**で距離を入力するか、**ネイティブの推論を使って左クリック**し、オフセット距離を決定します。

### Offset 使用後：
* **VCB入力**で、最後のオフセット距離を変更できます（ネイティブツールと同様）。
* 面を**ダブルクリック**すると、最後のオフセット距離を繰り返します。

**【VCB input, before and after offset. Also, double clicking to use previous offset distance】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/b/a/ba9c121178c32e551848ab2a4c05ef561a1dde50.gif" width="80%">

> *(※Curic Offsetが乗算や除算の配列コピーに対応していないと知ってがっかりしました。おそらくバグでしょう。)*

---

## INTERSECT (交差) ツール
*参照面を使用してソリッドに線を描画する*

* **初期のツールチップ：**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/3/9/3984b261645cfdfd6fc8529c857d5ecdf19884dc.png" width="80%">

* Intersectは事前選択を気にしません。

Offsetと同様に、Intersectは面を選択する必要があります。Offsetとは異なり、選択した面上の「エッジ」は一切気にしません。その面のエッジから測定するのではなく、その面から**垂直方向に**距離を測定します。
この時点では修飾キーはありません。ツールが求めているのは、ただ面を左クリックすることだけです。

### 面を選択した後：
* 選択された面はマゼンタ色で表示され、スライスのプレビューは赤色で表示されます。デフォルトでは、最初のオブジェクトに対して操作を実行しようとします。
* Intersectは、DIOツールに似た「get object（オブジェクト取得）」機能を使用します。面をクリックすると、その面が属するソリッドが選択され、緑色の破線の輪郭で表示されます。Intersect操作中に **`CTRL` を押しながら左クリック**すると、モデル内の別のオブジェクトを選択できます。このモードでは、現在の面を参照として使用して、そのオブジェクト上に境界線を作成できます。
* Offsetと同様に、ここには青色のSnapDimが1つ表示されます。これは、選択した面から可能な2つの垂直方向のいずれかになります。
* この時点で、**VCB入力**で距離を入力するか、**ネイティブの推論を使って左クリック**し、オフセット距離を決定します。

**【"Vanilla" Intersect】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/7/e/7ee5a15050548c59af6450757e0e9499b05a9ef4.gif" width="80%">

**【Intersect using "get object"】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/5/f/5f355491c7366a742c4634d67aa4c8316735c34a.gif" width="80%">

### Intersect 使用後：
* **VCB入力**で、最後のインターセクトの距離を変更できます（ネイティブツールと同様）。
* Intersectは、乗算および除算の**配列コピーに完全に対応**しています。

**【VCB input and multiply Intersect】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/b/9/b94fb22c636f00536d0b576847b238a5ed670a94.gif" width="80%">

**【Inference input and divide Intersect】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/3/f/3fcd4b4ba9ba527f2fa99b953fdc7f47df5de878.gif" width="80%">

ツールチップには「ダブルクリック = すべて分割（split all）」というオプションがあると書かれています。私はこれを多くの異なるオブジェクトでテストしましたが、何も機能させることができませんでした。きっと私が見落としている何かがあるはずです。誰か助けて？

重要な点として、Intersectは**常にソリッドの整合性を維持します**。内部に面を作成することはなく、操作対象のソリッドの外側に線を作成するだけです。
私はIntersectのことを、ChalkLineの「少し不器用なお兄ちゃん」くらいに考えています。ChalkLineがやるようなことをやりますが、エッジの代わりに平面（プレーン）を使い、それほど繊細さや機能性はありません。その強みは、一度の操作でより多くのジオメトリを生成できる能力にあります。そして、使うのがとてつもなく簡単です。

---

## イースターエッグ（隠し機能）とバグ (EASTER EGGS / BUGS)

* ChalkLine使用中に**ダブルクリック**すると、内部の境界エッジを外部の境界まで延長します。別に派手な機能でも特別なオプションがあるわけでもありませんが、かなり隠された機能です。

**【ChalkLine double click】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/a/2aff3793fcf1bab33d25da83cb18b6617f9ebc0d.gif" width="80%">

* ChalkLineをアクティブにしてから最初のクリックを行うまでの間の **VCB入力**は、単一線モードではバグがあります。単一線のChalkLineの「後」に実行すれば、その線を再配置するために機能します（ネイティブツールで期待される通りに）。しかし、直前のChalkLine操作のメモリがない状態で行うと、バグレポートが発生します（クラッシュはしませんが、レポートをメール送信するためのダイアログボックスが出ます）。
<img src="https://global.discourse-cdn.com/sketchup/original/3X/e/8/e85ab9ccf39483d2719d0c272405ba8031736852.gif" width="80%">
* しかし、**二重線モード**においては、これが二重線の間隔を設定するためのより効率的な方法になるようです（右クリックのパイメニューからダイアログに打ち込むよりも）。この結果として、二重線のChalkLineに対しては「角度の入力ができなくなる」という事態を招いています。基本的に、VCBは二重線モードと競合（コンフリクト）を起こしているのです。
* OIのすべてのツールにおいて、最初のクリック時に**クリック＆ドラッグ**を行うと、クリックを離した時点で線が描画されます。ツールの微調整機能のいくつかは間違いなく失われますが、ユースケースは想像できます。どれだけのクリック数が節約できるか考えてみてください！

**【One click operations】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/8/a/8ae1dc0fd1537890f0e867e8d20925cb9dcd831f.gif" width="80%">

* ChalkLineは、ガイドライン上でいくつかの方法でアクティブにして、新しいジオメトリを生成できます。他のエッジと全く同じように参照エッジとして使用できますし、**Push Edge モード**がアクティブな場合は、新しい面を作成するための方法として使用できます。しかし、これはどうやら少しバグっているようです。私の環境では、幅1メートルの面しか作成できませんでした。推測ですが、Curicは宇宙を壊して無限の長さの面を作りたくなかったので、ただ一定の数値（1m）を選んだのでしょう。

**【ChalkLine and guides】**
<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/2/225e800cf837898906a780158d324302a08af53f.gif" width="80%">

* Trowelツールとは異なり、Curic OIはどの階層（レベル）で描画しても安全なようです。今のところ、いかなる理由でもクラッシュしたことはありません。
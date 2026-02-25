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
  
  /* --- 疑似動画プレイヤーの魔法のコード --- */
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

# Curic Stretch ユーザーマニュアル

**参考情報・操作動画：**

### TutorialsUpの長編解説動画
Curic Stretchの基本から各ツールの詳細を網羅した解説動画です。

<div class="video-card main-video">
  <a href="https://www.youtube.com/watch?v=NHWaGkMZNyw" target="_blank" class="yt-link">
    <img src="https://img.youtube.com/vi/NHWaGkMZNyw/hqdefault.jpg" alt="TutorialsUp Video">
    <div class="play-btn"></div>
  </a>
  <div class="video-title">How to Use Curic Stretch Plugin | SketchUp</div>
</div>

<details>
  <summary>▶ Curic公式 ショートデモ動画集（ここをクリックして展開）</summary>
  <p>特定の機能や操作のニュアンスを掴むための短いデモ動画集です。（クリックするとYouTubeが別タブで開きます）</p>
  
  <div class="video-grid">
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=__gQKixlKWs" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/__gQKixlKWs/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">1. Curic Stretch: filter and lock entity</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=o3ZZYxaLAEo" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/o3ZZYxaLAEo/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">2. Curic Stretch: stretching entities for SketchUp</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=tITx9UaKmeQ" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/tITx9UaKmeQ/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">3. Curic Stretch is now available!</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=rfTChHfAx1I" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/rfTChHfAx1I/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">4. Curic Stretch: Resize Cabinets</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=To9pWG8ii18" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/To9pWG8ii18/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">5. Curic Stretch: Box Select - Move windows</div>
    </div>
    <div class="video-card">
      <a href="https://www.youtube.com/watch?v=EQAxFflkmW0" target="_blank" class="yt-link"><img src="https://img.youtube.com/vi/EQAxFflkmW0/hqdefault.jpg"><div class="play-btn"></div></a>
      <div class="video-title">6. Curic Stretch: Quickly stretch stair</div>
    </div>
  </div>
</details>

---

## CURIC STRETCH の概要

次にCuric Stretchをやるか、Curic Sectionをやるかで迷いましたが、Sectionはもっと長大なプロジェクトになりそうなので、まだうまく説明できる自信がありません。

Curic Stretchは、グループやコンポーネントの階層（ネスト）構造を無視して「移動（Move）」のメカニズムを使い、ジオメトリを編集できるツールです。
頂点、エッジ、面、コンポーネントの選択オプションと、**事前選択（プレセレクト）**されたオブジェクトと連携する機能を組み合わせることで、ネイティブの移動ツールなら何百回も操作しなければならないような作業を、わずか数回のクリックで完了させることができます。 また、操作によって変更が加えられたオブジェクトを自動的に「固有（Make Unique）」のバージョンにするオプションも備わっています。

> *「これは、SketchUpが私のワークフローにおいて十分に強力なツールになり得ると、私に本気で感じさせてくれた最初のCuric拡張機能だと思います。」*

DIOやOffset/Intersectと比べても、非常にシンプルで予測しやすいツールです。

このプラグインには **3つのツール** と **5つのトグル（設定スイッチ）** があります。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/9/1/91be95792dabcbbf96e1760dce6a5e1c0bbd98a7.png" width="50%">

### 3つの異なるストレッチツール
* **Select Tool (選択ツール):** クリックするか、ドラッグでウィンドウを囲んでストレッチするエンティティを選択します。
* **Face Bounds Tool (面バウンズツール):** 面をクリックしてエンティティを選択します。 このツールには独特のクセが多々あり、単純なストレッチ以外では「ほぼ使い物にならない（borderline unusable）」レベルです。 詳細は後述します。
* **Box Bounds Tool (ボックスバウンズツール):** 正確な長方形と、事前に設定して調整可能な「深さ（奥行き）」に基づいてボックスを定義し、エンティティを選択します。 SelectとFace Boundsを組み合わせたようなものですが、完全に同じというわけではありません。 詳細は後述します。

これらのツールを使用すると、ストレッチされるグループ/コンポーネント、面、エッジ、頂点を含むオブジェクトが選択されます。 Stretchツールがアクティブな間は、画面上のオーバーレイに情報が表示されます。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/e/8/e8a7ed837fed4e4c2dc37b67fe2812c075698a96.png" width="30%">

---

## 5つの設定トグル（フィルター）
5つのトグルの設定状態によって、ストレッチツールの動作が変わります。

* **Make Unique? (固有にするか？):**
  * このトグルを**オフ**にしている状態で、ストレッチの影響を受ける「非固有のコンポーネント（コピーが存在するもの）」が選択セットに含まれていると、オーバーレイが**赤色**になり、それらに関する情報が警告表示されます。
  <img src="https://global.discourse-cdn.com/sketchup/original/3X/3/7/376fd3b66fc9c7f7ce3c041375a0892cccc0a067.png" width="50%">
  * このトグルを**オン**にすると、オーバーレイは青色になります。 オンにした状態でストレッチを行うと、新しい寸法を持ったコンポーネントの固有の定義（Make Unique）が自動的に生成されます。
* **Stretch Group / Component?:** オフにすると、グループとコンポーネントがストレッチの選択セットから除外（フィルター）されます。
* **Stretch Face?:** オフにすると、面が選択セットから除外されます。
* **Stretch Edge?:** オフにすると、エッジが選択セットから除外されます。
* **Stretch Vertex?:** オフにすると、頂点が選択セットから除外されます。

ありがたいことに、Curicの他の多くの拡張機能とは異なり、Stretchには隠されたコンテキストメニューや機能はあまりありません。 ツール使用中に右クリックすることで、選択フィルターのトグルを切り替えることができます。 ただし、謎の **「Purge?（パージする？）」** というトグルが存在しますが、これが何をするものなのか私には全くわかりません。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/3/a/3a3a8f425b7806ad27ddeef9fc374d51fd10b848.png" width="50%">

---

## SELECT TOOL (選択ツール)

このツールには主に2つの使い方があります。

### 1. 個別のオブジェクトをクリックする
Curicの2番目のデモ動画で示されている方法です。 最も基本的なユースケースは、エッジや面をクリックし、もう一度クリックしてストレッチ操作を開始することです。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/6/6/66cfd83a4d5bdecf4d14a422aafd8003a7e0b4da.gif" width="80%">

ストレッチ操作を開始する前に、**`CTRL`**キーと**`SHIFT`**キーを使って、それぞれ選択セットに面やエッジを**追加**したり**除外**したりできます。 これらはトグル（一度押し）ではなく、**長押し（ホールド）**する必要があります。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/f/c/fc29765b7a1f927aede6d81b04e0c1f1751c86a4.gif" width="80%">

### 2. ドラッグ選択 (Drag selection)
もう1つの使い方は、クリック＆ドラッグでウィンドウ選択を行うことです。
**【非常に重要】** ネイティブのSketchUp選択ツールとは異なり、Curic Stretchは**絶対に「交差選択（触れただけで選択）」にはなりません。** 左から右へドラッグしても、右から左へドラッグしても、ウィンドウ内に**「完全に含まれている」**エンティティのみが選択されます。 この選択方法は、3つのオプションの中で最も強力で柔軟です。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/b/e/be113a1bb9491b4d68bf84748056722fb3672ebc.gif" width="80%">
*(※Curic Stretchでは、ネイティブツールの推論（インファレンス）機能や、VCB（キーボードでの数値入力）を使ってストレッチの距離を決定できる点に注目してください。)*

### 事前選択 (Preselect)
Curic Stretchでは、事前選択を行うことでエンティティの選択をさらに絞り込むことができます。
まず、ネイティブの選択ツールを使用します。 その後、任意のCuric Stretchツールを選択すると、事前選択されたオブジェクトの周囲に**緑色の破線バウンダリ**が配置され、モデル内の「他のエンティティ」がストレッチ用に選択されるのを完全に除外します。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/c/b/cb932a363f43e1d226b0f87bbdd5f0677d3512af.gif" width="80%">

事前選択を `CTRL` や `SHIFT` の修飾キーと組み合わせることで、非常に具体的で強力なストレッチを行うことができます。

---

## FACE BOUNDS TOOL (面バウンズツール)

このツールの使い方を理解するのには少し時間がかかりました。 このツールがやろうとしているのは「面のクリックに基づいてストレッチ選択ボックスを生成すること」のようです。

面をクリックした後、ストレッチを行う前に **Bound Height（バウンドの高さ）** というパラメータを入力できます。 Bound Heightは、選択される面の前、後ろ、および周囲の範囲を決定します。
言い換えれば、Bound Heightが 4" に設定されていて、4" x 4" の面をクリックした場合、16" 幅 x 16" 高さ x 8" 奥行きのボリューム（空間）が選択されることになります。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/2/f/2f4b28e78424548758e307789836f4c71e3a0c2d.gif" width="80%">


### Face Boundsツールの「クセ」と選択ロジック
このツールにはいくつかクセがあります。
通常の `Select` ツールでのクリック＆ドラッグ選択では、「インスタンス全体を選択したか、それとも一部だけを選択したか」が判断されます。 インスタンス全体が選択された場合は、そのグループやコンポーネントを全体として「移動」させるだけです。 インスタンスの一部が選択された場合は、そのインスタンス内の面やエッジを「ストレッチ」します。

つまり、**通常の `Stretch Select` のロジック**は以下のようになります：
1. 事前選択がある場合、その一部であるオブジェクトのみを選択を許可する。
2. 左クリックされた面やエッジを選択する（複数の場合はCTRLを使用）。
3. ウィンドウ選択の場合、ウィンドウに**完全に含まれる**インスタンスを追加する。 選択されたインスタンスの内容（ネストされたインスタンスを含む）は無視する。 これらはストレッチによって「移動」されるだけで、変更はされない。
4. ウィンドウ選択の場合、ウィンドウに**完全に含まれる**面を追加する。 これらの面は、単独のジオメトリであっても、完全には含まれていないインスタンスの一部であってもよい。 これはインスタンスを「変更（ストレッチ）」する。
5. ウィンドウ選択の場合、ウィンドウに**完全に含まれる**エッジを追加する。 これらはインスタンスを「変更（ストレッチ）」する。
6. エッジが部分的にしか選択されていない場合、そのエッジの「頂点」をストレッチする（ネイティブの移動ツールと同じ）。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/d/e/de6fae8c97ba00bbaf7ded3b0862732e8631d5ff.gif" width="80%">
*(※複雑なオブジェクトに対するStretch Select。61個の面と17個のインスタンスが選択されていることに注目。)*

しかし、このストレッチ操作を `Face Bounds` で試みると、**予測不能な結果**をもたらします。 Bound Heightが 8" の場合、板の端の面をすべて掴み、カウンタートップと持ち送り（コーベル）を包み込むだろうと予想しますが、そうはなりません。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/3/0/305367642e715c97938b328d924839d3a2bd7aca.gif" width="80%">
*(※複雑なオブジェクトに対するFace Bounds。10個の面と8個のインスタンスしか選択されていないことに注目。)*

**`Face Bounds` の選択ロジック**は大きく異なります：
1. 選択した面と、その面が属するインスタンスの内容のうち、Bounds（Bound Heightによって決定される範囲）内にあるものをすべて選択する。 それらのエンティティは、インスタンス内でストレッチまたは移動される。**これが重要です。**
2. それらのBoundsに**完全に含まれる**インスタンスを選択する。 それらのエンティティは「移動」され、ストレッチはされない。

要するに、`Select` ツールが「最もシンプルな選択セットを見つけ出すためにトップダウンで動作」し、部分的に選択されたインスタンスのみを変更するのに対し、`Face Bounds` ツールはその逆を行います。 クリックされた面の「最下層のレベル」にある面やエッジを選択するところからボトムアップで動作し、その上のレベルにある完全に含まれたオブジェクトを掴みます。 

また、インスタンスを**「二重選択（ダブルセレクト）」**してしまうこともあります。 私の例では、カウンタートップの「生のジオメトリ」を12インチ上に移動させ（原点からずらし）、次にカウンタートップの「コンポーネント自体」をさらに12インチ移動させ、さらに枠壁の上枠と持ち送り（コーベル）も12インチ上に移動させました。 カウンタートップのインスタンスの外側にある面を選択する能力はないため、板をストレッチすることはできなかったのです。

Curicがこの動作を意図して設計したと仮定すれば、`Face Bounds` ツールはかなり特定のユースケースに向いています。 **「選択したオブジェクトを完全に包み込みたくない」**場合に使うものです（完全に包み込むと二重移動が発生するため）。 これは、そのコンポーネントの生のジオメトリをストレッチし、関連するオブジェクトを一緒に移動させることを目的としています。 最も分かりやすい例は、他の壁と同じインスタンスの一部である「壁」を移動させることです。 この例はデモ動画でも示されています。

もう少し色々試してみますが、用途が非常にニッチに見えることと、明らかなバグがいくつかあることから、私は `Face Bounds` ツールは**「ほぼ使い物にならない（borderline unusable）」**と考えています。

---

## BOX BOUNDS TOOL (ボックスバウンズツール)

`Box Bounds` ツールは、正確な長方形の領域を選択し、そのArea（面積）とBound Height（高さ）から作成されたボックス内のすべてのエンティティを選択できます。 `Face Bounds` ツールとは異なり、こちらは通常の `Stretch Select` と同様のロジックに従っているようです。

<img src="https://global.discourse-cdn.com/sketchup/original/3X/b/e/be54d38810751b48e9dad7e2bd19802579f1a776.gif" width="80%">
*(※複雑なオブジェクトに対するBox Bounds。以前のStretch Selectと同じく、61個の面と17個のインスタンスが選択されていることに注目。)*

`Face Bounds` ツールがBound Heightを使用して面の周囲全方向のオフセットを設定したのに対し、`Box Bounds` はその長方形の厳密な選択境界を作成し、面の前と後ろだけをオフセットします。

**`TAB`**キーを使用すると、Box Boundsの回転させた長方形（Rotated Rectangle）を切り替えることができます。 TutorialsUpの動画では、これを使ってひし形の窓開口部を移動させるデモが行われています。

Box Boundsについては大体こんなところです。 これは、`Select` と全く同じロジックに従う「外科手術的（精密）」なバージョンのSelectツールであるように見えます。

おそらく多くの人は、時間の 95% を `Select` に、4% を `Box Bounds` に、1% を `Face Bounds` に費やすことになると思います。 このツールには、特にクレイジーなイースターエッグ（隠し機能）は存在しません。 未だに「Purge ?」トグルが何をするものなのかは分かりません。

---

## VCB（数値入力）に関する注意点

* **選択中はVCB入力は無効です。**
* **ストレッチ中**は入力が許可されますが、**ストレッチ後**は許可されません。 言い換えれば、48インチストレッチした後に、事後的に 36インチ と打ち直すことはできません。 ストレッチ操作が完了すると、いかなる入力も受け付けなくなります。
* 少数（デシマル）の入力のみ許可され、分数（フラクション）は許可されません。
* フィートとインチの入力は許可されています。
* 逆方向へのストレッチのために、マイナスの数値を入力することも可能です。

---

## その他の注意事項

* `CTRL` と `SHIFT` の修飾キーは、通常の `Stretch Select` ツールで最も役立ちます。 複数の Face Bounds や Box Bounds を選択することは不可能です。 Face BoundsにはCTRL/SHIFTオプションが関連付けられておらず、Box Boundsには個々の面やエッジをクリックして選択を微調整するオプションしかありません。
* Bound Height（バウンドの高さ）は最後に入力した値を記憶し、SketchUpのセッション間で保持されるようです。
* **Make Unique** がオンになっている場合、オブジェクトが選択された瞬間に固有の定義が作成されます。 これは、最終的に同じサイズになる場合であっても、複数の固有コンポーネントを作成してしまうことを意味します。 これにより、余分で冗長な定義が作られてしまいます。 モデルをクリーンに保つためには、これらの定義を削除し、共通のコンポーネントに置き換えることをお勧めします。 このようなケースでは Make Unique をオフにしておき、ストレッチ後にオブジェクトを修正する方が良いかもしれません。
* 同様に、Curic Stretchは「モデル内に存在するそのコンポーネントのすべてのインスタンスを変更している」ということを理解できるほど賢くありません。 言い換えれば、モデル内に同じコンポーネントのインスタンスが2つあり、両方をストレッチするような選択をした場合、システムはそれらを自動的に互いに「固有（バラバラ）」にしてしまいます。
* Stretch Face/Edge/Vertex をオフにした状態のCuric Stretchは、Move（移動）ツールの代替として使用するのに適している場合があります。 DIOのように機能する「Curic Move」のような拡張機能は実際には存在しません。 通常、トップレベルからオブジェクトを移動させることはできませんが、Curic Stretchを使えばそれが可能になります。

## バグ (Bugs)

* `Face Bounds` ツールには、**「何も選択されないことがある」**というバグがあるようです。 色々実験しましたが、原因は分かりませんでした。 深くネストされているオブジェクトや、インスタンスが多数あるオブジェクトを嫌うようです。
* **Make Unique トグルは、実行中の操作には適用されません。** 設定を変更した後、それを反映させるには一度ツールを終了し、新しい操作を開始する必要があります。 変更が反映されていない場合、他のインスタンスを変更していることを示すためにオーバーレイが赤色で表示されます。

Curic Stretchは、SketchUp 2024においてかなり安定しています。 大規模なモデルでかなり複雑なストレッチを行いましたが、問題はありませんでした。 トップレベルから作業していても、ダブルクリックしてネストされたモデルに何度か潜り込んで作業していても気になりません。 `Box Bounds` を使用中に一度だけバグスプラット（クラッシュ）が発生しましたが、再現できなかったため、一度きりの現象だったようです。
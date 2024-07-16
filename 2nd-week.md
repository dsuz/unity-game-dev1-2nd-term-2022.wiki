# 今回のテーマ

今回のテーマは「アニメーション」です。

## プロジェクトの準備

- 前回のプロジェクトがない人
  1. 新しいプロジェクトを作る
     - 想定している Unity のバージョンは 2019.3
     - プロジェクトテンプレートは 2D
     - プロジェクトの名前は適切につけること
       - New Unity Project は絶対に避けること
       - ゲーム開発Ⅰの第２ターム、2D シューティングであることがわかるプロジェクト名にすること
  2. 以下のアセットをインポートする
     - [2D Sprites pack](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/2D%20Sprites%20pack.unitypackage)
     - [2nd_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/2nd_week_assets.unitypackage)
- 前回のプロジェクトがある人
  - [2nd_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/2nd_week_assets.unitypackage) をインポートする

## 完成系を確認する

- SampleShooting シーンを開いて実行する
- このシーンのポイントは以下の通りです
  - 左クリックで弾を発射した時、自機がアニメーションする（わかりづらいかもしれない）
  - 敵の色が変わりながら降りてくる
  - 敵の大きさが変化している

# アニメーションとは何か

Unity の「アニメーション」とは、コンポーネントの設定を実行中に変化させることができる機能である。

例えば、複数の Sprite アセットをまとめてシーンにドラッグ＆ドロップするとアニメーションするが、それは「Sprite Renderer コンポーネントにアサインされた Sprite アセットを次々に切り替える」ということをしている。

表示する Sprite のみならず、「コンポーネントの設定」を変化させることができるため、工夫次第で様々なアニメーションをさせることができる。先の例では Transform - Scale と、Sprite Renderer の Color を変化させている。

# （もう一度）敵を作る

以下の作業は **SampleShooting シーンではやらない**こと。自分で新しいシーンを作り、名前を付けてそこで作業すること。

1. RetroSpaceShip 内にあるスプライト Spaceship_4 ~ Spaceship_7 をまとめて選び、シーンにドラッグ＆ドロップする
2. **Create New Animation ダイアログ**が開くので EnemyDefault という名前をつけて保存する
3. /Assets/Sprites/ に **Spaceship_4** という Animator Controller アセットと、今保存した **EnemyDefault** という Animation アセットがあるので、これらを **/Assets/Animation フォルダの下に移動する**
4. **Spaceship_4** という Animator Controller アセットは **"Enemy" に名前を変更しておく**
5. シーンを実行して敵がアニメーションすることを確認する

# 仕組みを知る

まず、アニメーションさせるためには以下が関係してくる。

1. Animator コンポーネント
   - アニメーションさせるために必要なコンポーネントである
   - Animator Controller アセットをアサインする
   - Animator Controller の State を遷移させる命令を持っている
2. Animator Controller アセット
   - Animator コンポーネントにアサインされるアセットである
   - State を持ち、State 間を遷移する
   - State には Motion (Animation Clip アセット) を割り当てる
   - どの State の時にどの Motion（アニメーション）を再生するかを設定するためのアセットである
3. Animation Clip アセット
   - どのオブジェクトの、どのコンポーネントのどのプロパティをどのように変化させるかという情報が入っている
   - 対象のオブジェクト、コンポーネントは Animator コンポーネントがアタッチされたオブジェクトの子オブジェクト及びそれらにアタッチされているコンポーネントである
   - ビデオ編集ソフトなどのようにキーフレームに対して値を設定し、カーブで制御することができる

# 使い方

1. Animator コンポーネントがアタッチされたオブジェクトを選択した状態で Animator ウインドウと Animation ウインドウを開く
   - この状態でシーンを実行すると、Animator ウインドウではどの State を再生中なのか見ることができる
   - 実行していない時は、Scene ビューでアニメーションのプレビューを見ることができる
2. Animator ウインドウでは State（状態）と Transition（遷移）を指定できる
3. Animation ウインドウでは「アニメーションの録画」ができる
   - 録画ボタンを押してフレームを選択し、コンポーネントの設定を変化させるとそれをアニメーションとして記録することができる

**注意**

Transform - Position をアニメーションさせたい場合は注意が必要です。絶対座標を使うのか、相対座標を使うのかで設定が変わります。相対座標でアニメーションさせたい時は、Root Motion を理解する必要があります。

- [【Unity】Animationコンポーネントで相対的にアニメーションさせる](https://kazupon.org/unity-animation-rel/)
- [【Unity】Unity 2018.3以降のAnimationで相対的な座標を扱う方法](https://www.hanachiru-blog.com/entry/2019/05/17/231946)

# 必要な関数

Animator コンポーネントの関数 Play() を呼ぶことにより、Animator Controller の State を切り替えることができる。

Play() 関数の引数に State の名前を文字列で渡すと、その State をアクティブにすることができる。

Animator.Play() は [SpaceShipController のこの場所](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/blob/166d595134d26082d4b12356076bca4da1ead6b2/Assets/Scripts/SpaceShipController.cs#L57)で呼んでいる。

# 課題

以下のようなアニメーションを追加せよ。ただし次回にはスクリプトが上書きされることを考慮すること。

1. 敵が自機に衝突した時、自機を数秒間半透明にするようにアニメーションさせよ
2. 上から隕石が落ちてきて、撃つと一瞬（0.2~0.5秒間）隕石が赤くなるようにアニメーションさせよ

# まとめ

アニメーションを使うと、コンポーネントの設定を変化させて記録し、それを再生することができる

# 参考資料

- [Unity初心者のためのアニメーションの基礎の基礎](https://qiita.com/yamachan360/items/38b76a67ee0faef7e6b0)
- [簡単に作成できる！Unityでアニメーションを作る方法【初心者向け】](https://techacademy.jp/magazine/9284)
- [【Unity 入門】アニメーションを覚える](https://styly.cc/ja/tips/unity-animation-introduction/)
- [【Unity入門】AnimatorControllerの使い方を解説](https://styly.cc/ja/tips/animator_controller/)
- [Animation ウインドウの利用法](https://docs.unity3d.com/ja/2019.4/Manual/animeditor-UsingAnimationEditor.html)
- [Animator ウィンドウ](https://docs.unity3d.com/ja/2019.4/Manual/AnimatorWindow.html)
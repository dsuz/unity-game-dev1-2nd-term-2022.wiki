# 今回のテーマ

今回のテーマは「シューティングゲームの基本機能を作る」です。

## プロジェクトの準備

1. 新しいプロジェクトを作ります
   - 想定している Unity のバージョンは 2019.3 です
   - プロジェクトテンプレートは 2D を選びます
   - プロジェクト名は「ゲーム開発Ⅰの第２タームで、2D シューティングゲームのプロジェクトである」ことがわかる名前を付けること
2. アセットをインポートする
   1. [2D Sprites pack](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/2D%20Sprites%20pack.unitypackage)
   2. [1st_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/1st_week_assets.unitypackage)
3. 完成形を確認する
   - SampleShooting シーンを開いて実行する
   - 今回はこのシーンまでを作ります
   - このシーンのポイントは以下の通りです
     - 左クリックで弾を発射する
     - 弾が敵に当たると敵と弾が消える
     - 弾や敵が画面外に出ると消える
     - 弾の連射に制限がある（一画面に３発）
     - 敵が生成される

# プレイヤーを作る

新しいシーンを作り、そこで作業します。新しいシーンを作ったらまず保存して名前をつけましょう。

1. RetroSpaceShip 内にあるスプライト **Spaceship_0 ~ Spaceship_3** をまとめて選び、シーンにドラッグ＆ドロップする
2. **Create New Animation ダイアログ**が開くので PlayerDefault という名前をつけて保存する
3. /Assets/Sprites/ に **Spaceship_0** という Animator Controller アセットと、今保存した **Player** という Animation アセットがあるので、これらを **/Assets/Animation フォルダの下に移動する**
4. **Spaceship_0** という Animator Controller アセットは **"Player" に名前を変更しておく**
5. シーンを実行してプレイヤーがアニメーションすることを確認する
6. Sprite アセットを**まとめて**シーンにドラッグ＆ドロップすることで、Animation, Animator Controller アセットが作られ、Animator コンポーネントがアタッチされてアニメーションするようになる
   - これは自動的に行われるので仕組みを知る必要があるが、アニメーションについては話題として大きすぎるので次回（以降）に扱う
7. シーン上に配置されている Spaceship_0 オブジェクトは名前を Player に変えておく
8. Player オブジェクトに SpaceShipController コンポーネントをアタッチする
   - Rigidbody2D コンポーネントも追加されるので、Gravity Scale を 0 にする
9. シーンを実行して、WASD でプレイヤーが動かせることを確認する

## SpaceShipController コンポーネント（その１）

現時点でのこのスクリプトのポイントは以下の通り。

1. **RequireComponent 属性**を使うことで、指定したコンポーネントのアタッチを強制している
2. メンバ変数を public にする代わりに **SerializeField 属性**を与えることで、Inspector から値を設定可能にしている

現時点で使われていない部分で初出の表現があるが、これらは後程説明する。

# 弾を作る

以下のようにして、「２発の弾が平行して飛ぶ」ような弾を作る。

1. RetroBullet の下にある Bullet_0 をシーンにドラッグ＆ドロップする
   - 後の作業の都合上、原点付近に置くとよい
2. Bullet_0 を duplicate して横に並べる
   - Player の銃口に合わせて並べる
3. 空のオブジェクトを作って PlayerBullet と名前をつけ、２つの Bullet_0 をその子オブジェクトにする
   - 弾を２発ずつ撃つためにこのようなことをしている
   - ![](https://user-images.githubusercontent.com/4126881/88693562-6752a800-d13a-11ea-8d7e-8de2303e6672.png)
4. PlayerBullet オブジェクトに PlayerBulletController コンポーネントをアタッチする
   - Rigidbody2D コンポーネントもアタッチされるので、Gravity Scale を 0 にする
5. シーンを実行して、弾が飛んでいくことを確認する
6. PlayerBullet オブジェクトを Prefab 化し、PlayerBulletPrefab と名前を変える
7. シーンを実行して、PlayerBulletPrefab をシーンにドラッグ＆ドロップして、飛んでいくことを確認する
   - 以下のような動きになる
   - ![](https://user-images.githubusercontent.com/4126881/88694385-6f5f1780-d13b-11ea-8ccc-79a1fb65da39.gif)

## PlayerBulletController コンポーネント

ポイントは特にない。Start() で速度を設定しているため、等速直線運動をする。

# 弾を発射する

プレイヤーから弾を発射する。

1. 以下のようにして、弾を発射する場所 (muzzle) を設定する

   1. Player の子オブジェクトとして空のオブジェクトを作り、Muzzle と名前を付ける
   2. 以下のように、「弾を発射したい場所」に Muzzle が来るようにする
   3. ![](https://user-images.githubusercontent.com/4126881/88695271-9e29bd80-d13c-11ea-8457-97a3db459369.png)

2. Player オブジェクトの SpaceShipController コンポーネントに以下の設定をする

   - Bullet Prefab に PlayerBulletPrefab をアサインする
   - Muzzle に Muzzle オブジェクトをアサインする
   - 以下のようになる

   - ![](https://user-images.githubusercontent.com/4126881/88695476-ef39b180-d13c-11ea-8a3a-afc7932d57e2.png)

3. シーンを実行して左クリックを連打して、弾が発射されることを確認する

## SpaceShipController コンポーネント（その２）

現時点でこのスクリプトのポイントは以下の通り。

1. **Instantiate() 関数**という新たな関数が登場している
   - この関数は、プレハブ（またはシーン上にある GameObject）をシーンに生成する
   - 場所や角度を指定して生成することができる
   - 弾のプレハブを生成する場所は Muzzle の位置である
2. 生成した弾をプレイヤーの子オブジェクトにしている
   1. Transform.SetParent() を使ってそれをしている
   2. 「オブジェクトの親子関係」は GameObject ではなく、Transform の役割であることを覚えておきましょう

# 画面外に出た弾を消す

現時点では発射した弾は残り続ける。この状態のままにしておくとオブジェクトが増えすぎてメモリや CPU などを圧迫するし、「画面内の弾は３発まで」といったよくある制限を加えることもできない。そのため、画面外に出た弾を消す処理を追加する。

1. 以下のようにして画面解像度を固定する
   - ![](https://user-images.githubusercontent.com/4126881/88699344-2f4f6300-d142-11ea-8624-6cd25a81f25d.gif)
2. 空オブジェクトを原点に作り、以下のように設定する
   - 名前を "Gamezone" に変える
   - **タグ "Finish"** を設定する
     - このタグは最初からある
   - BoxCollider2D コンポーネントをアタッチして、トリガーに設定する
   - 画面全体を覆うように BoxCollider2D の Size を調整する
     - 以下のようになる
     - ![](https://user-images.githubusercontent.com/4126881/88699822-c9afa680-d142-11ea-99a8-a6147ea964e6.png)
     - 画面解像度を固定しておかないと（Free Aspect のままだと）、この設定範囲が画面の大きさによって変わってしまう
3. PlayerBulletPrefab に以下の設定を追加する
   1. BoxCollider2D コンポーネントをアタッチし、トリガーモードにする
      - 基本的にシューティングでは「衝突判定」ではなく「接触判定」をしたいため、トリガーにする
   2. BoxCollider2D コンポーネントの Size を調整する
   3. DestructionController コンポーネントをアタッチする
4. シーンを実行して、**画面外に出た弾が消える**ことを確認する

## DestructionController コンポーネント

OnTriggerExit2D という関数を使っている。この関数は「トリガーに接触した状態から離れた時」に呼ばれる。ここで接触していた相手の tag が "Finish" だったら自分自身を破棄 (destroy) している。

このコンポーネントは**画面外に出たら消したい**オブジェクト全てに使える。

# 画面内の弾数制限を加える

Player オブジェクトの SpaceShipController コンポーネント、Bullet Limit の設定を 0 以外の値（例: 2）に変え、一画面の弾数が制限されていることを確認する。

## SpaceShipController コンポーネント（その３）

現時点でこのスクリプトのポイントは以下の通り。

1. メンバ変数に **Range 属性**を与えることで、Inspector から設定できる値を制限している
2. 弾を発射する時、既に発射した弾オブジェクトの数を数えて、弾数制限に達している場合は弾を発射しないように制限している
   - 弾を Player の子オブジェクトにしたのは、この時の検索を少しでも軽くしたいためと、弾のオブジェクトが Hierarchy 上に表示されないようにするためである

# 敵を作る

Player を作った時と同じ要領で以下のように敵を作る。

1. RetroSpaceShip 内にあるスプライト Spaceship_4 ~ Spaceship_7 をまとめて選び、シーンにドラッグ＆ドロップする
2. **Create New Animation ダイアログ**が開くので EnemyDefault という名前をつけて保存する
3. /Assets/Sprites/ に **Spaceship_4** という Animator Controller アセットと、今保存した **EnemyDefault** という Animation アセットがあるので、これらを **/Assets/Animation フォルダの下に移動する**
4. **Spaceship_4** という Animator Controller アセットは **"Enemy" に名前を変更しておく**
5. シーンを実行して敵がアニメーションすることを確認する
6. Spaceship_4 オブジェクトの名前を Enemy に変え、以下の設定をする
   - BoxCollider2D コンポーネントを追加し、**トリガー**に設定する
   - BoxCollider2D コンポーネントの Size を調整する
   - EnemyController コンポーネントを追加する
7. シーンを実行して敵を撃ち、消えることを確認する

## EnemyController コンポーネント

ポイントは特にない。弾が当たったら弾と自分を破棄している。

# 敵を動かす

1. Enemy オブジェクトを以下のように編集する
   1. MoveObjectWaveDown コンポーネントを追加する
   2. DestructionController コンポーネントを追加する
   3. Rigidbody2D コンポーネントを追加して、**Gravity Scale を 0 にする**
      - Rigidbody2D がないと画面外に移動しても消えない
2. シーンを実行して、敵が動いて画面外に移動すると消えることを確認する

## MoveObjectWaveDown コンポーネント

ポイントは特にない。三角関数を使って左右に往復しながら下に移動している。

# 敵を生成する

1. Enemy オブジェクトをプレハブ化し、EnemyPrefab と名前を付ける
2. 空オブジェクトを作って以下のように設定する
   1. 名前を EnemyGenerator に変える
   2. Position を画面中央上部の画面外に移動する
      - (0, 5, 0) くらい
   3. EnemyGenerator コンポーネントを追加して Enemy Prefab に EnemyPrefab をアサインする

## EnemyGenerator コンポーネント

ポイントは以下の通り。

1. 数秒おきに何かをする、という処理をしている。このパターンは頻出なので、使えるようになっておくこと。
2. Instantiate() 関数を使って敵を生成している

# 余計なオブジェクトを消す

シーンから PlayerBullet, Enemy オブジェクトを消す。これらは Prefab を作るためなので、もう必要ない。

# 課題（10点）

以下のような機能を追加せよ。ただし次回にはスクリプトが上書きされることを考慮すること。

1. マウスの右ボタンを押しっぱなしにしている間、弾を連射するように処理を追加せよ（4点）
2. [効果音の素材（アセット）を作り](https://sfbgames.itch.io/chiptone)、以下ようなタイミングで鳴らすように処理を追加せよ（2点）
   - 弾を発射する時
   - 弾が敵に当たった時
3. 現状ではプレイヤーは画面外まで移動できてしまう。これをどうしたら防げるか考え、そのように修正せよ。（3点）
4. BGM の素材（アセット）を探し、実行中に再生するように設定せよ（1点）

# まとめ

1. 属性を設定することで、編集時に以下のようなことができる
   1. RequireComponent - コンポーネントの追加を強制できる
   2. SerializeField - Inspector で値を設定できる
   3. Range - Inspector で値を設定する時に、範囲を制限できる
2. Instantiate() 関数を使うとオブジェクトを生成できる

# 参考資料

- Instantiate
  - スラスラ読める Unity C#ふりがなプログラミング: Chapter 4 - 07
  - Unity の教科書: 5-7-5, 8-6-2, 8-6-5

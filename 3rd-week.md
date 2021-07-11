# 今回のテーマ

今回のテーマは以下になります。
- レイヤーを使った当たり判定の制御
- 爆発エフェクト（やられパターン）の生成
- 背景のスクロール
- 敵が（プレイヤーの方向に飛ぶ）弾を発射する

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
     - [Sound FX](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/SFX.unitypackage)
     - [3rd_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/3rd_week_assets.unitypackage)
- 前回のプロジェクトがある人
  - 以下のアセットをインポートする
    - [Sound FX](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/SFX.unitypackage)
    - [3rd_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/3rd_week_assets.unitypackage)

## 完成形を確認する

- SampleShooting シーンを開いて実行する
- このシーンのポイントは以下の通りです
  - 背景がスクロールする
  - 敵が弾を発射してくる
  - 敵を撃つと爆発エフェクトが出る
  - プレイヤーが画面外に移動できなくなっている

# レイヤーとは何か

レイヤーとは「オブジェクトが所属する層」であり、オブジェクトを分類するために使います。タグと似ていますが、主に当たり判定（Raycast の LayerMask を含む）やライト（3D で使う）を選択的に働かせるために使います。

当たり判定での使い途としては、「このレイヤーとこのレイヤーのオブジェクトは衝突しない」といった設定を Project Settings の Physics 2D から設定できます。（3D の場合は Physics）

レイヤーが何なのかという説明は次の項目「プレイヤーの動きを制限する」の手順を踏んでからもう一度読むとよいでしょう。

名前が似ていますが、Sprite の Sorting Layer とは違うので、混同しないようにしてください。

## 参照

- [レイヤー (Unity マニュアル)](https://docs.unity3d.com/ja/2019.4/Manual/Layers.html)

# プレイヤーの動きを制限する

以降の操作は **SampleShooting シーンではやらない**こと。自分で作ったシーンに対して行うこと。自分で作ったシーンがない場合は SceneForClass シーンに対して作業すること。

1. プレイヤーの当たり判定を設定する
   - Player オブジェクトに Circle Collider 2D をアタッチする
   - Player オブジェクトの Layer を Player に設定する
     - Layer を設定する場所は、Inspector 上の Tag を設定する所の右側にある
     - ![](https://user-images.githubusercontent.com/4126881/91189984-08c71c80-e72e-11ea-9859-54651084eb84.png)
     - Layer がない場合は新たに作る
2. プレイヤーの動きを制限する壁を作る
   1. 新しい空の GameObject を作り、原点に置く
   2. 名前を PlayerBlocker にする
   3. 以下のようにカメラでの撮影範囲を囲むように Box Collider 2D を 4つ追加する
      - ![](https://user-images.githubusercontent.com/4126881/91190546-a7ec1400-e72e-11ea-8252-d9bd98612a6f.png)
   4. オブジェクトの Layer を PlayerBlocker に設定する
3. これで一度実行し、Player が画面の外に出ないことを確認する
   1. Player が回転してしまうので、Player の Rigidbody2D コンポーネント - Freeze Rotation をチェックする
4. レイヤーマトリックスを設定する
   1. Edit メニュー > Project Settings... > Physics 2D の一番下に Layer Collision Matrix という項目があるので、以下のように設定を変えて試してみる
      - Player と PlayerBlocker が交わる箇所のチェックを外して、Player が画面外に出てしまうことを確認する
      - ここでの正しい設定は、「PlayerBlocker は Player としか衝突しない」なので、以下のように設定する
      - ![](https://user-images.githubusercontent.com/4126881/91191258-83dd0280-e72f-11ea-9481-3111d952ba32.png)

最後にもう一度前に戻って「レイヤーとは何か」を復習すること。

# 爆発エフェクトを作る

1. オブジェクト/Animator Controller/AnimationClip を作る
   1. /Sprites/RetroExplosion の下にあるスプライトを11個全てまとめて選択し、Scene ビューにドラッグ＆ドロップする
   2. Animation を保存するダイアログが表示されるので ExplosionDefault という名前を付ける
   3. /Sprites フォルダの下に作られた Explosion_0（Animator Controller アセット）と ExplosionDefault（AnimationClip アセット）を /Animation フォルダの下に移動する
   4. Explosion_0 アセットの名前を Explosion に変える
   5. この状態で実行し、「爆発のアニメーションが再生される」ことを確認する
2. オブジェクトを設定する
   1. Explosion_0 オブジェクトに AudioSource コンポーネントをアタッチして、AudioClip に explosion_01 をアサインする
   2. Explosion_0 オブジェクトに ExplosionEffectController コンポーネントをアタッチする
   3. この状態で実行し、「爆発のアニメーションが再生され、爆発音が鳴り、オブジェクトが消える」ことを確認する
3. プレハブを作る
   1. Explosion_0 オブジェクトから ExplosionPrefab プレハブを作る
   2. シーンを実行して Project ウィンドウから ExplosionPrefab をシーンにドラッグ＆ドロップしてプレハブの動作を確認する
   3. 爆発が表示される時間を変えたい時は、ExplosionEffectController コンポーネントの Lifetime を調節する
4. Enemy にプレハブを設定する
   1. EnemyPrefab の EnemyController コンポーネント - Explosion Prefab に、いま作った ExplosionPrefab をアサインする
   2. シーンを実行して敵を撃ち、弾が当たると爆発エフェクトが生成されて消えることを確認する
5. シーン上にある Explosion_0 オブジェクトは不要なので削除する

ExplosionEffectController コンポーネントに「一定時間後にオブジェクトを消す処理」が実装されている。EnemyController コンポーネントに「爆発エフェクトを生成して消える処理」が実装されている。

このやり方は、敵やプレイヤーのやられたときにアニメーションさせる時に汎用的に使える。つまり、操作したり動いたりする敵が「やられる」時に、やられる演出を生成して自分自身は消える、という作り方は頻繁に使われるパターンである。

# 敵に弾を発射させる

1. 弾のオブジェクトを作る
   1. /Sprites/RetroBullet/Bullet_1 スプライトをシーンにドラッグ＆ドロップする
   2. Bullet_1 オブジェクトに Enemy Bullet Controller コンポーネントをアタッチする
   3. Bullet_1 オブジェクトの Rigidbody2D コンポーネント - Gravity Scale を 1 → 0 に変える
   4. Player オブジェクトの Tag を "Player" に設定する
   5. シーンを実行して、弾がプレイヤーの方に飛んでくることを確認する
2. プレハブを作る
   1. Bullet_1 オブジェクトから EnemyBulletPrefab プレハブを作る
   2. シーンを実行して EnemyBulletPrefab プレハブをシーンにドラッグ＆ドロップして、弾がプレイヤーの方に飛んでくることを確認する
   3. 弾の速さを変えたい時は、EnemyBulletController コンポーネントの Speed を調節する
3. Enemy にプレハブを設定する
   1. EnemyPrefab の EnemyController コンポーネント - Enemy Bullet Prefab に、いま作った EnemyBulletPrefab をアサインする
   2. シーンを実行して敵が弾を発射してくることを確認する
   3. 敵が弾を発射してくる間隔を変えたい時は、EnemyController コンポーネントの Fire Interval を調整する
4. シーン上にある Bullet_1 オブジェクトは不要なので削除する

EnemyBulletController コンポーネントに「出現したタイミングでプレイヤーの方に飛ぶ処理」が実装されている。EnemyController コンポーネントに「一定間隔で弾を発射する処理」が実装されている。

敵の弾を作る際にプレハブ化してシーンを実行し、プレハブをシーンにドラッグ＆ドロップしてプレハブ単独での動作確認をする方法は、プレイヤーの弾や爆発エフェクトを作る時にも使った。この方法は「実行中にプレハブからオブジェクトを生成する」時に頻繁に使われるパターンである。

「数秒おきに何を実行する」ために Time.deltaTime を積算してタイマーとして使うパターンは EnemyGenerator でも使われているが、頻出のパターンである。

# 背景をスクロールさせる

1. /Sprites/SpaceBackground アセットをシーンにドラッグ＆ドロップしてスプライトを表示させる
   - Sprite Renderer コンポーネントの Order in Layer を -1 にして後ろに表示させる
2. 空のオブジェクトを作り、BackgroundManager という名前を付ける
   1. BackgroundManager オブジェクトに Background Controller コンポーネントをアタッチする
   2. BackgroundManager オブジェクトの Background Controller コンポーネント - Background Sprite に SpaceBackground をアサインする
3. シーンを実行して背景がスクロールすることを確認する
   1. スクロール速度を変えたい時は、Background Controller コンポーネントの Scroll Speed Y を調整する

BackgroundController コンポーネントにスクロール処理が実装されている。星空の画像は GIMP を使って作っている。作り方は [gimp 星空で検索する](https://www.google.com/search?q=gimp+%E6%98%9F%E7%A9%BA)と見つかる。

## 課題

BackgroundController コンポーネントのコードは重複が多い。関数を作って効率化（重複の排除）を試みよ。
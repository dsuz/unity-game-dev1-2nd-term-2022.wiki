# 今回のテーマ

今回のテーマは以下になります。
- 敵の行動パターンを増やす
- ボスを作る
- 敵が編隊 (formation) を組んでウェーブとして出現した後、ボスが登場する
- プレイヤーが敵や敵の撃つ弾に当たったらやられる
- プレイヤーに無敵モードをつける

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
     - [4th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/4th_week_assets.unitypackage)
- 前回のプロジェクトがある人
  - 以下のアセットをインポートする
    - [4th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/4th_week_assets.unitypackage)

## 完成形を確認する

- SampleShooting シーンを開いて実行する
- このシーンのポイントは以下の通りです
  - 敵の行動パターンが増えている
  - 敵が編隊を組んで何度か出現し、次は異なる動きをする敵が出現する
  - ある程度敵が出現すると、ボスが登場する
    - ボスを倒したらそれ以上は何も起きない
  - プレイヤーが敵や敵の撃つ弾に当たると爆発して消える
    - プレイヤーが消えた後はそれ以上何も起きない
  - Player オブジェクトの SpaceShipController コンポーネントに God Mode というプロパティがあり、これにチェックを入れると、敵や敵が撃つ弾に当たってもやられない（当たった時は Console にログが出る）

# 敵の行動パターンを増やす

以降の操作は **SampleShooting シーンではやらない**こと。自分で作ったシーンに対して行うこと。自分で作ったシーンがない場合は SceneForClass シーンに対して作業すること。

1. EnemyPrefab をシーンに出して、MoveObjectWaveDown コンポーネントを削除して MoveObjectStraight コンポーネントをアタッチする
2. Prefab Variant としてプレハブ化し、EnemyStraightDownPrefab という名前にする
3. 同様に MoveObjectCurveToPlayer コンポーネントをアタッチした EnemyCurveToPlayerPrefab を Prefab Variant として作る
4. EnemyPrefab の名前を EnemyWaveDownPrefab にする
5. EnemyWaveDownPrefab の EnemyController コンポーネントには EnemyBulletPrefab, ExplosionPrefab がアサインされていないので適当にアサインする
6. 動作確認・パラメータの調整には EnemyGenerator を使うとよい

# ボスを作る

1. WeightSprite スプライトアセットをシーンにドラッグ＆ドロップする
2. EnemyController コンポーネントをアタッチする
3. 子オブジェクトにいくつか Muzzle となるオブジェクトを作り、EnemyController の Muzzles にアサインする
4. EnemyController コンポーネントの Life, EnemyBulletPrefab などを適当にアサインする
   - ExplosionPrefab は次に爆発エフェクトプレハブを作り、それをアサインする
5. BoxCollider2D コンポーネントをアタッチし、Trigger にして Offset, Size を適当に設定する
   - ![](https://user-images.githubusercontent.com/4126881/92154023-1f712000-ee60-11ea-84c2-f498c64a016e.png)
6. MoveObjectToPoint コンポーネントをアタッチし、各プロパティを適当に設定する

# ボス用の爆発エフェクトプレハブを作る

1. WeightSprite をシーンにドラッグ＆ドロップする
2. Animator コンポーネントをアタッチし、Apply Root Motion にチェックを入れる
3. Animator Controller アセットを作って BossExplosion という名前を付け、Animator コンポーネントにアサインする
4. 子オブジェクトに SampleExplosionPrefab を10個程度接地し、全て無効にしておく
5. 新しく Animation を作り、名前を BossExplosionDefaut と名前を付ける
6. Animation を以下のように ”原点から画面外まで下に移動しながら、子オブジェクトを次々に有効にする” ように設定する
   - ![](https://user-images.githubusercontent.com/4126881/92155050-bdb1b580-ee61-11ea-9c93-d84f1652dcdf.png)
   - ![](https://user-images.githubusercontent.com/4126881/92155149-e0dc6500-ee61-11ea-94ec-7d9a0789d04f.png)
7. 画面外に出たら消えるようにするために DestructionController コンポーネント、BoxCollider2D コンポーネント、Rigidbody2D コンポーネントをアタッチする
   - BoxCollider2D は トリガーに設定し、Offset, Size を適当に設定する
   - Rigidbody2D は Body Type を Kinematic に変更する
     - 物理エンジンではなくアニメーションで挙動を制御するため
8. 再生したら以下のような動きになればよい（Collider の Offset, Size を調整し、いい具合に消えるようにすること）
   - ![](https://user-images.githubusercontent.com/4126881/92154518-dcfc1300-ee60-11ea-9171-08e32d56070d.gif)
9. 作ったプレハブを BossExplosionPrefab としてプレハブ化する

# ボスに爆発エフェクトを設定する

1. 先ほど作ったボスの EnemyController コンポーネントの Explosion Prefab に BossExplosionPrefab をアサインする
2. ボスを BossPrefab という名前でプレハブ化する

# ウエーブを作る

## フォーメーションを作る

1. Empty オブジェクトを作ってその子オブジェクトにいくつか敵のプレハブを配置する
   - ![](https://user-images.githubusercontent.com/4126881/92156414-e63aaf00-ee63-11ea-887a-d823c5c4782c.png)
2. フォーメーションを EnemyFormationPrefab00 という名前でプレハブ化する
3. 同じやり方で別パターンのフォーメーションをあと２つ作り、それぞれ EnemyFormationPrefab01, EnemyFormationPrefab02 としてプレハブ化する

## ウエーブを設定する

1. EnemyGenerator オブジェクトの EnemyGenerator コンポーネントを無効にして、EnemyWaveGenerator コンポーネントをアタッチする
2. Enemy Prefabs に先ほど作った EnemyFormationPrefab00~EnemyFormationPrefab02 をアサインする
3. Boss Prefab には先ほど作った BossPrefab をアサインする
4. Spawn Point は自分自身をアサインする
5. その他は適当に調整する

# プレイヤーがやられるようにする

1. Player オブジェクトの SpaceShipController コンポーネントにやられる機能を追加しているので、以下のように設定する
   1. God Mode のチェックをはずす
   2. Explosion Effect をアサインする
2. Player オブジェクトはタグが EnemyTag または EnemyBulletTag のオブジェクトと接触（つまりトリガーに接触する）とやられるので、EnemyWaveDownPrefab プレハブの Tag を EnemyTag に変更する
   - Prefab Variant のプレハブはこの変更の影響を受ける
3. 敵の弾のプレハブにタグ EnemyBulletTag を設定し、トリガーを追加する
   - Destruction Controller コンポーネントも追加して、画面外に出たら消えるようにする

# その他

敵の出現パターンは、ゲームの性質によって様々な作り方がある。例えば以下のようなやり方がある。

1. 最初からシーンに配置しておく
2. プレイヤー等が特定の位置に到達したらトリガーを使って検出し、敵を出現させる

ゲームの性質によってやり方もプログラムも変わるので、様々なやり方を参考にしましょう。

**参考**

1. [【Unity 入門】全方位シューティングを作る 第8回 敵の作成と出現 - 敵の出現を管理するスクリプトの作成](https://baba-s.hatenablog.com/entry/2018/04/01/152800#%E6%95%B5%E3%81%AE%E5%87%BA%E7%8F%BE%E3%82%92%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8B%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90)
2. [2Dシューティングゲーム チュートリアル 第07回 Wave型の仕組み作り](https://github.com/unity3d-jp-tutorials/2d-shooting-game/wiki/%E7%AC%AC07%E5%9B%9E-Wave%E5%9E%8B%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF%E4%BD%9C%E3%82%8A)
# 今回のテーマ

今回のテーマは以下になります。
- タイトルシーンを作る
- ゲームを管理する
  - 得点を管理する
  - 残機を管理する
  - ゲームの状況を管理する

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
     - [Sound FX - Retro Pack](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/SFX.unitypackage)
     - [5th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/5th_week_assets.unitypackage)
- 前回のプロジェクトがある人
  - 以下のアセットをインポートする
    - [5th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/UnityPackages/5th_week_assets.unitypackage)

## 完成形を確認する

- File メニュー > Build Settings... を選び、Scenes In Build に以下のようにシーンを追加する
  - ![](https://user-images.githubusercontent.com/4126881/92770426-e6dbc400-f3d4-11ea-97da-4589773df7af.png)
- SampleTitle シーンを開き、実行する
- 今回のポイントは以下の通りです
  - タイトルからゲームにシーンが遷移する
  - ゲームの状態を管理している
    - 得点を管理する機能が追加されている
    - 残機数を管理する機能が追加されている
    - 残機 0 になったらゲームオーバーになる
  - 残機数が左下に表示されている
  - ボスを倒したらタイトルに戻る

# タイトルシーンを作る

1. 新しいシーンを作り、Title と名前を付ける
2. GameObject メニュー > UI > Button を選び、適当に配置する
   - Button は「クリックした時」に「指定したオブジェクトの、指定したコンポーネントの、指定した関数（またはプロパティ）を呼び出す」ことができる
3. Button オブジェクトに SceneLoader コンポーネントを追加し、"Scene Name To Be Loaded" プロパティに "SceneForClass" と入力する
   - SceneLoader コンポーネントはシーンを遷移させるが、ここで設定された名前のシーンに遷移する
4. Button コンポーネントの On Click () 右下の + をクリックして、以下のように呼び出す関数を登録する
   - ![](https://user-images.githubusercontent.com/4126881/92772666-e04e4c00-f3d6-11ea-9829-b06cd2d15ee3.png)
5. シーンを実行してボタンをクリックするとエラーが出力されるので、エラーメッセージを読み、適切に対応してシーンがロードされるようにする

タイトルシーンの飾り付けについては後程、余裕があったら解説する。

# ゲームのメインシーンを設定する

## 状態管理を設定する

以降の操作は **SampleShooting シーンではやらない**こと。タイトル画面でロードするシーンに SceneForClass シーンを指定した。その指定したシーンを編集すること。

1. EnemyGenerator オブジェクトの名前を GameManager に変えて、GameManager コンポーネントをアタッチする
2. Player オブジェクトを PlayerPrefab としてプレハブ化し、シーン上の Player を削除する
3. GameManager コンポーネントの Player Prefab に、今つくった PlayerPrefab をアサインする
4. この状態でシーンを実行し、自機がやられたらしばらくゲームが止まることを確認する
5. GameManager コンポーネントと、[SpaceShipController コンポーネントの変更箇所](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/commit/bc47f1ca677a7ad6c6e938bfc8571a528d34d3bb#diff-9262bad56593078e32fdad3f9c441f46)について理解する

## 残機表示を設定する

残機表示には UI オブジェクトに対して Horizontal Layout Group コンポーネントを使って残機のスプライトを並べている。Horizontal Layout Group, Vertical Layout Group, Grid Layout Group について大まかに学び、以下の設定をする。

1. Player Counter コンポーネントの機能を理解する
2. 画面左下に UI > Panel を配置し、Image コンポーネントを無効にして「見えない」状態にする
3. Horizontal Layout Group コンポーネントを追加し、Child Alignment を Lower Left に、Child Force Expand を無効にする
4. GameManager オブジェクトの Player Counter コンポーネントに以下の設定をする
   - Player Ui Sprite プロパティに、Spaceship_0 スプライトをアサインする
   - Player Counter Panel プロパティに、いま作った Panel をアサインする

## ゲームオーバー時の挙動を設定する

GameManager コンポーネントでゲームオーバー時の挙動を制御している。そのために必要な設定をする。

1. GameManager オブジェクトに Scene Loader コンポーネントを追加し、SceneNameToBeLoaded に "Title" と設定する
   - これでゲームオーバー時の遷移先シーンを指定する
2. GameManager コンポーネントの Scene Loader に自分自身を指定する
3. UI > Text オブジェクトを追加して、画面に "GAME OVER" の文字を表示するように設定する
4. GameManager コンポーネントの Gameover Text プロパティに、いま設定した Text オブジェクトをアサインする
5. シーンを実行してゲームオーバーになってみて、画面に文字が表示されてタイトルに戻れば正しく設定されている

## 得点表示を設定する

[EnemyController コンポーネントを更新し](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/commit/bc47f1ca677a7ad6c6e938bfc8571a528d34d3bb#diff-da69acbd0e8325cceb0cb23720e19fdd)て、ゲームに得点を設定し、加算する処理を追加している。得点を表示する設定をする。

1. 画面右上に UI > Text オブジェクトを作り、GameManager コンポーネントの Score Text プロパティにアサインする
2. Text には初期値として "Score: 0000000000" と設定しておくとよい
   - どのように表示されるか確認するため
3. シーンを実行して敵を倒し、得点が加算されて画面に表示されれば正しく設定されている

# ボスを倒したらタイトルに戻る

ボスを倒したらタイトルに戻る処理は、SampleBossExplosionPrefab アセットの Game Clear Detector コンポーネントで行っている。このオブジェクトが破棄される時に、シーンを遷移してタイトルに戻っている。

# タイトル画面を飾り付ける

SampleTitle シーンには以下のような装飾をしている。各自工夫してタイトルシーンを作りましょう。

1. ボタンをクリックした時に、シーンの遷移のほかに以下の処理をしている
   - 効果音を鳴らす
   - アニメーションを再生する
     - ジェット噴射状のエフェクトには Trail Renderer コンポーネントを使っている
   - パネルで全面を覆い、Scene Loader コンポーネントでフェードアウト（徐々に黒くする）している
2. タイトルロゴに画像（スプライト）を表示している
   - [ロゴ及び画像ジェネレーター](https://ja.cooltext.com/)というサイトでロゴを作った
3. Button コンポーネントの Transition を Sprite Swap に変えて、押された時の画像を設定している
   - ボタン等はデフォルトの状態のまま使わないこと（[アセット](https://assetstore.unity.com/?category=2d%2Fgui&free=true&orderBy=1)等を使って見た目を必ず変えること）

# その他

[Text についても、フォントは変えること](https://docs.unity3d.com/ja/2019.4/Manual/class-Font.html)（特に日本語を使う場合）。できれば [TextMesh Pro](https://gurutaka-log.com/unity-textmeshpro) を使うとよいが、こちらは日本語を表示する場合にひと手間かかる。
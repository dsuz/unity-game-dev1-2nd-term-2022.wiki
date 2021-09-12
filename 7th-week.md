# 今回のテーマ

ゲームを作るのに役立つ様々な機能を紹介する。

- Soft Body の作り方
- Particle Effect の使い方
- Timeline の使い方

## プロジェクトの準備

前回のプロジェクトを引き続き使います。

# Soft Body の作り方

以下を組み合わせて、水風船のようなやわらかい物を作ることができる。

- Circle Collider 2D + Rigidbody 2D を Spring Joint 2D で接続して「柔らかいもの」を作る
- 2D Animation Package を使って、ボーンの動きによって絵を歪ませる

次の風船の画像を使ってそれを作ってみましょう。実際はどんな画像でも構いません。

![](https://user-images.githubusercontent.com/4126881/132988570-b7fa0651-59da-4d29-b4dc-8a448de3364c.png)

1. Window メニューから Package Manager を起動して、Unity Registry から "2D Animation" パッケージをプロジェクトにインポート (Install) する
2. 風船の画像をプロジェクトにインポートして Sprite Editor を起動する
3. Sprite Editor のモードを Skinning Editor に切り替えて、Create Bone を選択して以下のように「端から中心に向かっている Bone」をだいたい等間隔に作る
   - ![](https://user-images.githubusercontent.com/4126881/132988844-58fafde5-73b9-410a-a48f-616403b97c13.png)
4. Auto Geometry, Auto Weights でよいので以下のようにジオメトリとウェイトを作る
   - ![](https://user-images.githubusercontent.com/4126881/132988899-d43b1459-6640-43e3-87a2-adf7239d9b4d.png)
5. Preview Pose を選んで、以下のように Bone を動かしたり回してみて絵がゆがむことをチェックする
   - ![](https://user-images.githubusercontent.com/4126881/132988999-e2f519e2-0d92-4733-b694-17f5de5fd22d.gif)
6. 変更を Apply して Sprite Editor を閉じる
7. 設定した Sprite アセットをシーン上に置き、Sprite Skin コンポーネント（2D Animation のコンポーネント）を追加して "Create Bones" をクリックする
   - ![](https://user-images.githubusercontent.com/4126881/132989150-18fa0b61-44c4-4e85-a8ce-9d246205a921.png)
8. 全ての Bone に Rigidbody 2D と Circle Collider コンポーネントを追加して、以下のように「Circle Collider が風船の外周となる」ように Edit Collider する
   - ![](https://user-images.githubusercontent.com/4126881/132989224-b160e320-f2e5-4ac9-9414-1a189ea0c8df.png)
9. 全ての Bone に Spring Joint 2D コンポーネントを３つずつ追加して、"Auto Configure Connect Anchor" にチェックを入れる
10. 各 Bone に追加した Spring Joint 2D の "Connected Rigid Body" に、「向かいの Bone」と「両隣の Bone」を設定する
    - ![](https://user-images.githubusercontent.com/4126881/132989817-b712497b-bec1-44e0-84e5-87e6329cab1f.png)
11. 適当に「ぶつかるもの」をシーンに置いて実行してみる
    - ![](https://user-images.githubusercontent.com/4126881/132989888-2b3501be-4537-4e19-92d5-184ede9dcb4f.gif)
12. Soft Body の柔らかさを調節するには、Spring Joint 2D の Frequency の値を調節する
    - 上の gif 動画は Frequency を 4 に設定している

## 参考

- [ゼリーのような2Dオブジェクト（Soft Body）の作り方](https://moon-bear.com/2021/05/29/uniyt-soft-body-2d/)

# Particle System

Particle System は「粒 (particle) を放出する」というコンポーネントだが、使い方次第によって様々なエフェクトを作ることができる。

前回のプロジェクトに [Particle.unitypackage](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/Files/Particle.unitypackage) を追加インポートするとパーティクルのサンプルシーンを追加できる。もしくは [2D Showcase プロジェクト](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/Files/2D%20Showcase.zip) をダウンロードしてもよい。

**例1** ブロックを破壊した時に飛び散る破片はパーティクルである

![](https://user-images.githubusercontent.com/4126881/132993063-8e468d8c-e274-4063-9159-e7ce9c59625b.gif)

**例2** 敵を倒した時に飛んでいく演出もパーティクルである

![](https://user-images.githubusercontent.com/4126881/132993146-849d5eaa-03c9-43fb-9787-7eb5e7de589a.gif)

## 参考

- [Unity ゲームエフェクト入門 Shurikenで作る！ユーザーを引き込む演出手法](https://www.shoeisha.co.jp/book/detail/9784798144122)

# Timeline パッケージ

決められたタイミングで（シーケンスとして）アニメーションを再生したり、カメラを切り替えたり、音を鳴らしたりすることができる。カットシーンや演出を作ることができる。

1. Package Manager から Timeline パッケージを Install する
2. 新しいシーンを開き、名前を付けて保存する
3. 空の GameObject を原点に作り、"Playable Director" コンポーネントを追加して、名前を Director に変える
   - Playable Director コンポーネントは Timeline アセットのデータを再生するためのコンポーネントで、Animator と Animator Controller の関係に似ている
4. Timeline アセットを作り、Playable Director に割り当てる
5. Director を選んだ状態で、Window > Sequencing > Timeline を選んで Timeline ウインドウを開く
6. Director の子オブジェクトに Sprite の GameObject を追加する
7. Timeline ウインドウから Animation Track を追加して、今つくった Sprite の GameObject を追加する
   - Animator を追加するか聞いてくるので許可する
8. トラックに適当に AnimationClip をドラッグする
9. 適当にシークしたり、再生したりしてみましょう
10. トラックを右クリックして、Add Override Track する
11. 追加した Override Track に対して、Animation の要領で録画してみましょう

**ポイント**

- ゲーム中に操作して動かす GameObject を Timeline では操作しない
- Timeline に追加する GameObject は Dicrector オブジェクトの子にしておく
  - こうしておけば Timeline の内容をまとめてプレハブ化できる
- C# スクリプトから Timeline を再生するには [PlayableDirector.Play()](https://www.google.com/search?q=%22PlayableDirector.Play%22) メソッドを呼ぶ
- Timeline から C# スクリプトの関数を呼ぶには Timeline に [Signal Track を追加して、Signal Receiver を設定する](https://www.google.com/search?q=timeline+signal+track+receiver)
- Particle System を Timeline から制御するには Control Track を使う

## 参考

unity timeline などで検索すれば使い方は見つかりますが、以下を参考としてあげておきます。

- 現場ですぐに使える! Unity 2020逆引き大全303の極意
  - 第32章 Timelineの極意
- Unity デザイナーズ・バイブル
  - Part 3 - 03: Timeline によるカットインアニメーションの作成
- [タイムライン入門](https://yttm-work.jp/unity/unity_0037.html)
- [Unityのタイムラインの基本的な使い方を総まとめ！最短でTimelineを使いこなす](https://light11.hatenadiary.com/entry/2018/09/18/235615)


# 今回のテーマ

ゲームを作るのに役立つ様々な機能を紹介する。

- 2D/3D 共通
  - Cinemachine パッケージ: カメラを制御する
  - Timeline パッケージ: カットシーンのような演出をする
- 2D 専用
  - 2D Platform Effector コンポーネント: 一方通行のコライダーを作る
  - Tilemap: スプライトを素早く並べる機能を追加する
  - 2D Animation パッケージ: 2D スケルタルアニメーションを実現する
  - 2D IK パッケージ: 2D Animation に Inverse Kinematics の機能を追加する

## プロジェクトの準備

今回は[プロジェクト](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/raw/master/Files/2D%20Showcase.zip)を配布します。そのプロジェクトを使って説明します。

# 2D Platform Effector コンポーネント

Collider 2D 系コンポーネントによる当たり判定を一方通行にすることができる。これによりプラットフォーマーによくある「下からは通り抜けるが、上に立つことができる床」を簡単に作れる。

その他にも Collider 2D に対して Effector を追加すると、特殊な効果を得ることができる。

## 参考

- [一方通行のコライダーを設定する、Platform Effector 2D](http://tsubakit1.hateblo.jp/entry/2015/07/01/233000)
- [【Unity】コライダーに特定の機能を追加するEffectorで少し遊んでみる](https://tsubakit1.hateblo.jp/entry/2016/01/21/015028)

# Cinemachine パッケージ

Package Manager から追加できる。以下のようなカメラ制御の機能を持っている。

- キャラクターを追跡する
- キャラクターの移動に遅れてついていく (Damping)
- キャラクターの移動方向を予測してカメラを先回りさせる (Lookahead)
- 異なる設定のカメラ（仮想カメラ）を設定し、切り替える
- 範囲を指定して、その外側にカメラが移動しないように制限する (Cinemachine Confiner)
- 複数のオブジェクトをカメラに収めるように制御する (Cinemachine Group Composer)

## 参考

- [Unity Cinemachine 入門1 – 自動的にキャラクターを追いかけるカメラを作る (2D/3D)](http://bboydaisuke.wp.xdomain.jp/2020/06/04/post-308/)

# Tilemap

Tilemap は Grid, Tlemap, Tilemap Renderer, Tilemap Collider 2D コンポーネント、Tile アセット、Palette アセットなどを組み合わせたひとまとまりの機能である。

パレットに絵の具のようにスプライトを置き、それを使ってタイル状にスプライトを塗ることができる。2D ゲームのマップを作る時にこれを使うと早く作れる場合がある。

- Tile Palette ウインドウ - メニューから Window > 2D > Tile Palette を選ぶことで起動できる。Palette アセットを作り、Sprite を Palette にドラッグ＆ドロップすることで Tile アセットを作りそれを Palette にのせることができる
- Tile アセット - Tilemap で Sprite を使うためのアセットである。[Collider Type](https://docs.unity3d.com/ja/2018.4/Manual/Tilemap-TileAsset.html) を設定することで、Tilemap 上でどのスプライトがどういう当たり判定を持っているか、などを設定できる。
- Palette アセット - Tile Palette ウインドウから設定できる。どの Tile アセットを使うかを設定できる。Palette から Tile を選び、Tilemap をペイントできる。
- Tilemap オブジェクト - シーンに設置して、Tile Palette ウインドウを使ってここに Tile をペイントする
- Tilemap Collider 2D コンポーネント - Tilemap オブジェクトに追加して、Tilemap に当たり判定を追加できる。当たり判定の形は Tile アセットの Collider Type によって決まる。

## 参考

unity tilemap などで検索すれば使い方は見つかりますが、以下を参考としてあげておきます。

- Unity ゲームプログラミング・バイブル No. 10: Tilemap ダンジョン
- Unity デザイナーズ・バイブル Part 3 - 02: Tilemap : 2D マップを効率よく作成できる
- [さぁ、UnityのTilemapを始めよう！](https://qiita.com/RyotaMurohoshi/items/5c3cdd24b7e09bfd8ed3)
- [タイルマップの基本的な使い方](https://baba-s.hatenablog.com/entry/2018/04/08/130000)

# Timeline パッケージ

決められたタイミングで（シーケンスとして）アニメーションを再生したり、カメラを切り替えたり、音を鳴らしたりすることができる。カットシーンや演出を作ることができる。

## 参考

unity timeline などで検索すれば使い方は見つかりますが、以下を参考としてあげておきます。

- Unity デザイナーズ・バイブル Part 3 - 03: Timeline によるカットインアニメーションの作成
- [タイムライン入門](https://yttm-work.jp/unity/unity_0037.html)
- [Unityのタイムラインの基本的な使い方を総まとめ！最短でTimelineを使いこなす](https://light11.hatenadiary.com/entry/2018/09/18/235615)

# 2D Animation & 2D IK パッケージ

2D Animation パッケージを使うことで、2D のスプライトにスケルタル アニメーションの機能を追加できる。さらに 2D IK パッケージ (preview) を追加することで、IK (Inverse Kinematics) の機能を追加できる。

## 参考

- Unity ゲームプログラミング・バイブル No. 09: 2D ボーンアニメーション
- Unity デザイナーズ・バイブル Part 3 - 01: 2D ボーンアニメーション
- [2D Animation パッケージスターティングガイド](https://blogs.unity3d.com/jp/2018/11/09/getting-started-with-unitys-2d-animation-package/)
- [2D Animation パッケージを使ってスケルタルアニメーションを作る](https://github.com/dsuz/unity-game-dev3-second-half/wiki/4th-term-1st-week#2d-animation-%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%82%B9%E3%82%B1%E3%83%AB%E3%82%BF%E3%83%AB%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E4%BD%9C%E3%82%8B)
- [Unity2018標準のボーンアニメーションでいらすとやを動かす](https://qiita.com/naninunenoy/items/54d0f3e9a4949a7cc696) - 2D IK パッケージについての解説もある
- [【Unity】2D Animation（v2）でボーンベースで動くキャラクターを作る](http://tsubakit1.hateblo.jp/entry/2018/12/26/232238)
- [「いらすとや」を本気でSpineアニメーションさせてみた](https://blog.nagisa-inc.jp/archives/2334)
- [2d-animation-v2-samples (サンプルプロジェクト)](https://github.com/Unity-Technologies/2d-animation-v2-samples)


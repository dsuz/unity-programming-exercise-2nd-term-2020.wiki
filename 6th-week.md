# 今回のテーマ

今回のテーマは以下になります。

- 継承
- 多態性（ポリモーフィズム）
- 名前空間

オブジェクト指向を学ぶための前提となる概念です。

# 教材をセットアップする

以下の手順で学習用の教材を準備します。

[6th_week_exercise.zip](https://github.com/dsuz/unity-programming-exercise-2nd-term-2020/raw/master/Visual%20Studio%20Projects/6th_week_exercise.zip) をダウンロードして展開し、.sln ファイルを Visual Studio 2019 で開きます。

# ポイント

以下の用語については教科書に説明があるので、索引を調べて解説を学ぶこと。

1. 継承 - クラスの機能を引き継いで新しいクラスを作ること
   - Unity では MonoBehaviour と[イベント等のインターフェイス](https://docs.unity3d.com/ja/2018.4/ScriptReference/EventSystems.IBeginDragHandler.html)を継承をする時に使う
2. 多態性 - 同じ関数でも状況によって異なる処理をすること
   - 隠蔽
   - オーバーライド
3. オーバーロード - 同じ名前の関数でも、引数の型や数によって異なる処理をすること
4. 名前空間 - 数多くのクラスを分類するためのルール
   1. [.NET Framework クラスライブラリ](https://docs.microsoft.com/ja-jp/dotnet/api/?view=netframework-4.5)
      - System - 最低限の処理をするために必要
      - System.IO - ファイル等の入出力機能に必要
   2. [Unity スクリプト リファレンス](https://docs.unity3d.com/ja/2019.4/ScriptReference/index.html)
      - UnityEngine - Unity で最低限の処理をするために必要
      - UnityEngine.UI - GUI を使うために必要
      - UnityEngine.SceneManagement - シーンのロードなど、シーン制御に必要

# 課題

Program.cs の中に課題 (Exercise) 05~08 があるので、これらを解け。

なお、課題 05, 07 は例題として既に答えが書いてあるので、解答するのはそれら以外になる。

# 参考資料

今回の内容は以下のコースに含まれています。かならず演習をやりましょう。

- [Paiza C# 入門編8: さらにクラスを理解しよう](https://paiza.jp/works/cs/primer/beginner-cs8)

# 次回予告

次回は以下の内容を扱います。

- ジェネリック
  - List
  - Dictionary


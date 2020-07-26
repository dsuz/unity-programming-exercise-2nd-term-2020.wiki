# 今回のテーマ

今回のテーマは以下になります。

- ブロック崩しのスクリプト解説
- public のメンバ変数
- Input.mousePosition
- Camera.main
- Camera.ScreenToWorldPoint()
- tag でオブジェクトを検索する

# 教材をセットアップする

以下の手順で学習用の教材を準備します。

1. 新しいプロジェクトを作る（半角英数で名づける）
   - 2D/3D ではとりえあず 2D を選んでください
   - 3D を選んだ場合も、特に問題はありません
   - 2D/3D は後で切り替えることができます
2. [1st_week_exercise.unitypackage](https://github.com/dsuz/unity-programming-exercise-2nd-term-2020/raw/master/UnityPackages/1st_week_assets.unitypackage) をダウンロードし、作ったプロジェクトにインポートする
3. これ以降は授業内で解説・説明します。

# 解説

シーン 211 で使っている Script211 に書かれている以下の項目について解説する。

- public のメンバ変数
- Input.mousePosition
- Camera.main
- Camera.ScreenToWorldPoint()

# 課題

シーン 211 を開き、Script211 に以下の処理を追加せよ。

1. クリックボタンを押した時、カーソルの場所に OK オブジェクトを移動するコードを書け
   - この課題は既に Script211.cs に書かれている
2. クリックしなくても、マウスのカーソルの位置に NG オブジェクトが追従するコードを書け
3. WhiteCircle オブジェクトと RedCircle オブジェクトの合計数をコンソールに出力せよ
   - WhiteCircle, RedCircle オブジェクトに共通のタグを設定し、GameObject.FindGameObjectsWithTag() 関数を使え
4. 左クリックしたら、WhiteCircle オブジェクトと RedCircle オブジェクトの色が全て黒くなるようなコードを書け
   - SpriteRenderer コンポーネントを取得して操作せよ
   - 「黒」を指定するためには Color.black を指定せよ
5. 右クリックしたら、WhiteCircle オブジェクトと RedCircle オブジェクトが全て画面上から消えるようなコードを書け
   - Destroy 関数に指定するパラメーラーは GameObject である
6. ２つの WhiteSquare オブジェクトの座標をそれぞれ Console に出力し、２つのオブジェクトの距離と中間地点の座標を Console に出力せよ
   - 距離を求めるには Vector3.Distance() もしくは Vector2.Distance() を使うことができる
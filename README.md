# LeetCode

一般社団法人ソフトウェアエンジニアリング協会のコーディング練習会での学習記録です。[Arai 60](https://1kohei1.com/leetcode/) を中心に取り組みます。

正解することだけでなく、コードを読み書きし、複数の書き方を比較し、レビューを通じて理解を深めることを目指します。

## 練習の進め方

1. **Step 1 — まず解く**：自力で5分考え、方針が立たなければ参考解答を確認する。理解したら閉じて自分で書く。途中で答えを見直した場合は、最初から書き直す。ACまで取り組む。
2. **Step 2 — 読みやすくする**：別解や他の参加者のコード・レビューを読み、自分のコードと比較する。ライブラリや言語仕様を調べ、読みやすさや計算量を検討して書き直す。
3. **Step 3 — 再現する**：コードを見ずに書き、10分以内・エラーなしのACを3回連続で達成する。失敗した箇所と理由をメモする。
4. **レビュー**：PRを作成し、Discordのレビュー依頼チャンネルで同じ問題を解いた人5人にレビューを依頼する。受けたコメントを理解して必要な修正を行い、自分からも他の人のコードをレビューする。

## リポジトリの使い方

問題ごとにブランチを作り、解答とメモを1つのPRにまとめます。カテゴリ順に進め、PRへのリンクを下の学習記録に追加します。

例（Pythonを使う場合）：

```text
problems/
└── 141-linked-list-cycle/
    ├── step1.py
    ├── step2.py
    ├── step3.py
    └── memo.md
```

言語に応じて拡張子を変更します。必要に応じて別解やレビュー後のコードも追加してください。

- ブランチ名：`141-linked-list-cycle`
- PRタイトル：`141. Linked List Cycle`
- メモ：[memo.md のテンプレート](templates/memo.md) を問題フォルダにコピーする。
- PR：自動表示されるテンプレートに問題のURL、疑問点、次に解く問題などを書く。

レビュー後は必要に応じてPRを更新し、コメントのやりとりを残す。レビュー中に別の問題に着手するときは、mainから新しいブランチを作成する。

## 学習記録

問題への取り組みを開始したら、この一覧にPRのリンクを追加する。レビュー未完了の問題も記録してよい。

| カテゴリ | 問題・PR |
| --- | --- |
| LinkedList | — |
| Stack | — |
| Heap, PriorityQueue | — |
| HashMap | — |
| Graph, BFS, DFS | — |
| Tree, BT, BST | — |
| Sort | — |
| Dynamic Programming | — |
| Binary Search | — |
| Recursion | — |
| Sliding Window | — |
| Greedy + Backtracking | — |

過去の練習記録：[archive/previous-practice.md](archive/previous-practice.md)

## 参考資料

- [コーディング練習会参加マニュアル](https://docs.google.com/document/d/1bjbOSs-Ac0G_cjVzJ2Qd8URoU_0BNirZ8utS3CUAeLE/edit)
- [LeetCode 部の手引き](https://docs.google.com/document/d/1VUlKFLQJlmWgV8UE8BJ3o6Qy4qXb4E3zeGSz03kR5yE/edit)
- [コーディング練習会典型コメント集](https://docs.google.com/document/d/11HV35ADPo9QxJOpJQ24FcZvtvioli770WWdZZDaLOfg/edit)
- [コーディングの練習方法（参加者の記録）](https://hayapenguin.com/notes/Posts/2024/04/24/how-to-practice-coding-effectively)
- [Arai 60](https://1kohei1.com/leetcode/)

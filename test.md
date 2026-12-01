# 学生管理システム
**目的**
成績の確認を**ほかのスマホ**でできるようにする。
成績確認
出欠確認
欠席確認
紙で配るのをやめたい

#大見出し（章）
##中吉見出し
###小見出し
####さらに小さい
成績確認
出欠確認
    出欠


    [いわきコンカレ](https://www.iwaki\cc.ac.jp)




| 項目名 | 型 | 桁数 | 必須 |
|---|---|---:|:---:|
| 学籍番号 | 文字 | 5 | ○ |
| 科目名 | 文字 | 60 | ○ |
|　素点 | 数値 | 3 | |

``20261013
``20261013
```
```sql
SELECT* FROM 履修
WHERE 評価 IS NULL
```

 - [x] 機能要件定義
 -[ ] 非機能要件
 - [ ] レビュー

 ![コンカレ](img/icc-logo.png)

```mermaid
flowchart LR
A[成績を開く]-->B{評価は確定?}
B--> |はい| C[評価を表示]
B-->　|いいえ| D[未確定と表示]
```

```mermaid

sequenceDiagram
学生-->画面:成績ボタンを押す
画面-->DB: 履修データの問い合わせ
DB-->画面:科目と評価を返す
画面-->学生: 成績一



c:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>git states
c:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>git  state
:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>git  state
:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>add
c:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>git ---sached jikosyoukai.md

c:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>git  reset --soft HEAD
c:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>git commit --m jikoshoukai.md削除 .gitignore新規作成
c:\Users\shiraisi.nonoka\Desktop\36019_shiraisi_PJ>git remote origin https://36019

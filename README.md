# お店のGoogle案内を点検する Claude Code スキル

店舗情報の食い違いや案内の不備を見つけ、今週直すことを決めるための、Claude Code 用のスキルです。

| スキル | できること |
|---|---|
| [meo-audit](meo-audit)（MEO診断） | お店の案内の不備・食い違い・来店前の不安を診断し、今週直す最大3件を決める |
| [meo-competitor-compare](meo-competitor-compare)（競合上位比較） | 同じ検索条件で表示された上位店との案内の違いを比べ、自店で直せる点を選ぶ |

順位を測る機能ではありません。Google の画面でしか見えない数字（カテゴリ・営業時間・写真の有無・口コミ数と星の評価、比べるお店の順位など）は、画面から写して貼ってください。

## 入れ方

Claude Code を使える状態にしてから、作業フォルダで次の依頼文を貼ってください。途中で操作の確認が出ることがあります。入れ終わったら、使えるかを確かめます。

MEO診断：

```text
このGitHubのURLにある `meo-audit` を、今開いている作業フォルダで使えるように入れてください。説明書・参考資料・見本も含めてフォルダごと `.claude/skills/meo-audit/` に置き、読み込めるか確かめてください。URL：https://github.com/h-hironosuke/meo-skills-public/tree/main/meo-audit
```

競合上位比較：

```text
このGitHubのURLにある `meo-competitor-compare` を、今開いている作業フォルダで使えるように入れてください。説明書・参考資料・見本も含めてフォルダごと `.claude/skills/meo-competitor-compare/` に置き、読み込めるか確かめてください。URL：https://github.com/h-hironosuke/meo-skills-public/tree/main/meo-competitor-compare
```

使い方は、各フォルダの `README_はじめに.md` と、同梱の練習用の見本（架空のお店）を見てください。

## ライセンス

© EXBANK。ご自身のお店での利用は自由です。再配布・販売は禁止します。詳しくは [LICENSE](LICENSE) を見てください。第三者の素材の表示は、各スキルの `references/THIRD_PARTY_NOTICES.md` にあります。

この資料の法令・規約の記述は2026-12-07時点の公開資料と照合したもので、法的助言ではありません。改定で変わることがあります。実際の可否は、所在地の自治体・消費者庁の窓口・専門家に確認してください。

# 第三者素材の表示

対象：meo-competitor-compare v0.4／改変日：2026-11-05。
この通知は再配布するときも残す。URLは原典の場所で、コミットを固定している。

## 土台と改変

使用：[skills/seo-maps/SKILL.md](https://github.com/AgriciDaniel/claude-seo/blob/b209a0976b2bf5b1363c537c2505a53c2680316f/skills/seo-maps/SKILL.md)、[agents/seo-maps.md](https://github.com/AgriciDaniel/claude-seo/blob/b209a0976b2bf5b1363c537c2505a53c2680316f/agents/seo-maps.md)。MIT、Copyright (c) 2026 agricidaniel／AgriciDaniel、原典：https://github.com/AgriciDaniel/claude-seo （参照コミット b209a09）。再配布するときはMIT全文と帰属を残す。

競合範囲、カテゴリ・評価・写真・属性の比較、観測限界の表示を採用。無料APIも含め外部取得を除き、貼付順位と比較条件を明示する設計へ変更。元の不正口コミ検出パターンから不正を断定しない。元の7×7・5kmグリッドは初版の既定値にしない。

## 使用先と継承

手順・採点・業種別注意を、SKILL.md、references/decision-guide.md、scoring.md、industry-checks.md、input-template.md、output-template.md、policy-register.mdへ実装した。原典の外部取得・公開連携は実装せず、単体で使える日本語の貼付入力に変更した。

同じ作者の診断スキル meo-audit から、SKILL.md・README・references・examplesの構造、security.mdの注入対策、採点式、出力・受入ケースの型を継承した。meo-audit は AgriciDaniel/claude-seo（MIT）の店舗情報整理と、"FLOW SEO" by Daniel Agrici, licensed under CC BY 4.0（[docs/09-prompts/local/claude-deep-research-prompt.md](https://github.com/AgriciDaniel/flow/blob/f76d0c7c22b43e5763ca89183332d03882f0ec00/docs/09-prompts/local/claude-deep-research-prompt.md)、参照コミット f76d0c7）の根拠→不足→優先改善→測定・再確認→公開前確認の型を改変したもの。この型を入力票・出力・確認台帳にも継承している。

FLOW：https://github.com/AgriciDaniel/flow
CC BY 4.0：https://creativecommons.org/licenses/by/4.0/
法的条文：https://creativecommons.org/licenses/by/4.0/legalcode

FLOW由来の型と派生部分をMITとして一括表示しない。著者・原典・ライセンスリンク・改変表示を保持し、同ライセンスの権利を妨げる追加制限を課さない。原著者による承認・推奨を意味しない。入力票・架空例・受入ケース・READMEの具体文は独自の追加・改変。

## 独自部分

独自部分は © EXBANK。ご自身のお店での利用は自由です。再配布・販売は禁止します（公開置き場の直下の LICENSE を参照）。第三者部分の許諾はそれぞれのライセンスに従う。

## MIT著作権表示

Copyright (c) 2026 agricidaniel

個別素材の表示：Copyright (c) 2026 AgriciDaniel

## MIT許諾文全文（claude-seo の LICENSE）
MIT License

Copyright (c) 2026 agricidaniel

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

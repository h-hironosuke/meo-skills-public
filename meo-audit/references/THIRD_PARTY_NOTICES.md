# 第三者素材の表示

対象：meo-audit v0.4／改変日：2026-11-04。
本通知はスキル内に置く。再配布するときもこの通知を残す。URLは原典の場所で、コミットを固定している。

## 使用素材と対応ファイル

| 原典ファイル | 原典 | ライセンス・帰属 | 使用先と改変点 |
|---|---|---|---|
| [skills/seo-local/SKILL.md](https://github.com/AgriciDaniel/claude-seo/blob/b209a0976b2bf5b1363c537c2505a53c2680316f/skills/seo-local/SKILL.md) | AgriciDaniel/claude-seo | MIT、Copyright (c) 2026 AgriciDaniel | SKILL.md、references/scoring.md、industry-checks.md、input-template.md。営業形態判定、情報一致、口コミ、地域ページ、優先改善の構造を日本語・手入力に変更 |
| [agents/seo-local.md](https://github.com/AgriciDaniel/claude-seo/blob/b209a0976b2bf5b1363c537c2505a53c2680316f/agents/seo-local.md) | 同リポジトリ | MIT、Copyright (c) 2026 agricidaniel | 同上と references/output-template.md。横断診断の構造を採用し、外部取得・エージェント・他スキル依存を除去 |
| [docs/09-prompts/local/claude-deep-research-prompt.md](https://github.com/AgriciDaniel/flow/blob/f76d0c7c22b43e5763ca89183332d03882f0ec00/docs/09-prompts/local/claude-deep-research-prompt.md) | "FLOW SEO" by Daniel Agrici, licensed under CC BY 4.0（Claude 'Deep Research' Prompt） | CC BY 4.0、© Daniel Agrici | SKILL.md、references/input-template.md、output-template.md、policy-register.md。根拠→不足→優先改善→測定・再確認→公開前確認の型を日本語化し、月次記録と未確認事項へ改変 |
| [LICENSE](https://github.com/AgriciDaniel/claude-seo/blob/b209a0976b2bf5b1363c537c2505a53c2680316f/LICENSE)、[skills/seo-local/LICENSE.txt](https://github.com/AgriciDaniel/claude-seo/blob/b209a0976b2bf5b1363c537c2505a53c2680316f/skills/seo-local/LICENSE.txt) | claude-seo の許諾文・個別著作権表示 | MIT | 本通知に著作権表示とMIT全文を保持 |

claude-seo（MIT）：https://github.com/AgriciDaniel/claude-seo （参照コミット b209a09）

"FLOW SEO" by Daniel Agrici, licensed under CC BY 4.0：https://github.com/AgriciDaniel/flow （参照コミット f76d0c7）

CC BY 4.0：https://creativecommons.org/licenses/by/4.0/
法的条文：https://creativecommons.org/licenses/by/4.0/legalcode

FLOW素材の同期ヘッダーは2026-04-26、更新表示は2026-04-25。配布元の帰属情報に従い著者名を表示している。改変は原著者による承認・推奨を意味しない。CC BY 4.0の派生部分をMITとして一括表示しない。帰属・ライセンスリンク・改変表示を保持し、同ライセンス上の権利を妨げる追加制限を課さない。

## 日本向けの変更

元の6領域の重み付きスコアを、来店情報中心の5項目・同じ重みに再設計。UとN/A、確認率、停止条件を追加。米国媒体・HIPAA等の前提を日本の業種・確認対象へ置き換えた。HTML取得、ネット調査、外部連携、固定口コミ閾値、未検証の研究比率、地図埋込による評価を採用していない。

業種別の具体判断、計算式、入力票、架空例、受入ケース、READMEは独自の追加・改変。FLOWからカテゴリ一覧や選定アルゴリズムを移植したものではない。その他のFLOWのプロンプトは使用していない。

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

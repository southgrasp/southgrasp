# 画像生成AI（Nano Banana）＋ Claude Code で、商品画像からLPまで作る流れ

- 事業: LZ（L/・Z/両方の商品画像・LP・モールのサムネイル）
- 判定: 検証待ち
- 確からしさ: 中（ツールは実在。「ストック写真より良いLPができる」は投稿者の主張で、デモ動画のみ）
- 受け取り日: 2026-12-10
- 出典:
  - 送られたリンク: https://x.com/crlaze/status/2130734648644800998
- 発信者の立場: 海外のAI系インフルエンサー（プロンプト・AIツールの発信）。「おすすめリンク12選」の型の投稿で、閲覧数を稼ぐ目的もある。

## 要点
- 主張:「ストック写真のLPはもうやめよう」。Googleの画像生成AI（Nano Banana）をClaude Codeから直接呼び出し、商品画像の生成からLPの構築・確認までをまとめて行う。
- 投稿者のおすすめの始め方:
  - mcp-imageを入れ、「透過PNGの缶を6種類作って」と頼む。
  - 次に「フレーバーを選ぶたびにページ全体のテーマが変わるカルーセルを作って」と頼む。

### 紹介された12のリンク
**1. つなぐ**
1. **mcp-image**：Claude Codeから画像モデルを呼べるMCPサーバー。https://github.com/shinpr/mcp-image
2. Claude CodeのMCPの公式ドキュメント。https://code.claude.com/docs/en/mcp
3. Nano Banana APIの使い方6例（商品写真・マスク編集・透過PNG・レイヤー・SVG・高解像度化）。https://dev.to/aihubmix/nano-banana-3-api-transparent-png-mask-edits-layered-svg-and-upscaling-in-six-requests-2pbp

**2. 素材を作る**

4. EC・商品撮影向けのプロンプト集。https://github.com/ZeroLu/awesome-nanobanana-pro
5. プレビュー付きのプロンプト1万件超。https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts
6. 透過PNGの白フチ・にじみを消すコツ。https://www.atlascloud.ai/blog/tips/nano-banana-3-transparent-background

**3. ページを作る**

7. Anthropic公式のfrontend-designスキル（テンプレート的な見た目を避ける）。https://github.com/anthropics/skills/tree/main/skills/frontend-design
8. コードを書く前に計画を立てさせる。https://code.claude.com/docs/en/common-workflows
9. セクションごとにサブエージェントで分担。https://code.claude.com/docs/en/sub-agents

**4. 公開する**

10. **Playwright MCP**：Claudeが自分でページのスクショを撮って直す。https://github.com/microsoft/playwright-mcp
11. 全フレームをスクショして、SNS用の動画にする。https://playwright.dev/docs/screenshots
12. 一連の手順をスキルとして保存する。https://code.claude.com/docs/en/skills

## ファクトチェック
| 主張 | 確認結果 | 根拠 |
|---|---|---|
| mcp-imageはClaude Codeに1行で追加できる | ✅確認 | README: `claude mcp add mcp-image --env GEMINI_API_KEY=<キー> --env IMAGE_OUTPUT_DIR=<絶対パス> -- npx -y mcp-image`。Gemini（Google AI StudioのAPIキー）のほか、Seedreamなどにも対応 |
| 「Nano Banana 3」というモデルがある | ⚠️一部 | アロの検索では、Googleの公式名は「Nano Banana Pro」（Gemini 3 Pro Image、2025年11月発表）で、「Nano Banana 3」は通称か新しい版かを確認できなかった（[Google公式ブログ](https://blog.google/intl/ja-jp/company-news/technology/nano-banana-pro/)、[TechCrunch](https://techcrunch.com/2025/11/20/google-releases-nano-banana-pro-its-latest-image-generation-model/)）。使う時点の最新モデル名をAPIで確認する |
| frontend-designスキル、Playwright MCP、Claude Codeの各公式ドキュメント | ✅実在 | Anthropic・Microsoftの公式リポジトリやドキュメント |
| プロンプト集（4・5）、Tips記事（3・6） | ❓未確認 | 中身は読んでいない |

## 論理の整合性
- **道具の組み合わせとしては筋が通る。** 画像生成をClaude Codeから呼ぶ（1）、見た目のテンプレート化を避ける（7）、自分で画面を見て直させる（10）は、AIにLPを作らせるときの実際の弱点への対策になっている。
- **「ストック写真よりAI画像が良い」は飛躍がある。** ECで売れるかどうかは、画像の見栄えより「実物と一致しているか」「信頼できるか」が大きい。デモに使われているのは架空のドリンク缶。実在の商品をAIで描くと、形・色・ロゴがずれやすい。

## 深掘り・展開
- **実物の商品写真をもとに、背景・光・利用シーンだけを生成する**のが、ECでは安全で効果的。「商品そのものを生成する」のは、架空のデモでしか通用しない。
- **モールの画像ルール**
  - 楽天は商品画像の登録ルールで、テキストの占める割合などを制限している。
  - Amazonはメイン画像を白背景・商品のみと定めている。
  - 生成画像を使えるのは、主にサブ画像・LP・バナー・SNS。
- **景品表示法**: 実物と違う見た目で優良誤認させると問題になる。「イメージ」の注記や、実物との一致の確認が必要。
- **効果を確かめる方法**: サムネイルを差し替えたら、クリック率（CTR）と転換率（CVR）を比べる。楽天RPPの知見（[rakuten-organic-ranking-keyword-cpc.md](rakuten-organic-ranking-keyword-cpc.md)）にある「順位が上がってもクリックされなければ意味がない」の対策になる。

## 各事業での使い方
- **L/（LANDAY、入浴剤・お香）**:
  - 香りや色ごとに雰囲気の違う利用シーン画像を作る（バスルーム、和室、季節のギフト）。
  - 投稿例の「フレーバーごとにページのテーマが変わる」は、香りの種類と相性が良い。
  - 遠近の修正などの写真編集を、すでにCodexで試したセッションがある。
- **Z/（ZUKK、キャンプ用品）**: タープや火消し袋の使用シーン（キャンプ場・車の横）の画像。実物の写真に背景を合成する形で作る。
- **測る指標**: 画像を差し替えた商品のCTR・CVR（差し替え前後の2週間で比べる）。

## 未確認・宿題
- [ ] mcp-imageを使うならGeminiのAPIキーが要る（このクラウド環境では、キーと通信の許可も必要）
- [ ] 使う時点の最新の画像モデル名と料金を確認する
- [ ] 楽天・Amazonの画像ガイドラインの最新版を確認する

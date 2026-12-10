# 画像生成AI（Nano Banana 3）＋ Claude Code で商品LPを作るワークフロー

- 出典: Crláze @crlaze / 2026-12-09
  - X: https://x.com/crlaze/status/2130734648644800998
- 位置づけ: 海外インフルエンサーの「おすすめリンク12選」投稿。紹介元の各リンクの中身は、mcp-image 以外は未確認。
- 主張: 「ストック写真のLPはもうやめよう」。画像生成AI（Googleの Nano Banana 3 ＝ Gemini系の画像モデル）を Claude Code から直接呼び出し、商品画像の生成からLP構築・確認までを一気通貫で行う。

## 4ステップと紹介リンク
### 1. つなぐ（plug it in）
1. **mcp-image** — Claude Code から画像モデルを呼べるMCPサーバー。 https://github.com/shinpr/mcp-image
   - 設定は1行（README確認済み）:
     `claude mcp add mcp-image --env GEMINI_API_KEY=<キー> --env IMAGE_OUTPUT_DIR=<保存先の絶対パス> -- npx -y mcp-image`
   - Gemini APIキーは Google AI Studio で取得（従量課金）。Seedream など他モデルにも対応。
2. Claude Code の MCP 公式ドキュメント（スコープ・APIキー・読み込み） https://code.claude.com/docs/en/mcp
3. Nano Banana 3 API の使い方6例（商品写真・マスク編集・透過PNG・レイヤー・SVG・高解像度化） https://dev.to/aihubmix/nano-banana-3-api-transparent-png-mask-edits-layered-svg-and-upscaling-in-six-requests-2pbp

### 2. 素材を作る（make the assets）
4. プロンプト集（EC・スタジオ商品撮影向け） https://github.com/ZeroLu/awesome-nanobanana-pro
5. プレビュー付きプロンプト1万件超（ライティングを見て選べる） https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts
6. 透過PNGの白フチ・ハロー（輪郭のにじみ）を消すコツ https://www.atlascloud.ai/blog/tips/nano-banana-3-transparent-background

### 3. ページを作る（build the page）
7. **frontend-design スキル**（Anthropic公式）— テンプレっぽい「紫グラデーション」デザインを避ける https://github.com/anthropics/skills/tree/main/skills/frontend-design
8. コードを書く前に、スクロールやトランジションの計画を立てさせる（プランモード） https://code.claude.com/docs/en/common-workflows
9. サブエージェントでセクションごと（ヒーロー・商品棚・フッター）に分担 https://code.claude.com/docs/en/sub-agents

### 4. 公開する（ship it）
10. **Playwright MCP** — Claude が自分でページを開いてスクショし、崩れを直す https://github.com/microsoft/playwright-mcp
11. 全フレームをスクショして60fpsのMP4にし、SNS用の動画を作る https://playwright.dev/docs/screenshots
12. 一連の流れを**スキル**として保存 → 次のブランドは1プロンプトで作れる https://code.claude.com/docs/en/skills

### 投稿者のおすすめの始め方
まず1（mcp-image）をつなぎ、「透過PNGの缶を6種類作って」と頼む → 「フレーバーを選ぶたびにページ全体のテーマが変わるカルーセルを作って」と指示する。

## SOUTHGRASP（southgrasp.com）での使いどころ
- 現在のサイト（`index.html`）は実写の商品写真4枚（`bathboms-01/02.jpg`, `insence-01/02.jpg`）を使用。これをもとに、背景差し替え・利用シーン画像・透過PNG・季節バナーなどを生成できる。
- 楽天・Amazonのサムネイルやバナーにも使える（`rakuten-organic-ranking-keyword-cpc.md` が言う「クリックされるサムネイル」の改善）。
- 香り・入浴剤ごとにページの配色や雰囲気が変わるカルーセルは、投稿例の「フレーバーごとにテーマが変わる」とそのまま相性がよい。

## 注意点（Claude補足）
- 生成画像を「実物の商品写真」として出すと、色・形・サイズが実物と違えば景品表示法上の問題やクレームの原因になる。**実写をもとにした編集（背景・ライティング）に留める**か、イメージ画像であると分かるようにする。
- 楽天・Amazonはメイン画像の規定（白背景・商品以外の写り込み禁止など）がある。生成画像を使う前に各モールの画像ガイドラインを確認する。
- この環境（クラウドセッション）で mcp-image を使うには Gemini の APIキーと、generativelanguage.googleapis.com への通信許可が必要。

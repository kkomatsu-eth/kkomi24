# 口コミ24（ななほしサウナ）Vercel デプロイ手順書

このフォルダは、口コミ24アプリをインターネット上で公開し、お客様がスマホのQRコードから使えるようにするための一式です。

---

## 全体の流れ

1. 必要なアカウントを作る（GitHub・Vercel・Anthropic）
2. ClaudeのAPIキーを取得する
3. このフォルダをGitHubにアップロードする
4. Vercelに取り込んでデプロイする
5. APIキーを設定する
6. 公開URLが発行される → QRコード化して店内掲示

所要時間はおおよそ30〜60分です。

---

## 事前に必要なもの（すべて無料で作成可能）

1. GitHubアカウント … https://github.com/signup
2. Vercelアカウント … https://vercel.com/signup （GitHubでログインが簡単）
3. Anthropicアカウント … https://console.anthropic.com/ （APIキー取得用）

---

## ステップ1：ClaudeのAPIキーを取得する

1. https://console.anthropic.com/ にログイン
2. 左メニューの「API Keys」を開く
3. 「Create Key」でキーを作成
4. sk-ant-... で始まる文字列をコピーして安全な場所に控える

### 重要：使いすぎ防止の上限設定
- コンソールの「Billing」「Limits」で月間の利用上限額を必ず設定してください。
- 万一キーが漏れても、上限額以上は請求されません。まずは月5ドル程度がおすすめです。
- 口コミ生成は1回あたり約1.8円。月数百回なら数百円程度です。

---

## ステップ2：このフォルダをGitHubにアップロードする

### 方法A：GitHub Webサイトで直接アップロード（簡単）

1. https://github.com/new で新しいリポジトリを作成
   - Repository name: nanahoshi-review（任意）
   - 「Private」を選ぶと非公開にできます
2. 作成後の画面で「uploading an existing file」をクリック
3. このフォルダの中身をすべてドラッグ＆ドロップ
   - アップロードするもの: app フォルダ、package.json、next.config.js、jsconfig.json、.gitignore、.env.local.example、README.md
   - node_modules と .env.local は含まれていません（アップロード不要）
4. 「Commit changes」で確定

---

## ステップ3：Vercelでデプロイする

1. https://vercel.com/ にGitHubアカウントでログイン
2. 「Add New...」→「Project」をクリック
3. リポジトリ nanahoshi-review を「Import」
4. Framework Preset が「Next.js」と自動認識されることを確認

---

## ステップ4：APIキーを環境変数に設定する（最重要）

1. デプロイ設定画面の「Environment Variables」を開く
2. 次を入力：
   - Name: ANTHROPIC_API_KEY
   - Value: ステップ1で取得した sk-ant-... のキー
3. 「Add」で追加し、「Deploy」をクリック

これでAPIキーはVercelのサーバー内だけに保管され、お客様のブラウザには一切出ません。

---

## ステップ5：公開URLの確認とQRコード化

1. デプロイ完了後（数十秒）、https://nanahoshi-review-xxxx.vercel.app のような公開URLが発行されます
2. スマホで開いて動作を確認
3. 管理者ログイン（パスワード: admin365）→ 各店舗の「QR・URL」タブでQRコードを表示・ダウンロード
4. 印刷して店内に掲示

---

## 動作確認チェックリスト

- [ ] トップページが表示される
- [ ] アンケートに回答できる
- [ ] 「アンケートを完了する」でAI文章が生成される（APIキーが正しければ成功）
- [ ] 生成文を編集できる
- [ ] 「コピーしてGoogleマップへ」でGoogleの口コミ画面が開く
- [ ] LINEクーポン受け取りボタンが表示される

---

## 運用上の注意

### 管理者パスワードの変更
app/page.jsx の const PW = "admin365"; を任意のパスワードに変更してください。

### データの保存について（重要）
アンケート編集内容や回答データは、閲覧しているブラウザ内（localStorage）に保存されます。
- 同じ端末・同じブラウザなら編集内容は保持されます。
- 別の端末・ブラウザでは共有されません。設定は運用用の管理端末で行ってください。
- 複数端末での集計・共有が必要な場合は、データベース対応が別途必要です。

### AIを別会社（Gemini・ChatGPT）に変えたい場合
app/api/generate/route.js を差し替えれば対応できます。

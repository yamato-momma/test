# 走行記録 OCR アプリ

手書きの走行記録シートを撮影してExcelに自動変換するWebアプリです。

## セットアップ

### 1. GitHubにアップロード

1. [github.com](https://github.com) でリポジトリを新規作成
2. このフォルダの中身をすべてアップロード（または `git push`）

### 2. Vercelにデプロイ

1. [vercel.com](https://vercel.com) にアクセスしてGitHubアカウントでログイン
2. 「New Project」→ 先ほど作ったリポジトリを選択
3. 「Environment Variables」に以下を追加：

   | 変数名 | 値 |
   |--------|-----|
   | `ANTHROPIC_API_KEY` | `sk-ant-...`（Anthropic APIキー） |

4. 「Deploy」をクリック → 数分で公開URLが発行されます

### 3. 使い方

- 公開URLをチームメンバーに共有
- スマホでアクセスしてそのまま使用可能
- 試走会名を入力 → 走行ごとに画像を撮影して追加 → Excelをダウンロード

## APIキーの取得

[console.anthropic.com](https://console.anthropic.com) でアカウント作成後、
API Keys ページから `sk-ant-...` 形式のキーを発行してください。

## ローカルで動かす場合

```bash
npm install
cp .env.local.example .env.local
# .env.local に ANTHROPIC_API_KEY=sk-ant-... を記入
npm run dev
```

ブラウザで http://localhost:3000 を開く

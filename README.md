# line-bot-backend
A LINE Bot featuring both Echo and Gemini AI response modes. Note: Please create your own .env file with required API keys and run npm install before starting.  オウム返しとGemini AIの2つの応答機能を備えたLINE Botです。 ※ご使用前に、ご自身でAPIキー等を記載した .env ファイルの作成と、npm install によるモジュール追加を行ってください。
# LINE Bot - Echo & Gemini AI

A LINE Bot featuring both Echo and Gemini AI response modes.
オウム返し機能と、Gemini APIを活用したAI応答機能を備えたLINEボットのバックエンドシステムです。

## 🌟 主な機能 (Features)

* **オウム返しモード:** ユーザーの送信したテキストをそのまま返信する基本機能。
* **Gemini AIモード:** ユーザーのメッセージ（日記や体調など）に寄り添い、優しく要約した上で、コンディションに合わせた「次の食事の献立（1品）」を提案します。
* **排他制御（キューイング）:** `async-mutex` を使用し、同一ユーザーからの連続メッセージが混線しないよう順番待ち処理を実装。
* **ログ保存:** 個人ユーザー、グループ、グループ内メンバーの発言履歴をローカルのログファイルに自動記録。

## 🛠 必要な環境 (Prerequisites)

* **OS:** Ubuntu (Windows等でも動作可能)
* **Node.js:** v18 以上推奨
* **プロセス管理:** PM2 (`npm install -g pm2`)

## 🚀 構築・起動手順 (Setup & Run)

1. **リポジトリのクローン**
   ```bash
   git clone [https://github.com/あなたのユーザー名/あなたのリポジトリ名.git](https://github.com/あなたのユーザー名/あなたのリポジトリ名.git)
   cd あなたのリポジトリ名

# 起動
./sh_script/start_pm2.sh

# 停止
./sh_script/stop_pm2.sh

.
├── .env                  # 秘密鍵（自動除外）
├── .gitignore            # Git除外設定
├── package.json          # Node.jsパッケージ情報
├── webhook_gemi.js       # Gemini AI搭載版のメインプログラム
├── webhook_oum.js        # オウム返し版のメインプログラム
├── sh_script/
│   ├── start_pm2.sh      # PM2起動スクリプト
│   └── stop_pm2.sh       # PM2停止スクリプト
└── *.log                 # 各種ログファイル（自動除外）

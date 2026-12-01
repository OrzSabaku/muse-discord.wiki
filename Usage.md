# 導入と使い方

このページでは全体の順序を説明します。Botトークンの登録方法など、操作を行うときは必ず[リポジトリの導入・設定ガイド](https://github.com/OrzSabaku/muse-discord/blob/main/docs/SETUP.md)を開いてください。

## 使い始めるまで

1. **準備する**：Discord Developer PortalでBotを作成します。Museが動作するVMと、VM上でMuseのフックを登録できる環境も必要です。
2. **プログラムをVMへ配置する**：リポジトリをcloneし、インストールスクリプトを実行します。cloneはGitリポジトリのコピーを作る操作です。

   ```bash
   git clone https://github.com/OrzSabaku/muse-discord ~/muse-discord
   cd ~/muse-discord
   bash bin/install.sh
   ```

3. **Discord Botを接続する**：Botトークンを安全なファイルに置き、`bin/connect-discord.py`で接続します。トークンの中身をチャットやログに貼らないでください。詳しい手順と安全上の注意は[導入ガイド](https://github.com/OrzSabaku/muse-discord/blob/main/docs/SETUP.md)を参照します。
4. **本人DM用の初期設定を行う**：所有者を自分に設定し、設定を検証して、Museのワーカー向け指示ファイルを生成します。

   ```bash
   uv run python bin/personal-profile.py
   uv run python bin/settings.py validate
   uv run python bin/render-worker-prompt.py --media none
   ```

   このプロファイルでは、自分のDMだけに応答します。サーバー応答、利用統計、更新通知、外部アプリなどは無効です。
5. **Museにフックを登録する**：受信監視などのスクリプトをMuseのフック機構へ登録します。フックは定期的またはイベント発生時にスクリプトを起動する仕組みです。登録間隔や実行会話は、必ず公式の[導入手順](https://github.com/OrzSabaku/muse-discord/blob/main/docs/SETUP.md#4-museのフック登録)に従ってください。
6. **起動して確認する**：モニターを起動し、診断コマンドを実行します。自分のDMに応答すること、別アカウントやサーバーには応答しないことを確認します。

   ```bash
   bash bin/watchdog.sh
   uv run python bin/doctor.py --no-dm
   ```

## 普段の使い方

設定とフックが正しく動けば、Discordで自分のBotとのDMを開き、通常のメッセージを送るだけでMuseへ届きます。BotはMuseの返答をDMに投稿します。Botがオンラインでも返事をしない場合は、[困ったときの確認方法](https://github.com/OrzSabaku/muse-discord/blob/main/docs/UPDATING.md#困ったとき)を見て、設定・モニター・フックの状態を調べます。

機能を追加・変更したいときは、設定例を確認してから編集し、設定を検証します。

```bash
uv run python bin/settings.py validate
uv run python bin/settings.py show --dms --explain
```

設定によってはDiscord上の`/settings`画面も利用できます。本人DM用設定ではDiscord操作コマンドが無効です。設定を変えてサーバー応答や外部アプリを有効にする場合は、許可対象・権限・情報の公開範囲を確認してください。設定の詳細は[設定例](https://github.com/OrzSabaku/muse-discord/blob/main/config.example.yaml)と[外部アプリ設定](https://github.com/OrzSabaku/muse-discord/blob/main/docs/EXTERNAL_APPS.md)を参照します。

## 更新と停止

更新前に設定、個人用ファイル、変更差分を確認してください。再インストールや設定の初期化を安易に行わず、[更新・復旧ガイド](https://github.com/OrzSabaku/muse-discord/blob/main/docs/UPDATING.md)に従います。停止するときはMuse側のフックを先に解除し、それからモニターを停止します。

このガイドだけで初期設定を完了できるわけではありません。トークンの管理、フック登録、追加機能には環境ごとの注意があるため、実際の操作時には必ずリンク先の詳細を確認してください。

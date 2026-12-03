# Muse Discord Wiki

Muse Discord は、DiscordのDMから自分のMuseを使えるようにする非公式コネクターです。このWikiでは、アプリの概要と内部の仕組みを、概念レベルで説明します。

## 読みたいページ

- [[このアプリでできること|Overview]] — Muse Discordの役割、できること、前提と注意点
- [[内部の仕組み|Architecture]] — メッセージを受信して返信するまでの流れと構成（従来モードと隔離モード）

## 公式の詳しい手順

導入時は、リポジトリの[導入・設定ガイド](https://github.com/OrzSabaku/muse-discord/blob/main/docs/SETUP.md)を優先してください。更新と復旧は[更新・復旧ガイド](https://github.com/OrzSabaku/muse-discord/blob/main/docs/UPDATING.md)、CLIやMCPについては[CLI・MCP](https://github.com/OrzSabaku/muse-discord/blob/main/docs/TOOLS.md)、外部アプリは[外部アプリの権限設定](https://github.com/OrzSabaku/muse-discord/blob/main/docs/EXTERNAL_APPS.md)、ワーカーをOSレベルで隔離する構成は[LinuxでDiscordワーカーを隔離する](https://github.com/OrzSabaku/muse-discord/blob/main/docs/ISOLATED_MONITOR.md)を参照してください。設定の変更は[設定例](https://github.com/OrzSabaku/muse-discord/blob/main/config.example.yaml)と[開発仕様](https://github.com/OrzSabaku/muse-discord/blob/main/docs/PROTOCOL.md)が正となります。

開発への参加方法は、[開発仕様](https://github.com/OrzSabaku/muse-discord/blob/main/docs/PROTOCOL.md)の検証とリリースの節、および[オフラインテストガイド](https://github.com/OrzSabaku/muse-discord/blob/main/tests/README.md)を参照してください。

## このWikiの役割

このWikiは高校の「情報」程度の知識を前提にした案内です。手順や仕様の正はリポジトリ側の文書・コード・テストであり、Wikiには手順やコマンドを載せません。Wikiと実装が食い違う場合は、実装側が正です。

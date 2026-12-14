# 熊太郎アプリ ドキュメント

佐々木熊太郎のWindowsアプリの詳細ドキュメントです。

- 紹介サイト: https://sites.google.com/view/kuma-applications/home
- お問い合わせ: https://forms.gle/YNS8HVYZAWUUt9cEA
- 🦦 簡単軽量3Dメーカーの手順書は紹介サイト側にあります

## アプリ一覧

- [🐻 簡単レシート管理](docs/easy-receipt-manager/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9NZTZ3GB75D0)
- [🐯 簡単配当日記](docs/easy-dividend-diary/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9PK1G20HD1R4)
- [🐘 簡単ファイル転送](docs/easy-file-transfer/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9N4G1LLL2VZP)
- [🦉 簡単コマンド帳](docs/easy-command-memo/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9MTDGWRVRKNZ)
- [🐧 簡単コンテナ管理](docs/easy-container-manager/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9NXWKWNKL8MT)
- [🐿️ 簡単収納管理](docs/easy-storage-manager/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9MX0FBGQ29ZX)
- [🦫 簡単自作PC管理](docs/easy-pc-manager/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9NXRQDX9320K)
- [🐬 簡単AI思い出集計](docs/easy-ai-memory/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9N9K340HCTJL)
- [🦝 簡単画面文字起こし](docs/easy-screen-transcription/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9N5ZFFLW5B63)
- [🐒 簡単アプリキャプチャー](docs/easy-app-capture/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9N1TQXV74GBW)
- [🐱 簡単痕跡チェッカー](docs/easy-trace-checker/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9MT0VGL0TMB1)
- [🦅 簡単サービス診断](docs/easy-service-diagnosis/index.md) — [Microsoft Store](https://apps.microsoft.com/detail/9MXT54R13D17)

## 画像の置き方

画像はBase64で埋め込まず、各アプリフォルダの `images/` にファイルとして置き、相対パスで参照します。

```markdown
![画面例](images/example.png)
```

空の `images/` フォルダはGitHubに上がらないため、各フォルダに `.gitkeep` を置いてあります。実画像を追加したら `.gitkeep` は残したままで問題ありません。

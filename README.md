# Obsidian Link Redirector

HTTPSリンクをObsidian URIへ変換する静的リダイレクター。

```text
https://tj-desu.github.io/obsidian-link/?vault=Rei%20Main%20Vault&file=PATH
```

ノート本文は保持・送信しない。URLクエリのVault名とノートパスだけを端末上のJavaScriptで `obsidian://open` に変換する。

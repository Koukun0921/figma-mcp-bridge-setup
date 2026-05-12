# figma-mcp-bridge 導入手順

FigmaのPlugin API経由でデザインデータを取得するOSSのMCPサーバー。  
REST APIを経由しないためレート制限がなく、無料プランでも使い放題。

**GitHub:** https://github.com/gethopp/figma-mcp-bridge

---

## 前提条件

- Node.js（npxが使える状態）
- Figmaデスクトップアプリ
- Cursor

---

## STEP 1 ｜ CursorにMCPサーバーを追加する

Cursor の設定を開く。

```
Cursor → Settings → Cursor Settings → Tools & MCPs → "+ Add new global MCP server"
```

以下のJSONを追加して保存する。

```json
{
  "mcpServers": {
    "figma-bridge": {
      "command": "npx",
      "args": ["-y", "@gethopp/figma-mcp-bridge"]
    }
  }
}
```

Cursorを再起動し、MCP一覧に「figma-bridge」が表示されていればOK。

> 初回のnpx実行時はパッケージのダウンロードが走るため数十秒かかる。2回目以降はキャッシュが効いて速い。

---

## STEP 2 ｜ FigmaにプラグインをImportする

GitHubのリリースページからプラグインをダウンロードする。

https://github.com/gethopp/figma-mcp-bridge/releases

ダウンロードしたフォルダ内の `manifest.json` を使ってFigmaに読み込む。

```
Figmaデスクトップアプリ
→ メニュー
→ Plugins
→ Development
→ Import plugin from manifest
→ manifest.json を選択
```

一度読み込めば以降はずっと使える。

---

## STEP 3 ｜ Cursorに不要なFigma MCPを無効化する

FigmaのMCPルートが複数ある場合、Cursorがどれを使うか毎回ブレて精度が落ちる。  
figma-bridge に一本化するため、他のFigma関連MCPをオフにする。

```
Cursor → Settings → Cursor Settings → Tools & MCPs
```

以下をトグルOFFにする。

| サーバー名                  | 備考                                             |
| --------------------------- | ------------------------------------------------ |
| Figma Desktop               | 公式デスクトップMCP（DevMode前提・REST API経由） |
| figma（Plugin MCP Servers） | 公式リモートMCP（REST API経由・レート制限あり）  |

figma-bridge のみONの状態にする。

---

## STEP 4 ｜ 動作確認

Figmaデスクトップアプリでコーディングしたいファイルを開く。

```
Plugins → Development → figma-mcp-bridge を起動
```

プラグインのUIが表示され、WebSocket接続が開始される（ws://localhost:1994/ws）。

Cursorのエージェントチャットで以下のように投げて、デザイン情報が返ってくればOK。

```
Figmaで現在開いているファイルのデザイン情報を取得して
```

---

## STEP 5 ｜ 毎回のコーディング時のフロー

1. Figmaデスクトップアプリでファイルを開く
2. コーディングしたいフレームを選択した状態にする
3. `Plugins → Development → figma-mcp-bridge` を起動する
4. Cursorに切り替えてコーディングルールのmdファイルと一緒に指示を出す

> プラグインを閉じると接続が切れるため、コーディング中はプラグインを起動したままにしておく。

---

## トラブルシューティング

| 症状                                         | 対処                                                                                               |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Cursorがfigma-bridgeを認識しない             | Cursorを再起動する                                                                                 |
| 接続エラーが出る                             | Figma側でプラグインが起動しているか確認する                                                        |
| ポート1994が競合する                         | 他のツールが同ポートを使っていないか確認する                                                       |
| 精度が低い                                   | Figmaで対象の親フレームを選択した状態でリクエストする                                              |
| プラグインが起動できない（閲覧シートの場合） | Figma無料プラン（Starterプラン）では動作確認済み。プロフェッショナルプランの閲覧シートでは使用不可 |

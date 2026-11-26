---
title: manifest.json の書き方
nav_order: 1
summary: 拡張機能の設定ファイル manifest.json の必須項目・よく使う項目・例
keywords: [manifest.json, マニフェスト, manifest_version, Manifest V3, MV3, permissions, host_permissions, background, service_worker, content_scripts, action, icons]
checked: 2026-11-26
verified: ネットのみ
thirdparty: []
source:
  - https://developer.chrome.com/docs/extensions/reference/manifest
---

# manifest.json の書き方

## 要点

- `manifest.json` は拡張機能のフォルダのいちばん上に置く設定ファイル。拡張機能の名前・版・使う権限・読みこむファイルなどを JSON で書く
- 必ず要るのは `manifest_version`・`name`・`version` の3つ。Chrome ウェブストアで公開するなら `description` と `icons` も要る
- 今の版は **Manifest V3**(`"manifest_version": 3`)。新しく作るときは V3 で書く

## いちばん小さい例

公式リファレンスに載っている例です。

```json
{
  "manifest_version": 3,
  "name": "Minimal Manifest",
  "version": "1.0.0",
  "description": "A basic example extension with only required keys",
  "icons": {
    "48": "images/icon-48.png",
    "128": "images/icon-128.png"
  }
}
```

- `icons` に書いた画像ファイルは、実際にフォルダに置いておく(パスは `manifest.json` からの相対パス)
- JSON なので、**コメントは書けない**。最後の項目のあとにカンマを付けるのもだめ

## 項目の分類

公式リファレンスでは、項目を次のように分けています。

| 分類 | 項目 |
|---|---|
| 拡張機能に必須 | `manifest_version`、`name`、`version` |
| Chrome ウェブストアで必須 | `description`、`icons` |
| 任意(よく使うもの) | `action`、`background`、`content_scripts`、`permissions`、`host_permissions`、`optional_permissions`、`optional_host_permissions`、`options_page` / `options_ui`、`side_panel`、`commands`、`web_accessible_resources`、`content_security_policy`、`default_locale`、`short_name`、`version_name`、`minimum_chrome_version` |
| 任意(そのほか) | `chrome_settings_overrides`、`chrome_url_overrides`、`cross_origin_embedder_policy`、`cross_origin_opener_policy`、`declarative_net_request`、`devtools_page`、`export`、`externally_connectable`、`homepage_url`、`import`、`incognito`、`key`、`mime_types_handler`、`oauth2`、`omnibox`、`requirements`、`sandbox`、`storage`、`tts_engine`、`update_url` |
| ChromeOS だけ | `file_browser_handlers`、`file_handlers`、`file_system_provider_capabilities`、`input_components` |

## よく使う項目

### 基本の情報

| 項目 | 内容 |
|---|---|
| `manifest_version` | マニフェストの版。今は `3` |
| `name` | 拡張機能の名前。拡張機能の管理画面やウェブストアに出る |
| `short_name` | 名前が長いときの短い名前(場所が狭いところで使われる) |
| `version` | 拡張機能の版。`1.0.0` のように、ドットで区切った数字(最大4つ)。更新するたびに上げる |
| `version_name` | 表示用の版の名前(`1.0 beta` など)。書くと `version` の代わりに表示される |
| `description` | 説明文 |
| `icons` | アイコン。大きさ(px)をキーにして画像のパスを書く。よく使うのは 16・32・48・128 |

### ツールバーのボタン(`action`)

```json
"action": {
  "default_popup": "popup.html",
  "default_title": "クリックして開く",
  "default_icon": {
    "16": "images/icon-16.png",
    "32": "images/icon-32.png"
  }
}
```

- `default_popup` を書くと、ボタンを押したときにその HTML がポップアップで開く
- 書かないと、ボタンを押したときに `chrome.action.onClicked` のイベントが起きる(バックグラウンドで受けとる)
- Manifest V2 の `browser_action` と `page_action` は、V3 では `action` にまとまった

### バックグラウンド(`background`)

```json
"background": {
  "service_worker": "background.js",
  "type": "module"
}
```

- V3 では **service worker** で動く。ずっと動き続けるのではなく、イベントがあるときだけ起きて、しばらく何もないと止まる
- そのため、グローバル変数に値を入れておいても、止まったときに消える。残したい値は `chrome.storage` に保存する
- `"type": "module"` を付けると `import` が使える
- V2 の `background.page` や `background.scripts`(ずっと動くページ)は V3 では使えない

### ページの中で動くスクリプト(`content_scripts`)

```json
"content_scripts": [
  {
    "matches": ["https://*.example.com/*"],
    "js": ["content.js"],
    "css": ["content.css"],
    "run_at": "document_idle"
  }
]
```

- `matches` に合うページを開いたときに、`js` と `css` がそのページに入る
- `run_at` は入れるタイミング。`document_start`・`document_end`・`document_idle`(書かないときは `document_idle`)
- コンテンツスクリプトからは、使える `chrome.*` の API が限られる。できないことはバックグラウンドにメッセージを送って頼む
- `matches` の書き方と、サイトを絞るべき理由は [02-content-scripts-matches.md](02-content-scripts-matches.md) を見る

### 権限(`permissions`・`host_permissions`)

```json
"permissions": ["storage", "tabs", "scripting"],
"host_permissions": ["https://*.example.com/*"]
```

- `permissions` は使う API の権限(`storage`・`tabs`・`alarms`・`contextMenus` など)
- `host_permissions` はアクセスするサイト(URL のパターン)。V3 では `permissions` から分かれた
- `optional_permissions`・`optional_host_permissions` に書いた権限は、インストールのときではなく、あとで `chrome.permissions.request()` で求められる
- 権限を増やしすぎると、インストールのときの警告が大きくなり、ウェブストアの審査でも理由を聞かれやすい。**使うものだけ**書く
- 開いているタブに、ユーザーが操作したときだけアクセスしたいなら、`host_permissions` の代わりに `activeTab` 権限が使える

### そのほか

| 項目 | 内容 |
|---|---|
| `options_page` / `options_ui` | 設定画面。`options_ui` は `{"page": "options.html", "open_in_tab": false}` のように書くと、管理画面の中に出る |
| `side_panel` | サイドパネルに出す HTML(`{"default_path": "sidepanel.html"}`)。`sidePanel` 権限も要る |
| `commands` | キーボードショートカット |
| `web_accessible_resources` | ウェブページから読める拡張機能内のファイル(画像など)。どのサイトから読めるかを `matches` で決める |
| `default_locale` | 多言語対応するときの既定の言語(`_locales/` フォルダを使う) |
| `minimum_chrome_version` | 動く Chrome の最低の版 |

## Manifest V2 から V3 へのおもな違い

| V2 | V3 |
|---|---|
| `"manifest_version": 2` | `"manifest_version": 3` |
| `browser_action` / `page_action` | `action` |
| `background.page` / `background.scripts`(ずっと動く) | `background.service_worker`(必要なときだけ動く) |
| サイトの権限も `permissions` に書く | サイトの権限は `host_permissions` |
| `web_accessible_resources` はファイルの一覧 | ファイルと、読めるサイト(`matches`)の組で書く |
| 外部のスクリプトを読みこんで実行できた | 拡張機能に入れたコードしか実行できない |

- Chrome では Manifest V2 の拡張機能はサポートが終わる方向で、順に動かなくなっている。どの版の Chrome で何が止まったかは、この記事では未確認。公式の情報を確認する

## メモ

- `manifest.json` を書きかえたら、`chrome://extensions` で拡張機能の「再読み込み」ボタンを押す。書きかえただけでは反映されない
- 書き方がまちがっていると、読みこむときに `chrome://extensions` にエラーが出る。知らない項目は、エラーではなく警告になることが多い(未確認)
- この記事は公式リファレンスをもとに書いた。実機ではまだ確かめていない

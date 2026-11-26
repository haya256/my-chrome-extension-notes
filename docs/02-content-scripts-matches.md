---
title: content_scripts の matches の書き方
nav_order: 2
summary: コンテンツスクリプトを動かすページの指定。*://*/* の範囲、サイトを絞る理由と方法、JS での URL の判定
keywords: [content_scripts, コンテンツスクリプト, matches, マッチパターン, match patterns, "*://*/*", "<all_urls>", exclude_matches, all_frames, host_permissions, optional_host_permissions, activeTab, scripting, registerContentScripts, executeScript, startsWith, location.href, SPA]
checked: 2026-11-26
verified: ネットのみ
thirdparty: []
source:
  - https://developer.chrome.com/docs/extensions/develop/concepts/match-patterns
  - https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts
  - https://developer.chrome.com/docs/extensions/reference/manifest/content-scripts
  - Claude Code との会話でまとめた内容(「パターンの書き方」の節のほかは、公式ドキュメント・実機では未確認)
---

# content_scripts の matches の書き方

## 要点

- `*://*/*` は「すべての URL」ではなく、**`http://` と `https://` のページだけ**に合う。`file://` や `chrome://` のページなどでは動かない
- 動かしたいサイトが決まっているなら、`*://*/*` を使わず、**そのサイトだけを `matches` に書く**。インストールのときの警告・審査・むだな読みこみ・安全面のどれにもよい
- `*://*/*` にして JS の中で URL を調べる方法では、警告や読みこみの問題は残る。`matches` でサイトを絞り、JS の条件は細かい判定の補いに使う

`manifest.json` 全体の書き方は [01-manifest.md](01-manifest.md) を見てください。

## `*://*/*` の意味

| 部分 | 意味 |
|---|---|
| `*://` | スキーム。`*` は **http と https だけ**に合う |
| `*`(ホスト) | どのホストにも合う |
| `/*` | どのパスにも合う |

`<all_urls>` は `file://` なども含むので、`*://*/*` より広い指定です。

### `*://*/*` でも動かないところ

- **`file://`**(手元の HTML ファイルなど)
  - `*` には含まれない
  - 動かすには `matches` に `file:///*` か `<all_urls>` を書く
  - そのうえで、ユーザーが拡張機能の詳細画面で「ファイルの URL へのアクセスを許可する」をオンにする必要がある
- **`chrome://` のページ**(設定画面、`chrome://extensions` など)。どう書いてもコンテンツスクリプトは入らない
- **Chrome ウェブストアのページ**。拡張機能は入れない決まり
- **ほかの拡張機能のページ**(`chrome-extension://...`)
- **`about:blank` などの iframe**。`match_about_blank`(または `match_origin_as_fallback`)が要る

### ほかの注意点

- **iframe の中では動かない**。書かないときは、いちばん上のページ(トップフレーム)だけで動く。iframe の中でも動かすには `"all_frames": true` を付ける
- **インストール前から開いていたタブでは動かない**。そのタブを再読み込みするまで、スクリプトは入らない
- **ユーザーが範囲をしぼれる**。拡張機能の詳細画面の「サイトへのアクセス」で、「クリック時のみ」や「特定のサイトのみ」に変えられる
- **インストール時に強い警告が出る**。「すべてのウェブサイト上にある自分のデータの読み取りと変更」と出る

## パターンの書き方(どこまで指定できるか)

この節は、公式の「Match patterns」と「Content scripts」のページで確かめた内容です(2026-11-26)。公式に書いていないことは「公式に記載なし」としています。

形は `<スキーム>://<ホスト>:<ポート>/<パス>` です。

### スキーム

- 書けるのは `http`・`https`・`file`・`*` の4つ
- `*` は **`http` か `https` だけ**に合う(公式に明記)
- `file:///` のように、`file` はスラッシュが3つ。ユーザーが手動でアクセスを許可する必要がある
- `ws`・`wss` が `*` に含まれるかは、公式に記載なし

### ホスト

- `www.example.com`・`*.example.com`・`*` の形で書く
- `*` は**先頭か、`*` だけ**のときに使え、後ろには `.` か `/` が続く必要がある。`www.*.com` は書けない
- トップレベルドメインの `*`(`example.*` など)は使えない(公式に明記)
- 大文字・小文字を区別するかは、公式に記載なし

### ポート

- ポートは書いても書かなくてもよい。**書かないと、すべてのポートに合う**(`:*` と同じ)
- 例: `http://localhost/*` は、どのポートの localhost にも合う
- `http://localhost:8080/*` のようにポートを決めて書く例は、公式にはない(形としては書けるはず)

### パス

サブディレクトリだけでなく、ファイル名まで書ける。`*` はパスの途中にも置け、`/` をまたいで合う(公式の例から分かる)。

| パターン | 合う URL の例(公式の例) |
|---|---|
| `https://*/foo*` | `https://example.com/foo/bar.html`、`https://www.google.com/foo` |
| `https://*.google.com/foo*bar` | `https://www.google.com/foo/baz/bar`、`https://docs.google.com/foobar` |
| `file:///foo*` | `file:///foo/bar.html`、`file:///foo` |
| `*://mail.google.com/*` | http でも https でも mail.google.com のページ |

- `*` のほかに使える記号(1文字だけに合う `?` や正規表現)は、パターンの説明に出てこない
- **パラメータ(`?a=1`)をパターンで比べられるか、`#` 以降を比べられるかは、公式に記載なし**。使うなら実機で確かめる。確実に判定したいなら、下の `include_globs` か JS の中で調べる
- パスの大文字・小文字を区別するかは、公式に記載なし

### `<all_urls>`

公式には「許可されたスキームで始まるすべての URL に合う」とある。どのスキームが含まれるかの一覧は、公式に記載なし。

### もっと細かく絞る: `include_globs` / `exclude_globs`

- `matches` に合ったページを、さらに絞るための項目。**`matches` のあとに使われる**
- URL 全体に対して比べる。`*` は「何文字でも(0文字も)」、`?` は「1文字」に合う
- 例: `https://???.example.com/foo/*` は `https://www.example.com/foo/bar` に合い、`https://www.example.com/foo` には合わない
- スクリプトが入るのは、次の条件をすべて満たすとき
  - `matches` のどれかに合う
  - `include_globs` のどれかに合う(書いたとき)
  - `exclude_matches` と `exclude_globs` のどれにも合わない
- `matches` は必須なので、`exclude_matches`・`include_globs`・`exclude_globs` は**範囲を絞ることしかできない**

### 権限はパスを見ない

- 公式に「ホストの権限では、パスは必須だが無視される。慣例として `/*` を使う」とある
- これは `host_permissions` の話。`content_scripts` の `matches` でパスを絞ったときに、インストールの警告がサイト単位になるかは、公式のこれらのページには記載なし(未確認)

### そのほかの既定値(公式で確認)

| 項目 | 既定値 |
|---|---|
| `all_frames` | `false`(いちばん上のフレームだけ) |
| `match_about_blank` | `false` |
| `match_origin_as_fallback` | `false`。使うときは、パスを `*` にする必要がある |
| `run_at` | `document_idle` |
| `world` | `ISOLATED` |

## 特定のサイトで動かしたいなら `*://*/*` は避ける

| 理由 | 中身 |
|---|---|
| 警告が強くなる | インストール時に「すべてのウェブサイト上にある自分のデータの読み取りと変更」と出て、ユーザーが不安になる |
| 審査で止まりやすい | Chrome ウェブストアは「必要最小限の権限」を求める。広すぎると、理由の説明や修正を求められやすい |
| 処理がむだになる | 関係ないページでも、ページを開くたびにスクリプトが読みこまれる |
| ほかのサイトを壊すおそれ | CSS やスクリプトが関係ないサイトに入り、表示や動きが崩れることがある |
| 安全面 | 拡張機能に穴があったとき、被害がすべてのサイトに広がる |

`*://*/*` がふさわしいのは、すべてのサイトで動くこと自体が目的の拡張機能です(広告ブロック、翻訳、パスワード管理、ページ全体の文字の大きさを変えるものなど)。

## サイトを絞る方法

### 1. 動かしたいサイトだけを書く(基本)

```json
"content_scripts": [
  {
    "matches": [
      "https://www.example.com/*",
      "https://*.example.org/app/*"
    ],
    "js": ["content.js"]
  }
]
```

- `matches` には複数のパターンを並べられる
- `https://*.example.com/*` と書くと、サブドメインも含む
- ページの種類まで絞りたいときは、パスも書く(例: `/app/*`)

### 2. 一部だけ除く

`exclude_matches` を使うと、`matches` に合ったページから一部を除ける。もっと細かく絞るなら `include_globs` / `exclude_globs`(上の「パターンの書き方」)。

### 3. 動かしたいサイトがあとで決まるとき

ユーザーが設定でサイトを選ぶ拡張機能の場合。

1. `manifest.json` の `optional_host_permissions` に、求める可能性のあるサイトを書く(全サイトなら `*://*/*`)
2. ユーザーがサイトを選んだら、`chrome.permissions.request()` でそのサイトの権限だけを求める
3. `chrome.scripting.registerContentScripts()` で、そのサイト用のコンテンツスクリプトをあとから登録する

こうすると、インストールのときには強い警告が出ない。

### 4. ボタンを押したときだけ動かす

`activeTab` と `scripting` の権限を使う。ユーザーがツールバーのボタンを押したときに、`chrome.scripting.executeScript()` で開いているタブにスクリプトを入れる。サイトの権限がいらず、警告もほとんど出ない。

## JS の中で URL を調べる方法について

`matches` を `*://*/*` にして、読みこんだ JS の中で `window.location.href.startsWith(...)` で URL を調べ、条件に合うときだけ処理する方法もある。動きはするが、それだけでは足りない。

### 残る問題

| 問題 | 残るか |
|---|---|
| インストールのときの強い警告 | **残る**。警告は `matches` の書き方で決まる |
| ウェブストアの審査で聞かれやすい | **残る** |
| 関係ないページでもスクリプトが読みこまれる | **残る**。処理はしなくても、読みこみの負担はある |
| ほかのサイトを壊すおそれ | 減る(中身の処理を止めるため)。ただし `css` に書いた CSS は条件に関係なく入る |
| 安全面の影響範囲 | **残る**。すべてのページに入れる権限を持ったまま |

### `startsWith` で起きやすいまちがい

```js
// まちがいやすい例
if (window.location.href.startsWith("https://example.com")) { ... }
```

この書き方だと、次のような別のサイトにも合ってしまう。

- `https://example.com.evil.net/`
- `https://example.community/`

URL を分けて、ホスト名をきっちり比べるほうが安全。

```js
const url = new URL(location.href);
if (url.hostname === "example.com" && url.pathname.startsWith("/app/")) { ... }
```

### SPA では、ページを開いたときの1回だけでは足りない

SPA は、ページを読み直さずに URL だけが変わるサイト(YouTube や X など)。

- コンテンツスクリプトが動くのは、最初にページを読みこんだときだけ
- そのため、開いたときの URL を1回確かめるだけでは、あとで条件に合うページに移っても処理が始まらない
- URL が変わるのを見張る必要がある。たとえば、Navigation API の `navigation.addEventListener("navigate", …)` や、DOM の変化を見る `MutationObserver` を使う

### おすすめの分け方

- **`matches`**: サイト(ドメイン)を絞る。警告と読みこむ範囲は、ここで決まる
- **JS の中**: `matches` では書けない細かい条件を確かめる。たとえば、クエリ文字列、SPA の中での画面の切りかわり、ページの中身

## メモ

- 「パターンの書き方」の節は公式ドキュメントで確かめた。それ以外の節は Claude Code との会話をもとにまとめたもので、公式ドキュメントでも実機でもまだ確かめていない
- `chrome://` のページや Chrome ウェブストアで動かないことは、読んだ公式の3つのページには書かれていなかった(未確認)
- 特に未確認なのは、警告の文言(Chrome の版や言語の設定で変わるかもしれない)、パラメータ・`#` 以降をパターンで比べられるか、大文字・小文字の区別、`ws://` などが `*` に含まれるか

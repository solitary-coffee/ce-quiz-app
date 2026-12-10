# 臨床工学技士国家試験 過去問演習（非公式）

第2種ME技術実力検定サイト（me2-quiz-app）を土台にした、臨床工学技士国家試験の過去問演習サイトです。

## 構成

```text
public/            … 公開されるファイルはここだけ（Cloudflare Pages の出力フォルダ）
  index.html
  CHANGELOG.md     … 画面の「更新履歴」で読み込む
  Date/Ques/       … 問題データ（<回>_am.json / <回>_pm.json と exams_index.json）
  Date/img/        … 図のページ画像
  assets/
functions/         … Pages Functions（/api/*、メンテナンス判定）
tests/             … node --test tests/*.test.*
```

## 組合せ問題のデータ形式

```json
{
  "stem": "二類感染症はどれか。",
  "format": "combo",
  "items": [{ "label": "a", "text": "…" }, { "label": "b", "text": "…" }],
  "choices": ["a b c", "a b e", "a d e", "b c d", "c d e"],
  "choiceCombos": [["a","b","c"], ["a","b","e"], ["a","d","e"], ["b","c","d"], ["c","d","e"]],
  "correct": [1],
  "field": "med"
}
```

- `allCorrect: true` … 採点除外（全員正解扱い）。`multipleAccepted: true` … 複数の番号が正解。
- `field` … 分野（med / elec / info / physics / measure / treat / support / safety）。
- `explanationPending: true` … 解説の作り直し待ち。

## 公開（承認を得てから）

- Cloudflare Pages プロジェクト `ce-quiz-app`（ME2 の `me2-json-quiz` とは別）。
- KV は国試版専用のものを作り、変数名 `ME2_PROGRESS` で紐付ける（ME2 の KV を使わない）。
- Secret：`AUTH_PEPPER`（未設定だとログインできない）、`ME2_DEV_ID`・`ME2_DEV_PASSWORD_HASH`、`GITHUB_TOKEN`、`OPENAI_API_KEY`（AI解説を使う場合）。

## 注意

学習支援を目的とした非公式サイトです。問題文・正答は原本資料で確認してください。

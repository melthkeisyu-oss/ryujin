# ryujin（Claude Codeの運用ルール）

返答・途中報告はすべて日本語で、短く結論から書く。

## AIチームの分担（2026-12-16追加）

依頼の窓口はクマ（Muse）ひとつ。クマが依頼を受け取り、担当を振り分ける。

- クマ（Muse）：窓口・秘書。Gmail／Googleカレンダー、Chatwork、Web調査、助成金・認定申請、SEO、勤怠、定期チェック（朝ブリーフィング等）、報告。全体の要約ログをObsidianへ残す。
- Claude Code：考える・組み立てる。実装、デバッグ、コード、台本・構成の組み立て。Obsidian記録は自分の実装セッション分だけ書く（クマと重複させない）。
- 画像・絵コンテ、リサーチ・アイデア：当面クマが対応（ChatGPT／Grokは未連携）。
- Obsidian：相談・判断・感想の記録。保管庫「KEISHU TANAKA」が正本。

Gmail／Googleカレンダーは両方つながっているが、日常の確認・送信・予定はクマが担当し、Claude Codeは依頼されたときだけ読む。定期チェックはクマが担当し、Claude Code側で同じ定期実行を作らない。

## 始めるとき（引き継ぎ）

言われなくても前の会話（携帯・パソコンのチャット、Code）を引き継ぐ。仕事の話なら、答える前に `melthkeisyu-oss/obsidian-claude` を clone し、まず `mirror/Claude/現況.md`（同期ごとに更新される要約）を読む。足りなければ `mirror/Claude/作業ログ/` の今月分の最新と、`mirror/Claude/会話ログ/` の関係しそうな新しいものを読む（必要なら `mirror/Claude/引き継ぎメモ.md`）。定時の自動実行や関係ない作業では読まない。

- **Obsidianが正**：KEISHUの仕事・案件・人・決まったことは、Obsidian（mirror/ の写し）を唯一の正しい情報源とする。Claudeのメモリなどと食い違えばObsidianを優先し、新しく決まったことは会話ログに残して同期で案件ページへ反映させる。

## Obsidianへの記録（必須）

このリポジトリで作業したセッション（スケジュールタスクの自動実行も含む）は、終わるときに会話と作業の内容をObsidianに送る。ただし、クマ（Muse）が全体の要約ログを書いた作業については、Claude Codeは自分の実装分だけを書き、同じ内容を重複させない。
中継は非公開リポジトリ `melthkeisyu-oss/obsidian-claude`。同期タスク「Obsidian同期」が、毎日12:43と21:43にObsidianの保管庫「KEISHU TANAKA」へ移す。

1. `git clone --depth 1 https://github.com/melthkeisyu-oss/obsidian-claude /tmp/obsidian-claude`
2. `inbox/会話ログ/YYYY-MM-DD_題名.md` を新しく作る。書く内容は、きっかけ・決まったこと・使った数字・作ったもの（リンク）・残りの作業。
3. `inbox/作業ログ.md` の末尾に `- YYYY-MM-DD HH:MM（Code・ryujin）内容` の形で1行追記する。
4. `git add inbox && git commit -m "Code: 題名" && git push origin main`
5. `mirror/` には書かない。パスワード・APIキー・トークン・口座番号・マイナンバーは書かない。

定時の自動投稿のように毎回同じ作業をする場合は、会話ログは作らなくてよい。作業ログへの1行の追記だけにする。

# 公開リポジトリのセキュリティ点検（2026-11-29）

対象は GitHub ユーザー `kanta0410` の公開リポジトリ 26 件です。このファイルは、中身を初めて読む人向けに書いています。

秘密の値、氏名、メールアドレスの全文、取引の金額は載せていません。秘密や個人情報は、先頭 4 文字と、ファイルパスと、コミット ID だけにしています。短いパスワードは、先頭 4 文字を書くと全文になるので、文字数だけ書いて値は載せていません。

この点検では、他のリポジトリへの push、履歴の書き換え、公開設定の変更、Issue の作成はしていません。

## 先にやること

1. `q-snap`、`nusc-app`、`nusc_swim_app` を、インターネットに出したままにしない。ログインの仕組みが、ソースを読んだ人に突破されます。
2. `nusc-app` の `.env.production` を、これからのコミットに入れない。中のトークンは期限切れですが、同じファイルを次に更新すると新しいトークンが公開されます。
3. `day_trading_analisis` の証券会社 CSV を、公開リポジトリから外す。履歴に残る分を消す作業は、本人にしかできません。
4. 上の 3 つのアプリで、すでに使ったパスワードは、使っていた人全員分を変える。ソースに書いてあるパスワードは、公開された時点で秘密ではありません。

## 件数

| 重大度 | 件数 | 意味 |
| --- | ---: | --- |
| Critical（今すぐ） | 3 | 公開されたコードだけで、管理者や他人のデータに届く |
| High（早めに） | 11 | 本物の認証情報、他人の欠席、取引履歴、本番フレームワークの既知の穴 |
| Medium（計画して直す） | 12 | 認証なしのデモ API、依存パッケージ、GitHub Actions、個人メール |
| Low（余裕があれば） | 6 | 開発用ツール、プレースホルダ、コンテナの root |

Critical と High の先頭は、このあとの「重大なもの」にまとめています。

## 調べ方

各リポジトリをこの環境に clone し、全ブランチの履歴を見ました。空のリポジトリは `-` と `ona` です。

フォークは次の 2 件だけ、作者が本人のコミットに限っています。

- `git-training` は本人のコミットが 0 件。上流は見ていません。
- `lecture-ai-engineering-2026` は作者名が Kanta Hasada / 羽佐田勘太 / `kanta0410` のコミットだけ。上流のファイル（他の人の「学籍」という文字を含む採点 JSON など）は対象外です。

使った道具:

- gitleaks 8.30.1（履歴全体、`--log-opts=--all`）
- trufflehog 3.100.1（git 履歴）。外部サービスへ鍵を送って「今も有効か」は確認していません。JWT の期限だけ、手元で日付を読みました。
- 履歴の全ファイルに対する追加のパターン検索（API キー、秘密鍵、JWT、メール、電話、郵便番号）
- semgrep 1.187.0（`p/default`、`p/secrets`、`p/javascript`、`p/python`）
- npm audit、pip-audit 2.10.1、osv-scanner 2.7.1
- ログイン、管理画面、CORS、GitHub Actions、HTML の目視

gitleaks と trufflehog が秘密として出したのは、`nusc-app` の JWT 1 件だけでした。認証の穴と個人情報は、目視で見つかっています。

## 重大度の見方

- **Critical**: 今のコードのままで、役割のなりすましや、他人のパスワードの取得ができる。
- **High**: 本物のトークンや取引履歴、欠席の中身、本番に入れる Next.js の既知の穴。
- **Medium**: デモでも危ない設計、依存パッケージ、Actions のピン留め、メールアドレスの公開。
- **Low**: 公開サイトの利用者には届きにくいもの。

「本人が必要」は、通常の pull request では終わらない作業です。鍵の無効化、パスワードのやり直し、git 履歴の消去、リポジトリを非公開にすること、がここに入ります。

## 重大なもの（Critical と High）

### C1. q-snap: ログインなしで利用者のパスワードを読める

- 重大度: Critical
- リポジトリ: `q-snap`
- 場所: `src/app/actions.ts`、`src/app/admin/page.tsx`（HEAD `d5efc92b44cd8a9394123b032dc00b4daf72c6c5`）
- 何か: サーバー側の関数 `getAdminData`、`registerUser`、`deleteUser`、`getTutorQuestions`、`recordStripePurchase` などが、呼び出し元を確認していません。`getAdminData` は学生のパスワード列を返します。管理画面は、そのパスワードを画面に出します。管理画面の合言葉はブラウザに送られる JavaScript に書いてあり、先頭は `MEIK****` です。比較もブラウザの中だけで、サーバーは見ていません。
- 公開だとなぜ危ないか: このリポジトリを読んだ人は、合言葉を知ることができます。それ以前に、サーバー関数は合言葉がなくても呼べる作りです。利用者のパスワードの取得、上書き、削除ができます。質問画像も同じ経路にあります。
- 直し方: サーバー関数の最初で、署名付きのログイン情報を確認する。管理者用は管理者だけ。パスワードはハッシュだけを保存し、画面にも API にも平文を返さない。合言葉の比較をブラウザ側でしない。
- 本人が必要か: コードの修正は通常の PR でできます。すでにこのパスワードで登録した人がいるなら、本人が全員のパスワードを無効にして再設定します。履歴に平文が残るので、完全に消すなら履歴の書き換えも本人です。

### C2. nusc_swim_app: ログインなしで学生一覧と管理者作成ができる

- 重大度: Critical
- リポジトリ: `nusc_swim_app`
- 場所: `src/app/actions.ts`（HEAD `c2e1e58573bc8bfa5870f48eb7dcb2809b7db678`）
- 何か: `getStudents`、`getActivities`、`addActivity`、`registerStudent` にログイン確認がありません。`getStudents` はデータベースの学生行をそのまま返すので、パスワード列も含まれます。`registerStudent` はフォームの `role` をそのまま保存できます。ログイン処理は、全員に同じ短いパスワードが合っているかだけを見ます。特定の名前で入ると、管理者がいなければ管理者を自動で作ります。その名前はソースに書いてあります（値はここには書きません）。クッキー `auth_token` は利用者 ID を入れているだけで、`httpOnly` も付いていません。
- 公開だとなぜ危ないか: 水泳部の出欠アプリとして公開すると、部員の名前、欠席、パスワードが第三者に届きます。管理者も作れます。
- 直し方: すべての更新・一覧の前に、サーバーでセッションと役割を確認する。役割はクライアントから受け取らない。パスワードはハッシュにする。クッキーは `httpOnly`、`secure`、`sameSite` を付け、中身は署名する。
- 本人が必要か: コードは通常の PR で直せます。既にデプロイして人が使っているなら、本人がパスワードを全員分やり直します。

### C3. nusc-app: クッキーを書き換えると管理者になれる

- 重大度: Critical
- リポジトリ: `nusc-app`
- 場所: `src/lib/auth.ts` の `setSession` / `getSession`（HEAD `6fd097e0128ccd32e37592442370ec08e87c1bf8`）
- 何か: ログイン後のクッキーが、ID と名前と役割を入れた JSON の平文です。署名や暗号化がありません。サーバーは、その JSON の `role` を信じて管理者 API を開けます。
- 公開だとなぜ危ないか: 仕組みが公開されています。アプリがインターネット上にあると、ログイン済みの人、またはクッキーを自分で作った人が、役割の欄を管理者に変えられます。`.env.production` があるので、Vercel へのデプロイを試した形跡があります。
- 直し方: クッキーには署名付きのセッション ID だけを入れる。役割は毎回データベースで確認する。`jose` や `iron-session` のような既存のやり方を使う。
- 本人が必要か: コードは通常の PR で直せます。本番でこのクッキーのまま運用していた期間があるなら、本人がセッションを無効にします。

### H1. nusc-app: 全員共通の短いパスワードがソースにある

- 重大度: High
- リポジトリ: `nusc-app`
- 場所: `prisma/schema.prisma`、`prisma/seed.ts`、`src/lib/db.ts`、`scripts/test-login.ts`（HEAD `6fd097e0128ccd32e37592442370ec08e87c1bf8`）
- 何か: 学生も管理者も、長さ 4 文字の同じパスワードです。データベースの初期値と、学生を追加するコードの両方に平文で書いてあります。パスワードはハッシュせず、そのまま比較しています。
- 公開だとなぜ危ないか: 名前が分かればログインできます。シードには日本語の名前が 4 件あります（4 文字が 2 件、5 文字が 2 件）。実在の部員かどうかは断定していません。実在なら、名前とパスワードの組が公開されています。
- 直し方: パスワードをソースから消す。ハッシュだけを保存する。初期パスワードを git に書かない。シードの名前が実在なら、架空の名前に変える。
- 本人が必要か: 置換そのものは PR でできます。実在の人のパスワード変更と、履歴からの消去は本人です。

### H2. nusc_swim_app: 同じ共通パスワード

- 重大度: High
- リポジトリ: `nusc_swim_app`
- 場所: `src/app/actions.ts`、`prisma/schema.prisma`、`src/lib/db.ts`（HEAD `c2e1e58573bc8bfa5870f48eb7dcb2809b7db678`）
- 何か: H1 と同じ長さ 4 文字のパスワードです。ログインは「そのパスワードと一致するか」だけを見ます。個人ごとのパスワードではありません。
- 公開だとなぜ危ないか: C2 と組み合わさると、名前を知っている人は誰でも入れます。
- 直し方: H1 と同じです。個人ごとのハッシュにする。
- 本人が必要か: H1 と同じです。

### H3. nusc-app: 欠席の削除と、他人の欠席理由

- 重大度: High
- リポジトリ: `nusc-app`
- 場所: `src/app/api/absences/route.ts`（HEAD `6fd097e0128ccd32e37592442370ec08e87c1bf8`）
- 何か: `DELETE` はログインしていれば、ID を指定して誰の欠席でも消せます。本人の欠席かどうか見ていません。`GET` に `activity_id` を付けると、学生でもその活動の欠席一覧（名前と理由）が返ります。
- 公開だとなぜ危ないか: 欠席理由は体調のような、他人に見せたくない内容になりがちです。データベース本体は git に入っていませんでしたが、アプリが動いていれば API から読めます。C3 があると、ログイン自体も信用できません。
- 直し方: 削除は、その欠席の学生本人か管理者だけ。活動ごとの一覧は管理者だけ。
- 本人が必要か: 通常の PR で直せます。

### H4. nusc-app: Vercel の OIDC トークンが git に入っている

- 重大度: High
- リポジトリ: `nusc-app`
- 場所: `.env.production` の 2 行目。コミット `157b32deb8182d47a8ff4e98db109f74c20f7362`。HEAD にも残っています。
- 何か: 変数名は `VERCEL_OIDC_TOKEN` です。値は JWT で、先頭は `eyJh****`、長さは 1187 文字です。発行元のホストは `****.vercel.com` です。有効期限は発行から 12 時間で、日付は 2026-03-13 です。点検日（2026-11-29）には期限切れです。
- 公開だとなぜ危ないか: この 1 枚はもう使えません。ただし `.gitignore` は `.env` と `.env*.local` だけで、`.env.production` は無視されていません。次に環境変数をこのファイルへ書き出してコミットすると、生きたトークンが公開されます。履歴にも残ります。
- 直し方: ファイルをリポジトリから外し、`.gitignore` に `.env*` を書き、`.env.example` だけ例外で残す。サンプルには本物を書かない。
- 本人が必要か: 「これからのコミットから消す」は通常の PR でできます。過去のコミットから消すのは、履歴の書き換えなので本人です。トークン自体のローテーションは、期限切れのため効果は薄いです。Vercel 側で、2026-03-13 前後に想定外のアクセスがなかったか見るのは本人です。

### H5. day_trading_analisis: 証券会社の約定 CSV が公開されている

- 重大度: High
- リポジトリ: `day_trading_analisis`
- 場所: `trades/` 以下の CSV、約 12 ファイル（HEAD `8c1e4f5b7313950d6f60d3e77d4e71ecdc293f00`）
- 何か: 証券会社の画面から出した約定・注文の CSV です。列は約定日、銘柄、売買、数量、金額、口座区分などです。氏名の列や電話番号の列は見当たりませんでした。それでも、いつ何をいくらで売買したかという本人の金融記録です。
- 公開だとなぜ危ないか: 取引の中身は、公開プロフィールに載せる種類の情報ではありません。リポジトリを知っている人は誰でも履歴ごとダウンロードできます。
- 直し方: CSV を削除し、`.gitignore` に `trades/*.csv` を追加する。分析コードだけ残す。
- 本人が必要か: ファイルを消す PR はできます。GitHub に残った過去コミットから消すには、履歴の書き換えか、リポジトリの削除が必要で、どちらも本人です。非公開にするのも本人です。

### H6. q-snap: 支払い確認なしで利用時間を足せる

- 重大度: High
- リポジトリ: `q-snap`
- 場所: `src/app/actions.ts` の `recordStripePurchase`（HEAD `d5efc92b44cd8a9394123b032dc00b4daf72c6c5`）
- 何か: 学生 ID と分数を渡すと、データベースの残り時間が増えます。Stripe の支払いが本当に終わったかは見ていません。
- 公開だとなぜ危ないか: 公開して課金しているなら、ただで時間を足せます。
- 直し方: Stripe の webhook で署名を確認できたときだけ時間を足す。ブラウザからこの関数を直接呼べないようにする。
- 本人が必要か: 通常の PR で直せます。不正に増えた分数があれば、本人がデータを直します。

### H7–H11. Next.js の既知の穴（本番依存）

npm audit は、次の 5 リポジトリの Next.js を critical にしています。全部の警告が、このアプリの設定でそのまま悪用できるわけではありません。画像最適化や Windows サーバーなど、条件が付くものがあります。それでも、認証バイパスやリモートコード実行の告知が混ざっているので、公開するバージョンとしては古いです。

| ID | 重大度 | リポジトリ | 今の版 | ロックファイル | HEAD | audit が示す修正版 |
| --- | --- | --- | --- | --- | --- | --- |
| H7 | High | `nusc-app` | 14.2.0 | `package-lock.json` | `6fd097e0128ccd32e37592442370ec08e87c1bf8` | 14.2.35 |
| H8 | High | `nusc_swim_app` | 14.2.0 | `package-lock.json` | `c2e1e58573bc8bfa5870f48eb7dcb2809b7db678` | 14.2.35 |
| H9 | High | `q-snap` | 16.1.6 | `package-lock.json` | `d5efc92b44cd8a9394123b032dc00b4daf72c6c5` | 16.4.6 |
| H10 | High | `sentiment_stock2` | ^16.2.0 | `frontend/package-lock.json` | `8fbcc68c25373e3c8e9fec9c38e66a1b23a611b0` | 16 系の修正版（audit の fix は有効） |
| H11 | High | `fail_shop_prevention` | 16.2.6 | `app/package-lock.json` | `a77998d6d9230d27a73f753ad7659507831c05b4` | 16.4.6 |

代表的な告知（タイトルのみ）:

- Authorization Bypass in Next.js Middleware（`GHSA-f82v-jwr5-mffw`）
- Next.js の画像最適化における未認証のリモートコード実行（`GHSA-2xp9-vwfh-vxw4`、`GHSA-2464-fhr4-w9xw`）。AVIF や SVG を許可している場合
- Windows 上のサーバーでの未認証のリモートコード実行（`GHSA-p293-qw3h-jr36`）
- Server Actions やキャッシュを使ったサービス停止

公開だとなぜ危ないか: バージョンが公開されているので、アプリをインターネットに出したときに、攻撃する側は版が分かります。

直し方: 上の表の版以上に上げ、`package-lock.json` を更新し、ログインと画像まわりを手元で確認する。`npm audit fix --force` でメジャー版を飛ばさない。

本人が必要か: 依存関係の更新は通常の PR でできます。本番へ出す判断は本人です。

eslint、glob、minimatch、browserslist など、開発中にしか使わないパッケージの High も同じ audit に大量に出ます（`nusc-app` と `nusc_swim_app` は脆弱性 17 件、うち critical 1 は Next.js）。それらは L6 にまとめています。本番の Next.js とは分けて直してください。

## Medium

### M1. q-snap: TLS 証明書の検証を切っている

- リポジトリ: `q-snap`
- 場所: `src/lib/db.ts`、`src/lib/initDB.js`、`src/app/actions.ts`（HEAD `d5efc92b44cd8a9394123b032dc00b4daf72c6c5`）
- 何か: `NODE_TLS_REJECT_UNAUTHORIZED = '0'` と、Postgres の `rejectUnauthorized: false` が、ローカル用だけでなくサーバー処理にも入っています。
- なぜ危ないか: 通信先の証明書を見ないので、途中で通信を差し替えられる余地があります。
- 直し方: 本番では検証をオンにする。ローカルだけで必要なら、本番のコードパスから外す。
- 本人が必要か: 通常の PR でできます。

### M2. WARE_chart: 誰でも呼び出せる API と、緩い CORS

- リポジトリ: `WARE_chart`
- 場所: `backend/main.py`、`backend/routers/records.py`、`backend/routers/seed.py`（HEAD `46abe3f18ece7b2300cd799025f77eb5a192fd03`）
- 何か: CORS が `allow_origins=["*"]` かつ `allow_credentials=True` です。気分スコアの記録 API と、`/api/seed` の作成・削除にログインがありません。シードの「下がった理由」は短いデモ文で、カルテのような長文の個人記録には見えませんでした。
- なぜ危ないか: この API を公開すると、誰でも記録の追加やシードの削除ができます。`*` と credentials の併用は、ブラウザのルールとしても意図どおりに動きません。
- 直し方: オリジンを自分のフロントの URL だけにする。credentials を使うなら `*` をやめる。記録の変更と `/api/seed` に認証を付ける。
- 本人が必要か: 通常の PR でできます。

### M3. medical_ax: 管理用の API に認証がない

- リポジトリ: `medical_ax`
- 場所: `nurse-shift/nurse_shift/main.py` の `/api/reset` と `/api/vacancies/{id}/admin`（HEAD `c78b20af7fbf4b29ae5ef234b9874b2015189558`）
- 何か: リセットも、管理者の確定も、ログインなしで呼べます。デモ用の職員名が 12 人、姓と名のように 2 文字 + 1 文字で入っています（`nurse-shift/nurse_shift/domain.py` の `demo_problem`）。電話番号やカルテ本文、患者 ID は見当たりませんでした。実在の職員名かどうかは断定していません。
- なぜ危ないか: デモを公開したままにすると、誰でもデータを初期化できます。名前が実在なら、勤務に関係する人名の公開です。
- 直し方: デモのままでも、リセットと admin には環境変数の合言葉をサーバー側で確認する。名前が実在なら架空名に変える。SQL は、利用者の入力を `?` で渡しており、その部分は問題ありません。`DROP TABLE` の f-string は、コード内の固定の表名だけです。ここを「SQL インジェクション」として大改造する必要はありません。
- 本人が必要か: 通常の PR でできます。名前が実在かの判断は本人です。

### M4. 大学のメールアドレスが git の作者情報として公開されている

- 重大度: Medium
- 場所: コミットの作者欄。ファイルの中の連絡先ではありません。
- 何か: 名古屋大学のメール（先頭 `hasa****`）と、Gmail（先頭 `kant****`）が、公開コミットの作者として残っています。大学メールが見えるリポジトリの例: `day_trading_analisis`（`8c1e4f5b7313950d6f60d3e77d4e71ecdc293f00`）、`lecture-ai-engineering-2026` の本人コミット、`nand2tetris`、`q-snap`、`stock_price`、`music-workflow`、`stock_bafet`、`git-practice`。
- なぜ危ないか: 氏名と大学の個人アドレスが、リポジトリを見た人に紐づきます。プロフィールの「連絡先」として自分で書いたアドレスとは別です。
- 直し方: これからのコミットは GitHub の noreply アドレスにする。
- 本人が必要か: 設定は本人の PC の `git config` です。過去コミットのアドレスを消すのは履歴の書き換えで、本人でないとできません。PR だけでは過去は消えません。

### M5. sentiment_stock2: 共同作業者のメールアドレス

- 重大度: Medium
- リポジトリ: `sentiment_stock2`（フォークではないので、履歴全体が対象）
- 場所: コミット作者。HEAD `8fbcc68c25373e3c8e9fec9c38e66a1b23a611b0`
- 何か: 本人以外の作者メールが履歴にあります。先頭は `suta****` と `sain****` です。ファイル `sentiment_stock2` には本人のメール（先頭 `kant****` と `hasa****`）もあります。
- なぜ危ないか: 他の人のメールアドレスを、その人の同意なく公開している可能性があります。
- 直し方: これから追加しない。過去を消すなら本人が履歴を書き換えるか、相手に確認する。
- 本人が必要か: はい。通常の PR では過去の作者情報は消えません。

### M6. day_trading_analisis の GitHub Actions

- 重大度: Medium
- 場所: `.github/workflows/trade_analysis.yml`（HEAD `8c1e4f5b7313950d6f60d3e77d4e71ecdc293f00`）
- 何か: `actions/checkout@v4`、`actions/setup-python@v5`、`actions/upload-artifact@v4` が、コミット SHA ではなく動くタグです。ジョブは `GEMINI_API_KEY`、`EMAIL_PASSWORD` などの Secrets を環境変数で渡します。`pull_request_target` は使っていません。`pull_request` でも同じリポジトリ内の PR では Secrets が渡ります。`analyze_trades.py` はパスワードを print していませんが、送信先メールを `Email sent to ...` でログに出します。
- なぜ危ないか: タグが後から差し替わると、Secrets を読むジョブが差し替わったコードを実行します。ログに出たメールアドレスは、Actions のログを見られる人に見えます。
- 直し方: `uses` をコミット SHA に固定する。メール送信の成功ログから宛先を消す。Secrets を使うジョブは `pull_request` では動かさない。
- 本人が必要か: YAML の修正は通常の PR でできます。

### M7. stock_price の GitHub Actions

- 重大度: Medium
- 場所: `.github/workflows/test_manual.yml`（HEAD `c26852ea2456adf21669dda8b44ec0de7ad966b1`）
- 何か: `actions/checkout@v3` と `actions/setup-python@v4` がタグ固定です。`GMAIL_USER` と `GMAIL_PASSWORD` を Secrets から渡しています。ソースにパスワードの実体はありません。`test_email.py` はパスワードを print していません。`pull_request_target` はありません。`daily_screening.yml` は `echo OK` だけです。
- 直し方: M6 と同じく SHA で固定する。
- 本人が必要か: 通常の PR でできます。

### M8. something_new の GitHub Actions

- 重大度: Medium
- 場所: `.github/workflows/pages.yml`（HEAD `16aa28071f7ac61ee22966479bb85c4c418ceddd`）
- 何か: `permissions: contents: write` で、`peaceiris/actions-gh-pages@v4` がタグ固定です。`pull_request_target` はありません。
- なぜ危ないか: 書き込み権限のあるジョブが、後から中身の変わる Action を実行します。
- 直し方: Action を SHA で固定する。可能なら GitHub 公式の Pages デプロイに変えて、権限を必要最小限にする。
- 本人が必要か: 通常の PR でできます。

### M9. medical_ax の Python 依存関係

- 重大度: Medium
- 場所: `nurse-shift/requirements.txt`（HEAD `c78b20af7fbf4b29ae5ef234b9874b2015189558`）
- 何か: pip-audit が 4 パッケージに既知の穴を出しました。
  - `jinja2==3.1.5` → 3.1.6（`CVE-2025-27516`）
  - `python-multipart==0.0.20` → 0.0.31 まで複数（例: `CVE-2026-24486`）
  - `starlette==0.41.3`（fastapi 0.115.6 が連れてくる）→ 告知によっては 1.1.0 以降
  - `pytest==8.3.4` → 9.0.3（開発用、`CVE-2025-71176`）
- なぜ危ないか: このサーバーを公開すると、multipart や Starlette のサービス停止系の穴が届きます。pytest はテスト実行時だけです。
- 直し方: `jinja2` と `python-multipart` を上の版に上げる。`fastapi` を、修正済み Starlette が付く版に上げ、テストが通るか確認する。
- 本人が必要か: 通常の PR でできます。

### M10. WARE_chart の Python 依存関係

- 重大度: Medium
- 場所: `backend/requirements.txt`（HEAD `46abe3f18ece7b2300cd799025f77eb5a192fd03`）
- 何か: `python-multipart==0.0.9` と `starlette==0.37.2`（fastapi 0.111.0 経由）に、M9 と同種の穴。multipart は 0.0.18 より前の分も含みます（`CVE-2024-53981`）。
- 直し方: `python-multipart` を 0.0.31 以上に。`fastapi` を新しい安定版に上げて Starlette を追随させる。
- 本人が必要か: 通常の PR でできます。

### M11. sentiment_stock2 の Python 依存関係

- 重大度: Medium
- 場所: `backend/requirements.txt`（HEAD `8fbcc68c25373e3c8e9fec9c38e66a1b23a611b0`）
- 何か:
  - `lxml==5.3.0` → 6.1.0（`CVE-2026-41066`）
  - `python-dotenv==1.0.1` → 1.2.2（`CVE-2026-28684`）
  - `starlette==0.38.6`（fastapi 0.115.0 経由）は M9 と同種
- 直し方: 3 つとも上げる。`lxml` はメジャーが上がるので、スクレイパーのテストを通す。
- 本人が必要か: 通常の PR でできます。

### M12. バージョンを固定していない Python 要件

- 重大度: Medium
- 場所:
  - `fail_shop_prevention/requirements.txt`
  - `stock_price/requirements.txt`
  - `day_trading_analisis/requirements.txt`
- 何か: パッケージ名だけで版がありません。pip-audit は「今の最新」を見にいき、この 3 ファイルについては既知の穴 0 件でした。当時入れていた版とは限りません。
- 直し方: 今動いている版を `パッケージ==版` で固定し、その版で pip-audit をやり直す。
- 本人が必要か: 通常の PR でできます。

## Low

### L1. typing_game の vitest（開発用）

- 場所: `package.json` の devDependency `vitest` ^3.0.5（HEAD `30bb662316bb5d89d49a9356863d6be83778372d`）
- 何か: npm audit が `vitest` と `tinypool` を critical にしています。テスト実行の道具です。公開サイトの本体ではありません。
- 直し方: vitest を audit が示す修正版に上げる。
- 本人が必要か: 通常の PR でできます。

### L2. shopping_secandhand のツールチェーン

- 場所: `package-lock.json`（HEAD `ca92267986545a7f536e9b425b7e45402e6b4293`）
- 何か: npm audit は High が 6 件。中心は `vite`、`wrangler`、`miniflare`、`undici`、`sharp` です。楽天と Yahoo の ID は `.dev.vars.example` が空欄で、コメントは `wrangler secret` を使うと書いてあります。実キーは見つけていません。
- 直し方: `npm audit` の修正版へ、ロックファイルだけ更新する。
- 本人が必要か: 通常の PR でできます。

### L3. コンテナイメージが root のまま

- 場所:
  - `WARE_chart/backend/Dockerfile`、`WARE_chart/frontend/Dockerfile`
  - `medical_ax/nurse-shift/Dockerfile`
  - `fail_shop_prevention/app/Dockerfile`
  - `sentiment_stock2/backend/Dockerfile`
- 何か: `USER` がありません。semgrep の `dockerfile.security.missing-user` です。
- 直し方: 非 root ユーザーを作って `USER` を書く。
- 本人が必要か: 通常の PR でできます。

### L4. fail_shop_prevention の証明書検証オフ（テスト用スクリプト）

- 場所: `src/test_osm_jp.py` 付近（HEAD `a77998d6d9230d27a73f753ad7659507831c05b4`）
- 何か: HTTPS の証明書検証を明示的に切っています。本番サーバーではありません。
- 直し方: `verify=False` をやめる。
- 本人が必要か: 通常の PR でできます。

### L5. meikobe-lp のトークン定数はプレースホルダ

- 場所: `tutor_matching_system/main.gs` の 7 行目と 8 行目（HEAD `a8a330bde460722ac47756d8d10545b8ea311ab5`）
- 何か: `LINE_CHANNEL_ACCESS_TOKEN` と `GEMINI_API_KEY` の値は、どちらも `YOUR****` で始まる置き文字です。長さは 35 と 24 です。本物の鍵ではありません。gitleaks も反応していません。
- なぜ残すか: この定数に本物を貼ってコミットすると、次は Critical になります。LINE の友だち追加 URL はランディングページ用で、公開が目的の連絡先です。HTML に `innerHTML` や `eval` はありませんでした。
- 直し方: 本物を入れるときは、ソースではなく Apps Script のスクリプトプロパティに置く、とコメントを残す。今の置き文字は消さなくてよいです。
- 本人が必要か: コメント追加なら通常の PR でできます。

### L6. 開発用 npm パッケージの警告と、その他の小さいもの

- `something_new` の `esbuild` が moderate（`<=0.24.2`）。開発時のバンドラです。
- `nusc-app`、`nusc_swim_app`、`q-snap`、`fail_shop_prevention/app`、`sentiment_stock2/frontend` の audit に含まれる eslint、glob、minimatch、js-yaml、postcss、nanoid、browserslist などは、ほとんどが開発時のツール経由です。件数だけ直すために `--force` しないでください。
- `music-workflow` の `.github/workflows/test.yml` は `actions/checkout@v4` と `actions/setup-node@v4` がタグ固定です。Secrets は使っていません。
- semgrep は `music-workflow` の手元用スクリプトに path の連結を指摘しています。公開サイトではありません。
- `kanta0410.github.io` の `index.html` と `brief.md` にあるメール（先頭 `kant****`）は、サイトの連絡先として置いてあるものです。XSS の `innerHTML` や `eval` はありませんでした。

## 見て、問題にしなかったこと

- 秘密鍵（`BEGIN PRIVATE KEY`）、AWS アクセスキー、GitHub トークン、Slack、Stripe の本番秘密鍵、Firebase のサービスアカウント JSON、Supabase の本物の鍵は、履歴を含めて見つかっていません。`q-snap` の Supabase は `https://xxxxxxxx.supabase.co` と `dummy_anon_key` という置き文字です。
- `shopping_secandhand` の API ID は空の example と、secret を使えというコメントです。
- `stock_price` の Gmail パスワードは GitHub Secrets 経由で、ソースにはありません。
- `my-sleep-life-innovation` の README は、ウェアラブルの生データは入れてないと書いてあり、CSV もありませんでした。`figures/stats.md` は著者本人の自己実験の集計（日付の範囲と平均）です。論文として公開する意図が見えます。生の睡眠ログや氏名以外の連絡先はありません。
- `privacy` は短いプライバシーポリシーです。開発者名は方針ページとして書いてあります。秘密や XSS はありません。
- `medical_ax` の SQL は、利用者入力をプレースホルダで渡しています。semgrep の Django CSRF 指摘は、このアプリが Django ではないので当たりません。
- GitHub Actions に `pull_request_target` は、どのリポジトリの履歴にもありませんでした。
- `git-training` は本人のコミットが 0 です。上流の作者情報は対象外です。
- `lecture-ai-engineering-2026` の本人コミットに、秘密や学生番号の実値は見つかりませんでした。「学籍」という語が出る採点ファイルは、作者が `ysit21` の上流側です。
- `-`、`ona` は空です。`test`、`git-practice`、`stock_bafet`、`kanta0410`（このプロフィール）に秘密ファイルはありません。
- `nand2tetris` は課題の教材一式で、秘密スキャンは空でした。

## リポジトリごとの、通常の PR でやってよい修正

ここだけを、別の作業者が通常の pull request で直してよいリストにします。履歴の書き換え、リポジトリの非公開化、本番パスワードの無効化、Vercel や Stripe の管理画面操作は含めません。

### q-snap

- `src/app/actions.ts`: それぞれの関数でセッションを確認する。`getAdminData` の SELECT から `password` を外す。`registerUser` と `deleteUser` は管理者だけ。`recordStripePurchase` はブラウザから直接呼べないようにし、Stripe の署名検証後だけにする。
- `src/app/admin/page.tsx`: 合言葉の比較と、`PWD:` の表示を消す。管理画面はサーバーのセッションだけを信じる。
- `src/lib/db.ts` と `src/app/actions.ts`: 本番の TLS 検証無効化を外す。
- `package.json` / `package-lock.json`: `next` を 16.4.6 以上にする。

### nusc-app

- `src/lib/auth.ts`: 署名のない JSON クッキーをやめる。
- `src/app/api/absences/route.ts`: 削除は本人か管理者。活動単位の一覧は管理者だけ。
- `prisma/schema.prisma`、`prisma/seed.ts`、`src/lib/db.ts`、`scripts/test-login.ts`: 平文の共通パスワードを削除し、ハッシュにする。シードの氏名が実在なら架空名に変える（判断が必要なら、氏名の入った行を触らず Issue ではなく PR 説明に「要確認」と書く）。
- `.env.production` を git の追跡から外す。`.gitignore` に `.env*` を追加し、`.env.example` は残す。
- `next` を 14.2.35 以上にする。開発用の eslint 系は、本番と混ぜて `--force` しない。

### nusc_swim_app

- `src/app/actions.ts`: `getStudents`、`getActivities`、`addActivity`、`registerStudent` にセッションと役割の確認を入れる。`role` をクライアントから保存しない。共通パスワードの比較をやめる。クッキーに `httpOnly` を付ける。
- `prisma/schema.prisma` と `src/lib/db.ts`: 平文パスワードをやめる。
- `next` を 14.2.35 以上にする。

### day_trading_analisis

- `trades/*.csv` を削除する。`.gitignore` に `trades/*.csv` を追加する。
- `.github/workflows/trade_analysis.yml`: Action を SHA で固定する。`pull_request` では Secrets を渡さない。メール宛先の print をやめる。
- `requirements.txt` の版を固定する。

過去の CSV は履歴に残ります。それはこの PR では消えません。

### medical_ax

- `nurse-shift/nurse_shift/main.py`: `/api/reset` と admin に、環境変数で渡すサーバー側の確認を付ける。合言葉の実体は git に書かない。
- `domain.py` のデモ名は、本人が架空だと確認できるならそのまま、実在の可能性があるなら架空名に置き換える。
- `requirements.txt`: `jinja2==3.1.6`、`python-multipart==0.0.31`、fastapi を更新して Starlette の修正版に合わせる。`pytest` は 9.0.3。
- `Dockerfile` に非 root の `USER`。
- SQL のプレースホルダは崩さない。Django 用の `csrf_token` は足さない。

### WARE_chart

- `backend/main.py`: CORS の `*` をやめ、フロントのオリジンだけにする。
- `backend/routers/records.py` と `seed.py`: 変更と削除に認証を付ける。
- `backend/requirements.txt`: `python-multipart` を 0.0.31 以上、fastapi を更新。
- 両方の `Dockerfile` に `USER`。

### sentiment_stock2

- `frontend` の Next.js を audit の修正版にする。
- `backend/requirements.txt`: `lxml==6.1.0`、`python-dotenv==1.2.2`、fastapi を更新。
- `test_gemini.py`: API キーの先頭を print している行を消す。
- `backend/app/core/config.py`: CORS は実在するフロントの URL だけ残す。`https://*.vercel.app` は Starlette ではワイルドカードになりません。

### fail_shop_prevention

- `app` の Next.js を 16.4.6 以上にする。
- `src/test_osm_jp.py` の証明書検証オフをやめる。
- `requirements.txt` を版固定する。
- `app/Dockerfile` に `USER`。

### stock_price

- `.github/workflows/test_manual.yml` の Action を SHA で固定する。
- `requirements.txt` を版固定する。
- Secrets の値はコードに書かない（今も書いていません）。

### something_new

- `.github/workflows/pages.yml` の Action を SHA で固定する。`contents: write` を必要最小限にする。
- `esbuild` を 0.24.2 より新しい修正版にする。

### typing_game

- `vitest` を npm audit の修正版にする。本番の HTML のエスケープ（`src/ui/play.ts`）は、すでに置換しているので、壊さなくてよいです。

### shopping_secandhand

- ロックファイルの `vite`、`wrangler`、`undici`、`sharp` を修正版にする。
- `.dev.vars.example` の空欄は、本物を入れずに残す。

### meikobe-lp

- 必須のコード修正はありません。`main.gs` に「本物のトークンはスクリプトプロパティへ」とコメントする程度です。置き文字 `YOUR****` を本物に置き換えないでください。

### music-workflow

- `.github/workflows/test.yml` の Action を SHA で固定する。任意です。

### kanta0410.github.io、privacy、my-sleep-life-innovation、nand2tetris、git-practice、stock_bafet、test、kanta0410

- この点検の範囲では、通常の PR で直すべき秘密や XSS はありません。
- `kanta0410.github.io` の連絡先メールは、意図した公開です。消さないでください。

### lecture-ai-engineering-2026、git-training、`-`、ona

- フォークは本人のコミットだけを見ました。本人コミットに、PR で消すべき秘密はありません。
- 空リポジトリに変更は不要です。
- 上流のファイルを「直す」PR は作らないでください。

## 本人にしかできないこと

- `nusc-app` の `.env.production` を、過去のコミットから消す（履歴の書き換え）。消したあとも、GitHub がキャッシュしている可能性は残ります。トークンは期限切れです。
- `day_trading_analisis` の CSV を過去コミットから消す、またはリポジトリを非公開にする。
- `q-snap` と水泳部アプリで、すでに共有パスワードを使ったアカウントを無効にし、本人たちに再設定してもらう。
- これからの git 作者メールを、大学アドレスから GitHub noreply に変える。過去の作者メールを消すのも履歴の書き換えです。
- `sentiment_stock2` に残る他の人のメールを消すかどうかは、相手への確認を含めて本人が決める。
- デモの職員名やシードの氏名が実在かどうかの最終判断。
- Vercel、Stripe、Gmail、Gemini の管理画面で、想定外の利用がなかったかの確認。

# ak4-punch

マネーフォワード クラウド勤怠Plus（旧AKASHI）へ出勤/退勤を自動打刻する常駐デーモン。
出勤はローカルのカレンダーAPI（sukesan）の最初の業務イベントの開始までに、退勤は最終業務イベントの終了に追随して打刻し、
カレンダー上の休暇イベントの時間帯には打刻しません（午前休・午後休は勤務する側に寄せ、勤務時間がなくなる日は打刻しません）。
sukesan を使わず、設定した所定時刻だけで打刻することもできます（[sukesan を使わない場合](#sukesan-を使わない場合)）。

## 重要な前提

- AKASHI の打刻APIは「リクエスト受信時刻」で記録します（任意時刻の遡り登録は不可・実機検証済み）。そのため本ツールは「打刻したい時刻にAPIを呼ぶ」設計です。
- AKASHI は休暇申請日でも打刻を受理します。休暇中の誤打刻はカレンダーの休暇イベントで防ぎます。

## 必要要件

- Ruby 3.3以上（開発・CI は 3.4.13 で確認。`.ruby-version` 参照）、Bundler
- AKASHI 側で「公開API利用可否」を「利用する」に設定し、マイページでアクセストークンを発行
- カレンダー連動を使う場合: カレンダーAPI [sukesan](https://github.com/namikawa/sukesan) が同一マシンで稼働していること（127.0.0.1 限定）
  - sukesan v1.3.0 で動作確認しています。sukesan を更新するときは、その CHANGELOG の「変更」を確認してください（API の互換性のない変更は先頭に書かれます）。
  - APIキーは `read` 権限で足ります（本ツールはイベント一覧の取得しか行いません）。
- Mac（launchd で常駐・pmset で自動起床）。電源接続での運用を推奨

## セットアップ

```bash
bundle install

# 1) 接続情報（機密。他ユーザーが読めない権限で作成する）
install -m 600 .env.example .env
#   AK4_BASE_URL     … ログイン後URLのドメイン（通常 atnd.ak4.jp / AWJ系 atnd-awj.ak4.jp）
#   AK4_COMPANY_ID   … 企業ID
#   AK4_TOKEN        … マイページで発行したアクセストークン
#   SUKESAN_BASE_URL … 既定 http://127.0.0.1:3000
#   SUKESAN_API_KEY  … sukesan で発行した APIキー（64文字・read 権限）。カレンダー連動を使わない場合は不要

# 2) 動作設定（打刻時刻・揺らぎ・除外/休暇キーワード・除外日など）
cp config/config.example.yml config/config.yml

# 3) トークンを本ツール管理下に置く（token.json を作成し有効期限を確定）
bundle exec bin/punch refresh_token

# 4) 計画を確認（sukesan への GET のみ。AKASHI には触らない）
bundle exec bin/punch plan

# 5) pmset 自動起床を sudoers で許可（出力の1行を visudo で設置）
bundle exec bin/punch sudoers

# 6) LaunchAgent として常駐登録（plist 設置と launchctl 登録・起動を自動実行）
bin/daemonctl install
```

> `.env` / `config/config.yml` / `config/token.json` は `.gitignore` 済みです。
> `.env` にはアクセストークン・APIキー・Webhook URL が入るため、他ユーザーが読めない権限（600）で作成してください（`config/token.json` は本ツールが 600 で作成します）。
> ログ（`punch.log`）にはカレンダーの予定タイトルが出るため、デーモンが作るファイルも本人だけが読める権限になります（plist の `Umask`）。既に別の権限で作られている場合は `chmod 600 punch.log` で揃えてください。

設定のルートと `work` / `schedule` / `idempotency` / `token` / `calendar` / `daemon` は、
項目名と値を並べる YAML のマッピングで指定してください。配列や文字列などは起動時にエラーになります。
空の設定や `null` のセクションは、既定値を使います。

`schedule.weekdays_only` / `schedule.skip_japanese_holidays`、`idempotency.check_existing`、`calendar.enabled`、
`daemon.manage_wake` は YAML の `true` / `false` で指定してください。引用した文字列（`"false"` など）は
エラーになります。明示的な `null` は無効扱い、省略時は各項目の既定値を使います。

## 日常運用

```bash
bundle exec bin/punch plan      # 当日（--date=YYYY-MM-DD）の打刻計画・休暇として扱ったイベントを表示
bundle exec bin/punch status    # 打刻状況を表示（--date=YYYY-MM-DD）
bundle exec bin/punch recheck   # 稼働中デーモンに当日計画の再チェックを要求（SIGUSR1）
bin/daemonctl status            # デーモンの稼働状態・ログ末尾・起床予約を表示
bin/daemonctl restart           # デーモンを再起動（start/stop/log もあり）
bundle exec bin/punch launchd   # daemonctlを使う設置・操作案内を表示
bundle exec bin/punch launchd --plist-only  # plistのXMLだけを出力
```

- 設定変更の反映: `.env` / `config/config.yml` を変更したら `bin/daemonctl restart`。デーモンは起動時に一度だけ設定を読むため、`punch recheck` は当日計画を作り直すだけで設定は再読込しません。
- plist 変更の反映: Ruby を更新して実行パスが変わったときやリポジトリを移動したときは `bin/daemonctl install`。`restart`（`launchctl kickstart -k`）はプロセスの再起動だけで plist を読み直さないため、install で job 定義を登録し直します。
- 休暇の入れ方: カレンダーに「休暇」「休み」を含むイベントを、実際に休む時間帯で入れるだけ（午前休・午後休は時間指定、全休は終日）。`schedule.exclude_dates` は補助として使えます。
- 休暇として拾われたイベントは `punch plan` の先頭に一覧表示されます。キーワードは部分一致なので「休み明けMTG」のようなタイトルも休暇になります。意図しない扱いがないか plan で確認できます。
- 誤って休暇イベントを入れて打刻が止まったら: カレンダーを修正 → `punch recheck`。打刻済みの分は AKASHI 側で手動削除してください。

## sukesan を使わない場合

`config/config.yml` の `calendar.enabled` を `false` にすると、sukesan に接続せず、出勤・退勤とも所定時刻（`work.clock_in` / `work.clock_out`）＋揺らぎで打刻します。`SUKESAN_API_KEY` は不要です。反映は他の設定変更と同じく `bin/daemonctl restart` です。

- 休暇を検知できません。休む日は `schedule.exclude_dates` に入れてください。日単位の指定なので、午前休・午後休の日は手動で打刻してください。
- 予定に合わせた出勤の前倒し・退勤の後ろ倒しは行いません。
- 連動を有効にしたまま sukesan が止まっていても、所定時刻で打刻は続きます。ただし休暇を検知できず、sukesan 障害の通知も毎日届くため、sukesan を止める期間が決まっているなら `false` に切り替えてください。

## 仕組み

- 打刻する日: 既定では平日だけ打刻し、日本の祝日は打刻しません（`holiday_jp`。どちらも設定で外せます）。除外日・追加の出勤日も設定で調整できます。
- 出勤: 所定の出勤時刻＋揺らぎの幅と、その日最初の業務の予定の開始の早い方を締切にして、そこから揺らぎの分だけ手前で打刻します。移動・私用など `calendar.clock_in_exclude_keywords` に一致する先頭の予定は数えません。`daemon.morning_wake_at` と所定の出勤時刻の早い方より前に始まる予定は、締切にしません。
- 退勤: 所定の退勤時刻と、その日最後の業務の予定の終了の遅い方に、揺らぎの分を足して打刻します。会食など `calendar.exclude_keywords` に一致する末尾の予定は数えません。
- 揺らぎは日付ごとに決まる固定の値で、予定を取り直しても目標はぶれません。
- 休暇: タイトルが `calendar.leave_keywords`（既定: 休み・休暇）に部分一致する予定は「その時間帯は勤務しない」の意味で扱い、出勤の締切・退勤の基準をその時間帯の外へずらします（午前休は休暇の終わり、午後休は休暇の始まり。揺らぎの分だけ、打刻は休暇の端に数分入ります）。勤務時間が残らない日は打刻しません。
- 予定の変更への追随: 一定間隔（`calendar.refresh_interval_minutes`、既定15分）と打刻の直前に予定を取り直し、会議の追加・取り消し・延長に合わせて目標を更新します。
- 遅れたとき: 目標から `daemon.late_grace_minutes`（既定10分）以内なら打刻し、失敗は tick ごとに再試行します。それを過ぎたら、遅れた時刻で記録しないよう打刻せず、AKASHI にまだ打刻の記録がなければ Slack で知らせます。
- Mac の起床: 打刻の少し前と翌営業日の朝に Mac が起きるよう、pmset の起床予約を自動で入れます（sudoers の設定が必要。`daemon.manage_wake: false` で無効）。ほかのプログラムの起床予約は消しません。
- 二重打刻の防止: 打刻の前に AKASHI の当日最後の打刻を確認し（`idempotency.check_existing`、既定で有効）、出勤は既に出勤中なら、退勤は出勤中でなければ打刻しません。

設計の決定と理由、採らなかった案は [docs/](docs/README.md) にまとめています。

## 通知（任意）

`.env` に `SLACK_WEBHOOK_URL`（Slack Incoming Webhook）を設定すると、異常時のみ通知します
（打刻の寝過ごしスキップ / リトライ失敗 / トークン更新・保存失敗 / sukesan 障害フォールバック / 休暇の時間帯に入ったための打刻中止（出勤・退勤とも）/ 日中の再取得・打刻直前チェックで全休へ切り替わったための以降の打刻中止 / 本日の打刻計画の作成に失敗 / 起床予約の処理（pmset）が戻らない）。未設定なら無効です。
`SLACK_MENTION`（例: `<@U04XXXXXX>`）を設定すると通知の先頭にメンションを付けます（任意）。

送信に失敗した通知は同一プロセスのメモリに保持し、以降の tick で自動再送します（スリープ明け直後で Wi-Fi 未接続でも、復旧すれば送られます）。
保持できるのは10件までで、超えた分は古いものから破棄します。デーモンを再起動すると保留分は失われます。
未打刻のまま日付を跨いだ場合も、翌朝の最初の tick で「未打刻のまま日付が変わりました」と通知します。

日中の定期再取得の失敗は、打刻目標を直近の値のまま維持するだけなので、
連続失敗が `calendar.refresh_failure_notify_threshold`（既定3回）に達するまで通知しません（ログには毎回残ります）。
起動時・日付変化時の取得失敗は1回目から通知します。この使い分けの理由は [docs/integrations.md](docs/integrations.md) を参照してください。

## 手動・デバッグ用コマンド

```bash
bundle exec bin/punch clock_in              # 出勤(type=11)を打刻。clock_out は退勤(type=12)
bundle exec bin/punch clock_in --dry-run    # 送信せず動作予定のみ表示
bundle exec bin/punch clock_in --force      # 対象日判定・重複チェックを無視して即時打刻
bundle exec bin/punch clock_out --window 5  # 0〜5分のランダム待機後に打刻
```

## トークン

- 有効期限は「1ヶ月と1日」。期限が近づく（既定7日以内）と自動で再発行し `config/token.json` を更新します。
- 再発行後の保存に失敗した場合、同じプロセスの次の打刻実行機会で保存を再試行します。保存だけのために
  トークンを再発行し直すことはありません。打刻期限は延長しません。
- 保存ファイルが未作成なら `.env` のトークンから初期化します。既存ファイルを読めない場合や
  JSON・保存項目が不正な場合は、古いトークンへ戻らず起動を停止します。権限を修正するか、不正な
  ファイルを退避し、有効な `.env` のトークンで `bundle exec bin/punch refresh_token` を実行してください。
- 長期間実行しないと失効し、自動再発行もできなくなります。その場合はマイページで再発行 → `.env` を更新 → `config/token.json` を削除 → `bundle exec bin/punch refresh_token`。

## テスト

```bash
bundle exec rspec
```

`scripts/verify_stamped_at.rb` … 打刻API の `stampedAt` 挙動（受信時刻で記録）を実機で再確認する検証スクリプト。

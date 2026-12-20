# 開発計画 (phase 一覧)

kijuku_db の開発 phase、現 phase、各 phase の完了条件、次 phase への残件を 1 か所にまとめる。
根拠は merge 済み PR (#1〜#70)、`docs/changelog/`、`docs/design/`、`docs/dev/feature/`、現在の tm の記録だけ。
記録から確定できない点は「不明」と書き、tm に起票する。作業履歴や経緯はここに書かない (tm の body へ)。

## 表記

- 「PR題 TASK-n」: PR タイトル・changelog・docs が参照する過去の task ID。n <= 114 は共有 tm (共有 checkout `/home/muse-shared/work/app/media/kijuku_db` の `.git/task-memory.json`。この checkout で `tm list -a` を実行すると ID が連番で 2026-12-21 時点の TASK-1〜123 まで並ぶ) に同一 task として実在する。PR題が参照する n >= 135 は共有 tm に記録が無く、PR タイトル・changelog・docs では TASK-135・136・138・155・158・159・161・168・170・174・177・186・199・207〜214・218〜224・228 の 29 番号が該当し、内容は PR・docs でのみ確認できる。この他に PR 本文・commit message・source code の注釈にも共有 tm に記録が無い番号への参照が 16 番号ある (一覧は現 tm TASK-117 の body)。共有 tm に記録が無い番号の扱いは現 tm TASK-117 で確認する。worktree 配下では tm の data file が worktree 直下の `task-memory.json` に置かれて `tm list -a` が空になるため、共有 tm は共有 checkout で読む。
- 「現 tm TASK-n」: 共有 tm に実在する task を指す表記で、この文書では PR #71 で起票した TASK-116〜118 に使う。PR題 TASK-n と区別するため「現 tm」を付けるが、n <= 114 は PR題 TASK-n と同一の task なので番号の重複は無い。

## 1. 現 phase

**v0.3.x の保守・品質整備 phase (最新 release は v0.3.4、dev の version は 0.3.5)。次 phase は未定義。** (2026-12-20 時点)

- 根拠: v0.3.0 (本番 DB 保護・CLI Rust 単一化・監査ログ) が release 済みで、その後の PR #60〜#70 (docs 全面更新・uuid 取得・bulk_load テスト・Web GUI テスト・backup 取りこぼし修正・負債 doc 棚卸し) はすべて v0.3.x 内の機能追加・修正・テスト・docs。open PR は本 PR (#71) のみ。
- `docs/changelog/unreleased.md` に未 release の修正 (PR題 TASK-113) があり、v0.3.5 としての release は未実施。
- 次 phase の有無・内容は不明 (現 tm TASK-116)。

## 2. phase 一覧

| phase | 内容 | 状態 | 根拠 |
|---|---|---|---|
| 設計・初期構築 | 設計検討、DB セットアップ、SDK 利用ガイド、CLI docs 参照機能 | 完了 | `docs/design/init/`、PR #1〜#2 |
| SDK 基盤 | Rust/TS SDK、バックアップ・リモート接続、Cargo workspace | 完了 | PR #3〜#8、#12、#13 |
| 検索・属性拡充 | MediaFilter 拡張 (OR・部分一致・uuid 列・多段ソート)、タグ集計、update-exist、id_in | 完了 | PR #15〜#29 |
| バックアップ v2・CLI 統合 | backup v2、CLI/Remote へのバックアップ組込、thumbnail、タイムアウト・リトライ、getDistinctValues、content-hash | 完了 | PR #30〜#46 |
| v0.2.0 | async バックエンド抽象化 (`KijukuBackend`)、D1 バックエンド、ローカル→D1 bulk-load | release 済み (2026-06-24) | `changelog/v0.2.0.md`、PR #47〜#51 |
| v0.3.0 | 本番 DB 保護 (prod/stg・promote-only)、CLI の Rust 単一化 (Node.js 版廃止)、監査ログ、バックアップ復元判断支援 | release 済み (2026-07-31) | `changelog/v0.3.0.md`、`design/db-protection.md`、PR #52〜#59 |
| v0.3.x 保守 | docs 全面更新、uuid 取得 API、bulk_load・Web GUI サーバーのテスト、backup 取りこぼし修正 | 進行中 (現 phase)。v0.3.3・v0.3.4 release 済み、0.3.5 未 release | `changelog/v0.3.3.md`・`v0.3.4.md`・`unreleased.md`、PR #60〜#70 |
| 次 phase | 不明 | 不明 | 現 tm TASK-116 |

なお PR #7 は「v0.6.0」、PR #43 は「v0.5.x 系統合」と題するが、release changelog は v0.2.0 から始まり version 体系との対応は不明 (現 tm TASK-117)。

## 3. 各 phase の完了条件

条件は changelog・設計文書・PR の記録から読み取れるものだけを書く。

### 設計・初期構築 〜 バックアップ v2・CLI 統合

- 完了条件の明文化は不明 (現 tm TASK-118)。PR の merge が完了の記録。

### v0.2.0・v0.3.0

- 開始時の完了条件の明文化は不明 (現 tm TASK-118)。release changelog (`v0.2.0.md`・`v0.3.0.md`) への記載と version 更新が完了の記録。
- v0.3.0 の本番 DB 保護は設計書 `docs/design/db-protection.md` が目的と構成 (構造的保護・操作階層化・システム gate) を定義している。実装との照合で見つかった解釈の余地は `docs/dev/feature/design-db-protection-interpretations.md` に D1〜D4 として記録されている。

### v0.3.x 保守 (現 phase)

- 完了条件の明文化は不明 (現 tm TASK-118)。
- 記録から読み取れる区切り: `docs/changelog/unreleased.md` の内容が release (version 更新と changelog の `vX.Y.Z.md` 化) されること。

### 全 phase 共通の完了ゲート

- phase ごとの完了ゲート (レビュー承認・検証基準) を定めた文書は見当たらない。不明 (現 tm TASK-118)。

## 4. 次 phase への残件

| 残件 | 状態 | ID・根拠 |
|---|---|---|
| 次 phase の定義 (README の「今後の開発予定」は一般的項目のみ) | 不明 | 現 tm TASK-116 |
| PR題 TASK-n (共有 tm に記録が無い 29 番号。この他に PR 本文・commit message・source code の注釈のみが参照する 16 番号。「表記」を参照) が共有 tm に記録が無い理由と phase 根拠の正本の確定 | 要確認 | 現 tm TASK-117 |
| 各 phase の完了条件・完了ゲートの明文化 | 未着手 | 現 tm TASK-118 |
| 未 release の修正 (update-exist の detail_file が死んだパスを返す件) の release | 未 release | `changelog/unreleased.md`、PR題 TASK-113 |
| `docs/dev/feature/` に記録のある未対応の負債・改善案 ([`improvement-update-exist-temp-file-cleanup.md`](../dev/feature/improvement-update-exist-temp-file-cleanup.md)、[`test-migration-atomicity.md`](../dev/feature/test-migration-atomicity.md)、[`test-thumbnail-path-di.md`](../dev/feature/test-thumbnail-path-di.md)、[`refactor-copy-db-online-delegation.md`](../dev/feature/refactor-copy-db-online-delegation.md)、[`design-db-protection-interpretations.md`](../dev/feature/design-db-protection-interpretations.md)、[`security-password-hash-algorithm.md`](../dev/feature/security-password-hash-algorithm.md)) | 各文書の記載が正 | `docs/dev/feature/` 各文書 (状態は各文書が正。この表では重複して管理しない) |
| 今後の開発予定 (パフォーマンス最適化・エラーハンドリング強化・Web GUI の HTTPS 対応・セッション永続化) | 時期・範囲は不明 | `README.md`「今後の開発予定」、現 tm TASK-116 |

解決済みかどうかも `docs/dev/feature/` 各文書の記載が正とし、解決済みのものはこの表に載せない。

## 5. 更新方針

- phase の状態・完了条件・残件が変わったら、同じ PR でこの文書を更新する (`docs/README.md` 索引の更新方針に従う)。
- 記録から確定できない点は推測で埋めず「不明」と書いて tm に起票する。

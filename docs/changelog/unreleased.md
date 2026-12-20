# Unreleased

## Breaking

## Added

- 開発 phase 一覧・現 phase・各 phase の完了条件・次 phase への残件をまとめた `docs/plan/README.md` を追加し、`docs/README.md` の索引に載せた。記録から確定できない点（次 phase の定義・完了条件の明文化・過去 TASK の tm 記録欠落）は「不明」と書いて現 tm の TASK-116・117・118 に起票した

## Changed

## Fixed

- CLI (`kijuku-cli`) の `updateExist`（stdin操作）/ `update-exist`（サブコマンド）のレスポンスに含まれる `detail_file` / `updated_ids_file` が死んだパスだったのを修正 (TASK-113)。`UpdateExistResult` の Drop による一時ファイル自動削除がレスポンス出力前に走っていたため、シリアライズ成功後に Drop を回避しファイルが CLI プロセス終了後も実在するようにした（削除責任は呼び出し側・TS SDK `updateExist` と同じ契約）

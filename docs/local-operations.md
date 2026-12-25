# ローカル運用（GitHub Actions 不使用）

2026-12-25 の所有者指示により、本リポジトリでは GitHub Actions と Dependabot の自動更新を利用しない。
検証・公開・定期実行はすべて手元の環境（開発機または担当エージェントの実行環境）で完結させる。
PR を作る前とマージ前に、下記のローカル確認を実行し、結果を PR 本文に記録する。

## 品質確認

```bash
npm ci --ignore-scripts
npm run format:check
npm run lint
npx tsc --noEmit
npm test
```

E2E と Lighthouse は従来どおり手元で実行する。

## Gem Pool の定期更新

旧ワークフロー（毎日 06:17 JST 相当の生成・QA・PR 作成）は、手元の定期実行
（cron 等）で次を回す形に置き換える。生成と QA の入口はリポジトリ内の
`tools/generate_gem_digest.mjs`、`tools/gem_pool_qa.mjs`、`tools/check_gem_shards.py` で、
反映可否（前回反映から7日未満は生成物を破棄、実質差分なしは no-op）と
PR ブランチ名の規則は旧ワークフローの手順をそのまま手元スクリプトへ移すこと。
自動実行を設定するまでは、担当者が手元で生成・QA を実行して PR を作る。

## 依存の更新

Dependabot は使わない。月1回を目安に手元で `npm outdated` と `npm audit` を確認し、
更新する場合は上記の品質確認を通してから PR にする。

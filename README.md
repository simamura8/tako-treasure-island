# タコの宝島

タコのトレジャーハンターが無人島を探索し、番人を倒してお宝を集める3Dアクションゲームです。

[ブラウザで遊ぶ](https://tako-treasure-island.imaron0812.workers.dev/)

PCで遊べます。WASDで移動、マウスで照準、左／右クリックで武器を使用します。Spaceでジャンプ、Shiftで光る輪をつかみ、Eで宝箱や改造台を操作します。

ゲーム本体は `public/index.html` です。ブラウザで直接開くとローカルでも確認できます。Three.jsの読み込みにはインターネット接続が必要です。

## 公開

Cloudflare Workers Buildsの本番ブランチは `main` です。デプロイコマンド `npm run deploy` が `public/` を既存の `tako-treasure-island` Workerに配信します。

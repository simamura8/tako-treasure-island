# タコの宝島

タコのトレジャーハンターが無人島を探索し、番人を倒してお宝を集める3Dアクションゲームです。

[ブラウザで遊ぶ](https://tako-treasure-island.imaron0812.workers.dev/)

PCではWASDで移動、右ボタンを押しながらマウスを動かして視点を変更、左クリックでメイン武器、Qでサブ武器を使います。Spaceでジャンプ、Shiftで光る輪をつかみ、Eで宝箱や改造台を操作します。

タブレットでは左下のスティックで移動し、ボタンのない場所をドラッグして視点を変えます。右下のボタンで攻撃やジャンプを行い、宝箱や改造台に近づくと操作ボタンが出ます。

ゲーム本体は `public/index.html` です。ブラウザで直接開くとローカルでも確認できます。Three.jsの読み込みにはインターネット接続が必要です。

## 公開

Cloudflare Workers Buildsの本番ブランチは `main` です。デプロイコマンド `npm run deploy` が `public/` を既存の `tako-treasure-island` Workerに配信します。

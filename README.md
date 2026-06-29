# Champions Damage Helper Web v0.8 FullDB Loader / No Images

画像なし・全ポケモンDBローダー版です。

## 使い方

1. `index.html` を開く
2. ホームの「全DBを読み込む/更新」を押す
3. GitHub上のチャンピオンズJSONから、ポケモン・種族値・技DBを取得してブラウザに保存
4. 2回目以降は保存済みDBで起動

## 注意

- 初回の全DB取得だけネット接続が必要
- 保存後はlocalStorageから読むので軽い
- 画像は完全に使っていません
- 日本語名対応は主要ポケモンから順次追加。未対応は英語名のまま表示されます

## データ元

- otterlyclueless/pokemon-champions-data
- pokemon/roster.json
- pokemon/base-stats.json
- moves/moves.json

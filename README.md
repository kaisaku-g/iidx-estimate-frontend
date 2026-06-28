# iidx-estimate-frontend

IIDX SP☆12 到達確率ヒートマップ サービスの静的フロント（GitHub Pages 公開用）。

e-amusement のスコア CSV をアップロードすると、バックエンド（別管理の FastAPI）が
本人のランプを教師に学習し、各譜面の到達確率ヒートマップを返す。本 repo は
`index.html` 1枚のみ（JS フレームワーク/ビルド工程なし）。バックエンド URL は
`?api=` クエリ・localStorage・`DEFAULT_API` で差し替える。

データ・推定・バックエンドは別の private repo にある。ここは UI だけ。

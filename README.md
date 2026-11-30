# highway-now（仮称「ハイウェイ・ナウ」）

高速道路（NEXCO各社・阪神高速など）の交通状況を、「場所＋方向」を指定するだけで、カーナビのように「〜方面、約◯km先」と確認できるツール。
運転中は Siri から音声だけで使い、同乗者や停車中は Webページで使う。

- 仕様：[docs/DESIGN.md](docs/DESIGN.md)
- 調査メモ（2026-11-30）：[docs/RESEARCH_20261130.md](docs/RESEARCH_20261130.md)
- Claude Code 向けのルール：[CLAUDE.md](CLAUDE.md)

## 状態

設計書 v0.4.2。フェーズ0（調査と準備）の手順書を作成済み：

- 利用規約の確認リスト：[docs/phase0/tos-checklist.md](docs/phase0/tos-checklist.md)
- 元データの調べ方：[docs/phase0/data-source-investigation.md](docs/phase0/data-source-investigation.md)
- 準備の手順（Cloudflare・GitHub Pages・Google Cloud）：[docs/phase0/setup.md](docs/phase0/setup.md)

## フォルダの構成（案）

| フォルダ | 中身 | 作る時期 |
|---|---|---|
| `docs/` | 設計書・調査メモ | 済み |
| `docs/phase0/` | 規約の確認リスト、元データの調べ方、準備の手順 | フェーズ0 |
| `data/places/` | 地点辞書（IC・JCT・路線・方面） | フェーズ1 |
| `tools/` | 地点辞書の下書きを作る道具 | フェーズ1 |
| `web/` | 画面（GitHub Pages で公開するのはこのフォルダだけ） | フェーズ2 |
| `worker/` | 裏方（Cloudflare Workers） | フェーズ2〜3 |
| `private/` | 公開しない手元メモ（GitHub には送らない） | フェーズ0 |

## 注意

- 運転中は画面を見ない・触らないこと。走行中は Siri（音声）だけで使う。
- 表示する情報は推定を含む。通行止め・規制の最終確認は各社の公式情報で行うこと。

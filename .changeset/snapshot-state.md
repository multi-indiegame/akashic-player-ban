---
"@multi-indiegame/akashic-player-ban": minor
---

追放状態をスナップショットに保存・復元する `serializeState()` と `deserializeState()` を追加しました。スナップショットから始まった画面でも、保存より前の追放が `isBanned()` と `bannedPlayerIds()` に反映され、その解除で `onPlayerUnbanned` が発火します。スナップショットを使うゲームは、この 2 つで追放状態を保存・復元してください。

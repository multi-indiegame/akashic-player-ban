# CHANGELOG

## 1.2.0

### Minor Changes

- d62fa98: 追放状態をスナップショットに保存・復元する `serializeState()` と `deserializeState()` を追加しました。スナップショットから始まった画面でも、保存より前の追放が `isBanned()` と `bannedPlayerIds()` に反映され、その解除で `onPlayerUnbanned` が発火します。スナップショットを使うゲームは、この 2 つで追放状態を保存・復元してください。

## 1.1.0

### Minor Changes

- 18d5107: `banPlayer()` に `{ playerId, name }` を渡して、対象の表示名を申告できるようにしました。名前は任意で、実行基盤の確認 UI で相手を見分ける補助にだけ使われます。実行基盤は名前を検証せず、通知にも載りません。

  - `@multi-indiegame/akashic-player-ban`: `banPlayer()` が playerId の文字列に加えて `BanTarget`（`{ playerId, name? }`）を受け取ります。名前に対応していない実行基盤では、名前が無視されるだけで追放はそのまま行われます。
  - `@multi-indiegame/akashic-player-ban-plugin`: `PlayerBanBackend.ban()` の第 2 引数 `detail.name` に申告名が渡されます。既存の `ban(playerId)` 実装はそのまま動きます。表示するときの決まり（申告が無いときにアカウント名で補わない、など）は README を参照してください。
  - `@multi-indiegame/akashic-player-ban-serve`: 確認ダイアログに申告名を出します。`window.playerBanServe.confirm` の引数に `name` が加わりました。

## 1.0.1

### Patch Changes

- 15de342: `NotificationEvent` の型を `@akashic/playlog` の `MessageEvent` にしました。`playlog.Event` を受け取る API（AMFlow の `sendEvent` など）へ型変換なしで渡せます。

## 1.0.0

- 公開

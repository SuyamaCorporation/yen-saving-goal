# 貯金目標トラッカー

- **スラグ**: yen-saving-goal
- **カテゴリ**: C:finance
- **配分バケット**: practical
- **スコア**: F=10 N=6 V=9 FUN=6 R=1 / 総合=8.7

## 機能要旨

目標金額・達成期限・現在貯蓄を入力すると、残額/残日数から「月割・週割・日割」必要積立額を即時逆算。プラス/マイナス取引を履歴に追加でき、累計が目標額に到達したタイミングで CSS のみの紙吹雪 confetti が舞う。完全ブラウザ完結で外部 API なし。

## 使い方

1. 目標金額・達成期限・現在貯蓄・目標名を入力 → 「目標を保存」
2. 進捗エリアにプログレスバー・必要積立額（日/週/月）が表示
3. 「取引記録」セクションに積立額（マイナスで取り崩し）+ メモを追加 → リアルタイム進捗反映
4. 達成時 confetti 発火、× ボタンで個別取引削除、「履歴を全削除」で一括クリア

## localStorage キー一覧

- `yen-saving-goal:goal` — 目標 1 件 `{amount, date, current, title}`
- `yen-saving-goal:transactions` — 取引履歴配列 `[{amount, memo, date}, ...]`

## ビジュアル要件 (v1.2)

- emerald-950 グラデ + amber-400 アクセント（cycle3 split-bill-calc と意図的に近系統だが「深緑+琥珀」配色で差別化）
- プログレスバー `shimmer-bg` グラデアニメ + 初回 `fill-up` ease 塗り上がり
- 目標達成時の CSS のみ confetti 落下アニメ（40片・色6種）

## アクセシビリティ最低限 (v1.2)

- 全 input / button に `aria-label`
- 進捗領域 `aria-live="polite"`
- Tab で全要素到達可・Enter で取引追加発火
- focus ring `focus:ring-2 focus:ring-amber-*`

## XSS 対策

- ユーザー入力（目標名・取引メモ）は `escapeHtml` ヘルパーまたは `textContent` で表示

## 外部依存

- Tailwind CDN のみ
- 外部 API なし（為替換算は意図的に非搭載・通貨は円固定）

## 起動方法

`index.html` をブラウザで開く。

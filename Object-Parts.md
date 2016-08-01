# 定数

| 定数名 | タイプ | 値 | 説明 |
| ---- | ---- | ---- | ---- |
| OBJECT_NORMAL | number | 0 | 通常物体 |
| OBJECT_MESSAGE | number | 1 | メッセージ |
| OBJECT_URLGATE | number | 2 | URLゲート |
| OBJECT_STATUS | number | 3 | ステータス変化 |
| OBJECT_ITEM | number | 4 | アイテム |
| OBJECT_DOOR | number | 5 | 扉 |
| OBJECT_MONSTER | number | 6 | モンスター |
| OBJECT_SCORE | number | 11 | スコア表示 |
| OBJECT_SELL | number | 14 | 物を売る |
| OBJECT_BUY | number | 15 | 物を買う |
| OBJECT_RANDOM | number | 16 | ランダム選択 |
| OBJECT_SELECT | number | 17 | 二者択一 |
| OBJECT_LOCALGATE | number | 18 | ジャンプゲート |

## 欠番

 - OBJECT_DISP_PASS(12) - 用途不明
 - OBJECT_INPUT_PASS(13) - 用途不明

# クラス - ObjectParts

## インスタンス変数

| 変数名 | 参照範囲 | タイプ | 説明 |
| ---- | ---- | ---- | ---- |
| imageAnimationNo | - | number | アニメーション用、もう1つの使用イメージの場所 |
| status | - | Status | モンスターやアイテムのステータス(必要なときにインスタンス化) |
| movingType | - | number | 動作属性(参照の際は定数で) |
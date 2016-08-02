# パーツクラス(Parts)

## インスタンス変数

| 変数名 | 参照範囲 | タイプ | 説明 |
| ---- | ---- | ---- | ---- |
| imageNo | - | number | 使用イメージの場所 |
| attribute | - | number | パーツの属性(参照の際は定数で) |
| appearParts | - | AppearParts[] | 指定位置にパーツを出現する条件の配列 |
| parameters | - | number[] | パラーメータ |
| message | - | String | メッセージ |

ここで言うパラメータとは、待ち時間やサウンド番号など、各パーツが持つ特殊な変数のことを指す。

# 物体パーツクラス(ObjParts)

## インスタンス変数

| 変数名 | 参照範囲 | タイプ | 説明 |
| ---- | ---- | ---- | ---- |
| imageAnimationNo | - | number | アニメーション用、もう1つの使用イメージの場所 |
| status | - | Status | モンスターやアイテムのステータス(必要なときにインスタンス化) |
| movingType | - | number | 動作属性(参照の際は定数で) |

# 指定位置にパーツを出現(AppearParts)

## インスタンス変数

| 変数名 | 参照範囲 | タイプ | 説明 |
| ---- | ---- | ---- | ---- |
| partsNo | - | number | 出現するパーツ番号 |
| partsType | - | number | 0:背景, 1:物体 |
| X | - | number | X座標 |
| Y | - | number | Y座標 |
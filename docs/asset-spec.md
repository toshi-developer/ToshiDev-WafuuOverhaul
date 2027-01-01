# 素材の決まり（合格した1つ目から決めたもの）

## 妖怪（動く敵）— 1つ目: 鬼（2027-01-01 にゲーム内で合格）

| 項目 | 決まり |
|---|---|
| 設定画 | 正面・後ろ・横の3枚。A ポーズ、無地の明るい灰色、平らな光、縦 1024x1536。画風は art-direction.md の「写実＋墨と朱」 |
| 3D 化 | 3面図から多視点で形を作る（正面1枚だけだと背中が溶ける） |
| 三角形 | 16,000 まで（鬼 15,909）。ボクセルで作り直す処理は使わない（細い縄が消え、棒状の破片が出た） |
| 骨 | 人型 26本（指・あご・目なし）。名前は Hips / Spine1 / Spine2 / Chest / Neck1 / Neck2 / Head / Left・Right の Shoulder・Arm・ForeArm・Hand・Leg・Shin・Foot・ToeBase |
| 大きさ | モデルは身長 1.8m・足元が原点。ゲームでの大きさは entityclasses の SizeScale で変える（鬼 1.3） |
| 色 | 2048 の画像1枚。材質は Standard、なめらかさ 0.25 |
| 動き | Walk / Run / Idle / Attack / Die の5つ。その場で動く形（RootMotion=false）。攻撃の 45% の位置に当たりの合図 "Hit" |
| 当たり判定 | physicsbodies.xml の wafuuSomaStandard（骨11本にコライダーとラグドール） |
| Unity | 2022.3 系。タグはゲームと同じ並び。1つの AssetBundle（Resources/WafuuEntities.unity3d）にまとめる |
| ゲームでの確認 | 出して、歩く・追う・攻撃で体力が減る・倒れるまでを撮る。速さ（m/s）と fps を記録する |

### 鬼の実測
- 3D 化 240秒（GPU 最大 11.5GB）、骨入れ 約40秒、Unity でまとめる 約30秒
- ゲーム内: 歩き 0.48m/s・追う 1.19m/s・60fps、攻撃 1発15

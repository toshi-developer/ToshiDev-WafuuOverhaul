# Asset credits / 素材の出どころ

この MOD に含まれる素材ごとに、作り方・元・ライセンスを書く。
出どころと利用条件がはっきりしない素材は入れない。

| 素材 | 作り方・元 | ライセンス |
|---|---|---|
| Config/*.xml・Localization | 自作 | MIT（LICENSE） |
| 食べ物のアイコン 13個（foodKatsudon ほか） | イラスト: のい | 作者の許可を得てこの MOD に同梱。MIT の対象外（MOD から取り出して別の用途に使うときは作者に確認） |
| 画面の部品・背景・ロゴ（UIAtlases/WafuuUIAtlas・WafuuMenuAtlas、Resources の wafuuMenuBg・wafuuLogo） | 画像生成で自作（背景2枚・ロゴ・和紙の質感・筆の帯と雲の飾りを描き、背景を抜いて元と同じ大きさに組んだ）。画風は版本の墨線＋朱 | MIT |

## 作り直した素材

| 素材 | 作り方・元 | ライセンス |
|---|---|---|
| 妖怪の 3D モデル（Resources/WafuuEntities.unity3d の WafuuOni・WafuuKusamusha・WafuuGaki・WafuuKappa・WafuuTanuki・WafuuHannya・WafuuOnryo） | 設定画（正面・後ろ・横）を画像生成で自作 → TRELLIS.2 / Pixal3D（ComfyUI）で 3D 化 → Blender で面を減らし骨を入れ、Unity 2022.3 でまとめた | MIT |
| アイテムのアイコン 134個（UIAtlases/ItemIconAtlas の食べ物13個以外） | 画像生成で自作（16個ずつ表に描き、切り分けて背景を抜き 160px に）。画風は版本の墨線＋朱（docs/art-direction.md） | MIT |
| 置物・扉・武器・手に持つ品の 3D モデル（Resources/WafuuProps.unity3d） | 置物: 設定画を画像生成で自作 → TRELLIS.2（ComfyUI）で 3D 化 → Blender で面を減らした。扉: 正面の絵を画像生成で自作し、Unity で板と開け閉めの動きを作った。箪笥・台所・かまど・囲炉裏: Blender で箱を組み、面の絵だけ画像生成。掛け軸: 自作の設定画の絵を板に貼った。盆栽: Blender で形を組み、模様だけ画像生成。武器16種（刀・太刀・妖刀・木刀・金棒・鬼の金棒・鎖鎌・竹槍・薙刀・十文字槍・種子島・和弓・半弓・手裏剣・苦無・煙玉）: Blender で形を組み、模様（柄巻き・鋼・鉄・真鍮・白木・黒漆・暗い鋼・革・竹・朱漆・組紐・樫）だけ画像生成。手に持つ食べ物・薬・妖怪の素材25種（汁椀・麺鉢・丼・角皿・小鉢・竹皮の包み・徳利・湯呑み・布袋・笊・合子・お守り・巻物・鬼の角・怨霊の玉・河童の皿・毛皮・薬草・玉鋼・刀身・般若の面）: Python で形を組み、模様（漆・染付・焼き締め・竹皮・麻・笊・白木・ご飯・味噌汁・煮物・お茶・揚げ物・焼き魚・薬草・角・うどん・そば・ラーメン・おでん・般若の面の顔）だけ画像生成 | MIT |
| 防具の 3D モデル（Resources/WafuuArmor.unity3d） | 足軽・侍・大将の甲冑と般若の面・狸の蓑: Python で形を組み（バニラのメッシュは不使用）、形は組ごとに画像生成で描いた三面図の輪郭に合わせた。模様（威・黒漆・兜の鉢・藍染・金箔・革・麻・藁・狸の毛皮・羅紗・金襴）と般若の面の顔の絵だけ画像生成。忍の4品はゲーム本体の隠密装備を参照するだけで、MOD には入れていない | MIT |
| 建材ブロックの見た目 | ゲーム本体の絵（painting.xml の番号）を指定しているだけ。画像は同梱していない | — |
| 妖怪の動き（歩き・走り・待機・攻撃・死亡。7体共通） | Mesh2Motion の動き（zombie-walk / zombie-run / zombie-idle / zombie-scratch / death-a）を骨格に合わせて変換 | 元は CC0（Mesh2Motion） |
| 演出（妖怪の墨散り・攻撃の合図の光・鬼火、刀の墨の斬撃。Resources/WafuuEntities.unity3d の中） | 絵は Python で自作（flipbook.py）、粒の動きは Unity の ParticleSystem で組んだ | MIT |

- Mesh2Motion: https://github.com/Mesh2Motion/mesh2motion-app （動きと骨は CC0、コードは MIT）
- 3D 化に使ったモデルの利用条件（TRELLIS.2 は MIT、画像の特徴を読む DINOv3 は Meta の DINOv3 License）は、配布の前にもう一度確かめる

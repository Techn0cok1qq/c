# Coka Client(Nintendo Switch Edition)使い方

## 目次
1. 対応環境と導入
2. 基本操作
3. 画面(UI)の構成
4. UI設定とHUD
5. 全モジュール
6. 本体内蔵チート
7. 常時有効の機能
8. ファイルの置き場所と指定方法
9. 困ったとき

---

## 1. 対応環境と導入

| 項目 | 内容 |
|---|---|
| ゲーム | Minecraft: Nintendo Switch Edition **1.0.17** |
| タイトルID | `01006BD001E06000` |
| Build ID | `5176E298CDD82227` |
| 必要なもの | Atmosphère を導入した本体 |

別バージョンでは、多くの機能が「Game build differs」と表示して動きません。チェックのない箇所は不具合の原因になり得るので、1.0.17で使ってください。

## 2. 基本操作

### メニューの開閉
- **ZR + 十字キー上**
- または画面右上の **K ボタン**をタッチ

メニューを開いている間、ゲームは入力を受け付けません。

### メニュー内の操作

| 操作 | 動き |
|---|---|
| L / R | カテゴリ切り替え |
| 十字キー / 左スティック | カード選択(横3列) |
| A | ON / OFF |
| X | 選択中の項目の設定を開く |
| B | 閉じる / 戻る |
| Y | モジュール画面と HUD Editor の切り替え |
| − | Nick Changer(名前変更) |
| 右スティック上下 | スクロール |
| タッチ | ボタンを押す、ドラッグでスクロール |

### 設定画面の操作

| 操作 | 動き |
|---|---|
| 上下 | 項目を選ぶ |
| 左右 | 値を変える(色の行は次の色) |
| A | 数字キーボードで入力(色の行は虹色 ON/OFF) |
| ZL / ZR | カラーパレットの段を移動 |
| Y | View on screen(メニューを隠し、ゲームを見ながら調整) |
| B | 戻る |

値の刻みは、範囲が100を超えると5、1000を超えると50です(サウンド設定は常に1)。

**View on screen 中**:表示系(FPS、CPS、ItemHUD、EffectHUD、KeyStrokes など)は、左スティックで移動、L / R でサイズ変更できます。

---

## 3. 画面の構成

左側がカテゴリ、右上が `HUD Editor` / `Modules` / `Nick Changer` のボタン、下がステータス表示です。

| タブ | 内容 |
|---|---|
| COMBAT | 戦闘系 |
| MOVEMENT | 移動系 |
| RENDER | 見た目・HUD |
| WORLD | ワールド系 + 時間・天気ボタン |
| PLAYER | プレイヤー系 + 便利ツール |
| ITEM | アイテム系 |
| CHAT | チャット履歴と送信 |
| MISC | その他 |
| PLAYER INFO | ワールド内のプレイヤー一覧 |
| ANIMATION | マントアニメーション |
| SETTINGS | 保存・診断 |

### PLAYER タブの Player tools
- `Invulnerable`(無敵)、`Allow flying`(飛行許可)、`Flying now`(飛行中)、`Instant build`
- `No fall damage`(落下ダメージなし。これは保存されます)
- `Fly speed`、`Walk speed` のスライダー
- `Heal`、`Fill food`
- 現在座標と、`Up 10` / `Down 10` / `Up 50`

### WORLD タブの World tools
- 時間:`Morning` / `Noon` / `Evening` / `Midnight`
- 天気:`Clear` / `Rain` / `Thunder`

### CHAT タブ
- 十字キー上下:履歴スクロール
- A または入力欄タップ:キーボードを開いて送信(WorldChat)

### PLAYER INFO タブ
名前、顔、座標、HP、XUID を表示します。上下で選び、X か A で操作ウィンドウを開きます。

| 操作 | 内容 |
|---|---|
| Teleport | その人の位置へ移動(読み込み範囲内のみ) |
| Remember / Forget Name | 名前を記憶 / 解除 |
| Save Skin | スキンをPNGで保存 |

### Nick Changer
ヘッダーのボタンか **−** で開き、新しい名前を入力します(最大38文字、漢字可)。

---

## 4. UI設定とHUD

`HUD Editor` ボタン(または Y)で開きます。

### HUD
| 項目 | 内容 |
|---|---|
| Show FPS | FPSを表示 |
| Show coordinates (XYZ) | 座標を表示 |
| Move on screen | メニューを隠して、箱を指でドラッグ(B で完了) |
| Reset positions | 位置を初期化 |

### UI settings

| 項目 | 初期値 | 範囲 | 内容 |
|---|---|---|---|
| Accent color | 0,200,255 | RGB + 虹色 | アクセント色 |
| Module ON color | 0,140,210 | RGB | ON のカード |
| Module OFF color | 34,41,56 | RGB | OFF のカード |
| Cursor color | 255,220,60 | RGB | 選択枠 |
| Background color | 18,23,36 | RGB | 背景 |
| Sidebar color | 12,17,27 | RGB | 左の帯 |
| Menu opacity | 94 | 40〜100 | 不透明度 |
| Notification size | 100 | 50〜250 | 通知の大きさ(%) |
| Logo size | 100 | 50〜250 | メニュー内ロゴ(%) |
| Screen logo | 1 | 0/1 | 画面右上のロゴ |
| Screen logo size | 100 | 25〜300 | そのサイズ(%) |
| Menu button (K) | 1 | 0/1 | K ボタンの表示 |

色はパレット(12列×4段)から選べます。細かく指定するときは `RGB numbers (fine tune)`、初期化は `Reset UI colours` です。

---

## 5. 全モジュール

表の「設定」は **名前(初期値 / 範囲)** の順です。「一度だけ」は、ONにすると実行して自動でOFFに戻るものです。

### COMBAT

| モジュール | 使い方 |
|---|---|
| **Block Hit** | 食事・飲み物・弓・剣ガード中でも攻撃できる |
| **FastZL** | ZL 長押しで、使う・置くを毎tick連打 |
| **FastZR** | ZR 長押しで、攻撃を毎tick連打 |
| **PerfectArmor** | 防具が欠けると自動で作って装備。ホットバーに空きが必要 |
| **TPAura** | ボタンを押している間、視線の先(最大500ブロック)の生き物を攻撃。遠ければ移動して戻る |

**Block Hit の設定**
- Eat/Drink Height(-10 / -50〜50):食事中の手の高さ
- Bow Height(-10 / -50〜50):弓の高さ
- Swing animation(1 / 0〜1):振りモーション
- Fast swing(7 / 0〜7):速い振りの対象。1=ガード、2=食事、4=弓を足した値
- Fast swing speed %(200 / 50〜1000)

**PerfectArmor の設定**
- Auto craft(1 / 0〜1):自動で作成・装備
- Auto drop slot 8(0 / 0〜1):**8番スロットの中身を毎tick捨てる**ので注意

**TPAura の設定**
- Button(5=ZR / 0〜15)
- Button2(0=なし / 0〜16)
- Interval ticks(0 / 0〜20):攻撃間隔
- Critical(0 / 0〜1)
- Target(0 / 0〜2):0=モブ、1=モブとプレイヤー、2=プレイヤー

| ボタン | LStick | RStick | L | R | ZL | ZR | 上 | 下 | 左 | 右 | A | B | X | Y | + | − |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Button の値 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| Button2 の値 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |

### MOVEMENT

| モジュール | 使い方 | 設定 |
|---|---|---|
| **BoatFly** | ボートに乗り、左スティックで視線方向へ飛ぶ。A で3.2倍 | Speed x0.1(5 / 0〜100) |
| **MinecartFly** | トロッコ版。**ホスト専用**。ブロックを通り抜ける | Speed x0.1(5 / 0〜100) |
| **Neck360** | 上下の視点制限を±180度にする | なし |

### RENDER(表示)

| モジュール | 使い方 |
|---|---|
| **BlockOutline** | 見ているブロックの枠線に色を付ける |
| **ChangeFov** | 視野角を変える |
| **Custom Inventory** | インベントリ画面を Java版の画像に差し替える |
| **CustomSky** | 空を自作画像にする |
| **EffectHUD** | ポーション効果と残り時間を表示 |
| **HitBox** | 当たり判定の箱を表示 |
| **ItemHUD** | 手持ちと防具の個数・耐久値を表示 |
| **Item Physics** | 落ちたアイテムが地面に寝る |
| **KeyStrokes** | 押しているキーを表示 |
| **NoFire** | 一人称の炎を下げる |
| **NoTotemAnim** | 不死のトーテムの演出を消す |
| **ShowCPS** | クリック数/秒を表示 |
| **ShowFPS** | FPSを表示 |
| **SkinSizeChange** | プレイヤーモデルの大きさを変える |
| **TimeChanger** | 見た目の時間だけを変える |
| **Zoom** | ボタン長押しでズーム |

**BlockOutline**:Outline red / green / blue(255 / 0〜255)、Rainbow(1 / 0〜1)、Rainbow speed(4 / 1〜10)

**ChangeFov**:FOV(50 / 0〜100)。0=標準、50=1.5倍、100=2倍

**Custom Inventory**
- Image(1 / 1〜64):使う画像。名前順で、メニューにはファイル名が出る
- Hide game panel(1 / 0〜1):元のパネルを隠す
- Layout(0 / 0〜2):0=画像から自動、1=1.9以降、2=1.8

**CustomSky**
- Rotation speed(10 / 0〜100):1 = 毎秒0.06度
- Rotate clockwise(0 / 0〜1)
- Max face size(512 / 64〜1024)
- Reload images(0 / 0〜1):値を切り替えると読み直す

**EffectHUD**:X permille(10)、Y permille(250)、Size percent(100 / 50〜300)

**HitBox**:Box red / green / blue(255)、Rainbow(0)、Rainbow speed(4 / 1〜10)

**ItemHUD**
- Layout(0):0=縦、1=横
- Durability(2):0=なし、1=バー、2=バーと数値
- Size percent(100 / 50〜300)
- X permille(6)、Y permille(350)
- Held item(0):手持ちを 0=先頭、1=末尾

**Item Physics**:Air spin(20 / 0〜60):空中の回転速度。0で回転なし

**KeyStrokes**
W A S D は左スティック、LMB は ZR、RMB は ZL、Space は A に対応します。
- Size percent(100)、X permille(20)、Y permille(650)、Rounding(5 / 0〜10)
- Mouse buttons(1)、Show CPS(1)
- Letter size %(100)、CPS text size %(60)
- Background の色(80,0,64)、rainbow(0)、opacity %(50)
- Active(押下中)の色(255,46,223)、rainbow(0)、opacity %(50)
- Text の色(255,255,255)、rainbow(0)
- Rainbow speed(4 / 1〜10)

**NoFire**:Low Fire(100 / 0〜100)。100が一番低い

**ShowCPS**
- Buttons(0):0=左(ZR)、1=右(ZL)、2=両方
- Mode(0):0=ゲーム風の文字、1=枠付き
- Size(100)、X permille(6)、Y permille(50)

**ShowFPS**:Mode(0、CPSと同じ意味)、Size(100)、X permille(6)、Y permille(10)

**SkinSizeChange**:size x0.1(5 / 0〜100)。5=0.5倍。標準は約0.94倍

**TimeChanger**
- Time(18000 / 0〜23999):6000=正午、18000=真夜中
- Moon phase(0 / 0〜8):0=標準、1=満月、5=新月
- Transition(6 / 1〜30):昼夜が切り替わる秒数

**Zoom**
- Zoom level(80 / 0〜99)
- Hold key(0):0=十字下、1=十字上、2=ZL、3=ZR、4=L、5=R
- Adjust speed(5 / 1〜10)、Smoothness(5 / 1〜10)
- 押している間、十字右で拡大、左で縮小

`X/Y permille` は画面の幅・高さを1000とした位置です。

### WORLD

| モジュール | 使い方 |
|---|---|
| **3DArt** | `.vox` モデルをブロックで建てる(クリエイティブ) |
| **PixelArt** | 画像をブロック絵にする(クリエイティブ) |
| **BookChat** | 署名本を持った人の本のタイトルを全体チャットに流す(ホスト専用) |
| **Fireball Throw** | ファイヤーチャージを持って ZR で火の玉を投げる(サーバー側で処理) |
| **Sign Editor** | 看板に向かって ZL で編集画面を開く |

**PixelArt の設定と手順**
- Image(1 / 1〜9):ファイル番号
- Width / Height(0 / 0〜128):0は自動
- Mode(0):0=床、1=壁
- Facing(0 / 0〜4):0=自動、1=北、2=東、3=南、4=西
- Blocks per tick(4 / 1〜12)

画像を置く → 広い場所で向きを決める → ON。2ブロック先から作られます。

**3DArt の設定**:Model(1 / 1〜9)、Facing(0 / 0〜4)、Blocks per tick(4 / 1〜12)

**BookChat の設定**
- Name Format(1):0=`[名前]`、1=`<名前>`、2=`(名前)`、3=`名前:`
- Replace Book(1):送信後に本と羽根ペンへ置き換える(**署名本は消えます**)
- スニーク中のプレイヤーは送信されません

**Fireball Throw の設定**:Power(3 / 1〜10)、Speed %(150 / 25〜500)、Cooldown(20 / 0〜100 tick)。ON中は火の玉(ガストを含む)で火が付きません。ブロックは壊れます。

### PLAYER

| モジュール | 使い方 |
|---|---|
| **MyKillCommand** | ホストに `/kill` を送る(一度だけ) |

### ITEM

| モジュール | 使い方 |
|---|---|
| **Action Menu** | エメラルドを持って ZL → チェスト画面から 座る / 寝る / ダンス / 手を振る を選ぶ |
| **ExplosionSnowball** | 雪玉が当たると爆発 |
| **Snowballdragonbreath** | 雪玉がドラゴンブレスになる |
| **GiveItem** | アイテムを取得(一度だけ。ホスト権限が必要) |
| **ItemPaste** | 持っているアイテムをコピーして貼り付け(貼り付けはクリエイティブ) |
| **ShowItemID** | アイテム説明にIDを表示 |

**Action Menu**:Sit height(60 / 0〜100、大きいほど低い)、Show to others(1)、Dance spin(1)。ホストなら座る・寝る姿が全員に見えます。参加者側では主に自分の画面だけです。

**ExplosionSnowball**:Through Block(0 / 0〜1)、Explosion Radius(4 / 1〜31)

**GiveItem**:Item ID(166=バリア / 1〜2500)、Count(64 / 1〜64)、Aux(0 / 0〜255)、Sound(2 / 番号は付録)

**ItemPaste**:D-pad(2):0=上、1=右、2=下、3=左
- コピー:指定の十字キー + ZL
- 貼り付け:指定の十字キー + ZR(選択中のスロット)

### MISC

| モジュール | 使い方 |
|---|---|
| **AllAchievements** | 全実績を順に解除(ワールド内で。**セーブされます**) |
| **AntiCrashSkin** | 壊れたスキン・マントを破棄してクラッシュを防ぐ |
| **AntiKick** | キックの切断通知を無視(実際に接続が切れた場合、通信は戻りません) |
| **ChatSpammer** | 一定間隔でチャットを送る |
| **CustomPanorama** | タイトル背景とロゴの変更(ON/OFFに関係なく常時適用) |
| **CustomStatus** | フレンド欄のステータス文を変更(常時適用) |
| **SkinSave** | ON中、プレイヤーのスキンをPNG保存 |
| **ToMenu** | タイトルへ戻る(一度だけ。確認なし) |
| **ToggleSound** | ON/OFF 時に効果音を鳴らす |
| **不正投票** | ミニゲーム投票の1票を N 票にする |

**ChatSpammer**:Preset(0=自分で入力、1/2=定型文)、Edit message(1でキーボード)、Interval ms(1000 / 1000〜5000)

**CustomPanorama**
- Background(0〜3)
- Logo size %(100 / 25〜220)、Logo position Y(5 / 0〜80)、X(50 / 0〜100)
- Background size %(100 / 100〜200)、position X / Y(50 / 0〜100)
- Splashtxtcolor 1(b)、2(a):Minecraft のカラーコード 0〜f

**CustomStatus**:ステータス内容(0=固定、1=状態別)、言語(0=JP、1=EN)

**ToggleSound**:ON sound(9)、OFF sound(10)、Volume %(100 / 0〜300)、ON pitch %(150)、OFF pitch %(100)(pitch は 50〜300)

**不正投票**:Votes(99 / 1〜127)

### CHAT
**WorldChat**:CHAT タブからキーボードで入力して送信します(最大140文字)。全体への中継はホスト側で行います。

### ANIMATION
**AnimationCape**:マントを順番に切り替えてアニメーションにします。最初はプリセットがないので、自分で作ります。

1. ANIMATION タブ → `AnimationCape Settings` → `Create`
2. 名前を入力(最大20文字)
3. 自動で開くスキン選択画面で、マントを順に A で選ぶ(開かないときはポーズ → ヘルプ&オプション → スキン変更)
4. B で保存

| 操作 | 内容 |
|---|---|
| 上下 | 選択 |
| 左右 | 速度(1コマのtick数) |
| A | 使用 / 解除、または Create |
| X を2回 | 削除 |
| B | 戻る |

上限は10プリセット、1プリセットあたり100コマです。

---

## 6. 本体内蔵チート

モジュールと同じカード一覧に並びます。

| タブ | 名前 |
|---|---|---|
| COMBAT | Godmode | 無敵 |
| COMBAT | No Attack Animation | 攻撃モーションなし |
| MOVEMENT | Always Elytra | 常にエリトラ状態 |
| MOVEMENT | Auto Sprint | 自動ダッシュ |
| MOVEMENT | Fly | 飛行 |
| MOVEMENT | High Jump | 高くジャンプ |
| MOVEMENT | No Fall Damage | 落下ダメージなし |
| MOVEMENT | No Suffocation | 窒息なし |
| MOVEMENT | Spider | 壁登り |
| MOVEMENT | Wall Hit | 壁越し攻撃 |
| PLAYER | Full Gamemode | ゲームモード選択の制限解除 |
| RENDER | Armor HUD | 防具表示 |
| RENDER | Levelnorm | エンチャントレベル正規化 |
| RENDER | NameTags | 名札の表示変更 |
| RENDER | No Fog | 霧なし |
| RENDER | No HurtCam | 被ダメージ時の揺れなし |
| RENDER | No Particle | パーティクルなし |
| RENDER | XP | 経験値の値を指定(X で設定、100 / 0〜5000) |
| WORLD | InstantTNT | TNT即爆発 |
| WORLD | Custom Hit | 当たり判定の調整 |
| WORLD | Combo | 連続ヒットしやすくする |
| WORLD | Disable Pot | ポーション関連の無効化 |
| WORLD | Close World | ワールドの公開設定の変更 |
| WORLD | Headhand | 頭やオフハンドの装備制限の変更 |
| WORLD | FixSplash Potion | スプラッシュポーションの修正 |
| WORLD | Unlock Enchant Limit | エンチャント上限解除(10) |
| WORLD | Fast Eat | 早食い |
| MISC | AntiTexture | テクスチャパック関連の無効化 |
| MISC | EShop Bypass | eShop 関連処理のスキップ |
| ITEM | Take All | まとめて取る操作の変更 |

---

## 7. 常時有効の機能(スイッチなし)

- **HDItems**:HDの `items.png` があると、手持ち・落下アイテムも高解像度の立体になる
- **NoShop**:ストアへの導線を無効化。タイトルのストアボタンは言語設定、ランキングはスキン変更になる
- **KeyboardMode**:ゲーム内キーボードのモードを 0x9 に変更
- **起動演出**:起動時の背景と音

---

## 8. ファイルの置き場所と指定方法

### SDカード(`sd:/config/CokaClient/`)

```
config/CokaClient/
├── settings.ini              設定(自動保存)
├── logo.png                  メニューのロゴ(jpg / jpeg / bmp 可)
├── pixelart/
│   ├── 1.png                 1〜9(jpg / jpeg / bmp 可)
│   └── 2.jpg
├── 3dart/
│   └── 1.vox                 1〜9
├── custom_sky/
│   ├── day.png  night.png  dusk.png  rain.png  end.png
├── effect_icons/
│   └── inventory.png
├── Inventory img/            ← 名前にスペースあり
│   └── 好きな名前.png
├── skins/                    スキン保存先(自動)
├── animation_cape.txt        マントのプリセット(自動)
├── remembered_players.txt    記憶した名前(自動)
├── inv_nodes.txt             診断用(自動)
└── test.txt                  SD書き込みテスト(自動)
```

| 用途 | 条件 | 指定方法 |
|---|---|---|
| PixelArt | PNG / JPG / BMP。透明部分は置かない | ファイル名の番号を Image に指定 |
| 3DArt | MagicaVoxel の `.vox`、10万ボクセルまで | 番号を Model に指定 |
| CustomSky | PNG / JPG、16MBまで | ファイル名は固定 |
| EffectHUD | Java版 1.9〜1.13 の `inventory.png` | 置くだけ(なければ瓶アイコン) |
| Custom Inventory | 正方形、256の倍数、2MBまで | Image の番号(名前順) |

**CustomSky の画像配置**(横3×縦2の正方形)

| | 左 | 中 | 右 |
|---|---|---|---|
| 上段 | down | up | south |
| 下段 | east | north | west |

該当する画像がない空は、通常の見た目になります。

### HDアイテム用テクスチャ
```
sd:/atmosphere/contents/01006BD001E06000/romfs/Common/res/TitleUpdate/res/items.png
```
幅が 512 / 1024 / 2048 のとき有効です(256は標準のまま)。

### ビルド時に差し替えるファイル

| ファイル | 内容 |
|---|---|
| `kmenu/image/back.png` | 起動画面の背景(なければ暗い無地) |
| `kmenu/sound/startup.wav` | 起動音。16bit PCM WAV(なければ無音) |

差し替えたら再ビルドしてください。

### モジュールの追加
`docs/ModuleTemplate.cpp` を `kmenu/modules/<フォルダ>/名前.cpp` にコピーします。表示されるタブはフォルダではなく、コンストラクタの文字列で決まります。

| 指定 | タブ |
|---|---|
| `"COMBAT"` `"MOVE"` `"RENDER"` `"WORLD"` `"PLAYER"` | 同名のタブ(MOVE は MOVEMENT) |
| `"SYSTEM"` | ITEM |
| `"STYLE"` | MISC |

---

## 9. 困ったとき

| 症状 | 確認すること |
|---|---|
| メニューが出ない | ゲームが 1.0.17 か。`subsdk4` の置き場所が正しいか |
| モジュールが動かない | 設定画面下のステータス文を読む |
| 設定が保存されない | SETTINGS → `Test SD write` |
| すぐ保存したい | SETTINGS → `Save settings now`(一瞬止まることがあります) |
| 画像が見つからない | フォルダ名、番号、拡張子を確認 |
| 設定を初期化したい | ゲーム終了後に `settings.ini` を削除 |
| ホスト専用と出る | 自分でワールドを開く |

通常は、**メニューを閉じたときに自動保存**されます。`Close the settings file after each save` は、ゲームが長時間止まった記録があるため **OFFのまま**にしてください。

---

## 付録:サウンド番号(ToggleSound / GiveItem)

| 番号 | 音 |
|---|---|
| 0 | なし |
| 1 | ender chest open |
| 2 | level up |
| 3 | exp orb |
| 4 | anvil use |
| 5 | anvil land |
| 6 | enchant |
| 7 | totem |
| 8 | enderman warp |
| 9 | note pling |
| 10 | note bell |
| 11 | firework |
| 12 | thunder |
| 13 | explode |
| 14 | villager yes |
| 15 | wolf howl |
| 16 | wither spawn |
| 17 | finish line |
| 18 | MG01.celebration |
| 19 | MG01.chest |
| 20 | MG01.death |
| 21 | MG01.gamestart |
| 22 | MG01.grace |
| 23 | MG01.gracezero |
| 24 | MG01.lobby |
| 25 | MG01.lobbyaccent |
| 26 | MG01.lobbyzero |
| 27 | MG01.showdown |
| 28 | MG01.startcountdown |
| 29 | MG02.death |
| 30 | MG02.falling |
| 31 | MG02.gameend |
| 32 | MG02.gamestart |
| 33 | MG02.showdown |
| 34 | MG02.startcountdown |
| 35 | MG03.bestScore |
| 36 | MG03.bestTime |
| 37 | MG03.boost |
| 38 | MG03.checkpoint |
| 39 | MG03.countdownZero |
| 40 | MG03.death |
| 41 | MG03.diamondPoint |
| 42 | MG03.emeraldPointTick |
| 43 | MG03.emeraldPointTok |
| 44 | MG03.fallBig |
| 45 | MG03.fallSmall |
| 46 | MG03.farAlertSolo |
| 47 | MG03.finishLine1st |
| 48 | MG03.finishLine1stBestScore |
| 49 | MG03.finishLine1stBestTime |
| 50 | MG03.finishLine2nd |
| 51 | MG03.finishLine2ndBestScore |
| 52 | MG03.finishLine2ndBestTime |
| 53 | MG03.finishLine3rd |
| 54 | MG03.finishLine3rdBestScore |
| 55 | MG03.finishLine3rdBestTime |
| 56 | MG03.finishLineBestScore |
| 57 | MG03.finishLineBestTime |
| 58 | MG03.goldPointTick |
| 59 | MG03.goldPointTok |
| 60 | MG03.hit |
| 61 | MG03.redAlertLoop |
| 62 | MG03.respawn |
| 63 | MG03.thermalBoost |
| 64 | MG03.winner |
| 65 | MG03.winnerAnnounce |
| 66 | ambient.cave.cave |
| 67 | ambient.weather.rain |
| 68 | block.brewing_stand.brew |
| 69 | block.chorus_flower.death |
| 70 | block.chorus_flower.grow |
| 71 | block.end_portal.spawn |
| 72 | block.end_portal_frame.fill |
| 73 | block.enderchest.close |
| 74 | block.fence_gate.close |
| 75 | block.fence_gate.open |
| 76 | block.furnace.fire_crackle |
| 77 | block.iron_door.close |
| 78 | block.iron_door.open |
| 79 | block.iron_trapdoor.close |
| 80 | block.iron_trapdoor.open |
| 81 | block.note.chime |
| 82 | block.note.flute |
| 83 | block.note.guitar |
| 84 | block.note.xylophone |
| 85 | block.shulker_box.close |
| 86 | block.shulker_box.open |
| 87 | block.waterlily.place |
| 88 | block.wooden_door.close |
| 89 | block.wooden_door.open |
| 90 | block.wooden_trapdoor.close |
| 91 | block.wooden_trapdoor.open |
| 92 | damage.fallbig |
| 93 | damage.fallsmall |
| 94 | damage.hurtflesh |
| 95 | dig.cloth |
| 96 | dig.grass |
| 97 | dig.gravel |
| 98 | dig.sand |
| 99 | dig.snow |
| 100 | dig.stone |
| 101 | dig.wood |
| 102 | enchant.thorns.hit |
| 103 | entity.armorstand.break |
| 104 | entity.armorstand.hit |
| 105 | entity.boat.paddle_land |
| 106 | entity.boat.paddle_water |
| 107 | entity.bobber.retrieve |
| 108 | entity.bobber.throw |
| 109 | entity.cow.milk |
| 110 | entity.endereye.death |
| 111 | entity.endereye.launch |
| 112 | entity.evocation_fangs.attack |
| 113 | entity.evocation_illager.ambient |
| 114 | entity.evocation_illager.cast_spell |
| 115 | entity.evocation_illager.death |
| 116 | entity.evocation_illager.hurt |
| 117 | entity.evocation_illager.prepare_attack |
| 118 | entity.evocation_illager.prepare_summon |
| 119 | entity.evocation_illager.prepare_wololo |
| 120 | entity.guardian.idle |
| 121 | entity.horse.eat |
| 122 | entity.husk.death |
| 123 | entity.husk.hurt |
| 124 | entity.husk.idle |
| 125 | entity.husk.step |
| 126 | entity.illusion_illager.ambient |
| 127 | entity.illusion_illager.cast_spell |
| 128 | entity.illusion_illager.death |
| 129 | entity.illusion_illager.hurt |
| 130 | entity.illusion_illager.mirror_move |
| 131 | entity.illusion_illager.prepare_blindness |
| 132 | entity.illusion_illager.prepare_mirror |
| 133 | entity.itemframe.additem |
| 134 | entity.itemframe.break |
| 135 | entity.itemframe.place |
| 136 | entity.itemframe.removeitem |
| 137 | entity.itemframe.rotateitem |
| 138 | entity.leashknot.break |
| 139 | entity.leashknot.place |
| 140 | entity.llama.ambient |
| 141 | entity.llama.angry |
| 142 | entity.llama.death |
| 143 | entity.llama.eat |
| 144 | entity.llama.hurt |
| 145 | entity.llama.spit |
| 146 | entity.llama.step |
| 147 | entity.llama.swag |
| 148 | entity.painting.break |
| 149 | entity.painting.place |
| 150 | entity.parrot.ambient |
| 151 | entity.parrot.death |
| 152 | entity.parrot.eat |
| 153 | entity.parrot.fly |
| 154 | entity.parrot.hurt |
| 155 | entity.parrot.step |
| 156 | entity.player.attack.crit |
| 157 | entity.player.attack.knockback |
| 158 | entity.player.attack.strong |
| 159 | entity.player.attack.sweep |
| 160 | entity.player.attack.weak |
| 161 | entity.player.hurt_drown |
| 162 | entity.player.hurt_on_fire |
| 163 | entity.polarbear.babyidle |
| 164 | entity.polarbear.death |
| 165 | entity.polarbear.hurt |
| 166 | entity.polarbear.idle |
| 167 | entity.polarbear.step |
| 168 | entity.polarbear.warning |
| 169 | entity.rabbit.attack |
| 170 | entity.rabbit.hop |
| 171 | entity.rabbit.hurt |
| 172 | entity.rabbit.idle |
| 173 | entity.shulker.ambient |
| 174 | entity.shulker.close |
| 175 | entity.shulker.death |
| 176 | entity.shulker.hurt |
| 177 | entity.shulker.hurt_closed |
| 178 | entity.shulker.open |
| 179 | entity.shulker.shoot |
| 180 | entity.shulker_bullet.hit |
| 181 | entity.snowman.ambient |
| 182 | entity.snowman.death |
| 183 | entity.snowman.hurt |
| 184 | entity.squid.death |
| 185 | entity.squid.hurt |
| 186 | entity.squid.idle |
| 187 | entity.stray.death |
| 188 | entity.stray.hurt |
| 189 | entity.stray.idle |
| 190 | entity.stray.step |
| 191 | entity.vex.charge |
| 192 | entity.vex.death |
| 193 | entity.vex.hurt |
| 194 | entity.vex.idle |
| 195 | entity.vindication_illager.ambient |
| 196 | entity.vindication_illager.death |
| 197 | entity.vindication_illager.hurt |
| 198 | entity.witch.death |
| 199 | entity.witch.drink |
| 200 | entity.witch.hurt |
| 201 | entity.witch.idle |
| 202 | entity.witch.throw |
| 203 | fire.fire |
| 204 | fire.ignite |
| 205 | fireworks.blast_far |
| 206 | fireworks.large_blast |
| 207 | fireworks.large_blast_far |
| 208 | fireworks.launch |
| 209 | fireworks.twinkle |
| 210 | fireworks.twinkle_far |
| 211 | game.hostile.die |
| 212 | game.hostile.hurt_fall_big |
| 213 | game.hostile.hurt_fall_small |
| 214 | game.hostile.swim |
| 215 | game.hostile.swim_splash |
| 216 | game.player.hurt_fall_big |
| 217 | game.player.swim |
| 218 | game.player.swim_splash |
| 219 | item.armor.equip_chain |
| 220 | item.armor.equip_diamond |
| 221 | item.armor.equip_generic |
| 222 | item.armor.equip_gold |
| 223 | item.armor.equip_iron |
| 224 | item.armor.equip_leather |
| 225 | item.bottle.empty |
| 226 | item.bottle.fill |
| 227 | item.bottle.fill_dragonbreath |
| 228 | item.bucket.empty |
| 229 | item.bucket.empty_lava |
| 230 | item.bucket.fill |
| 231 | item.bucket.fill_lava |
| 232 | item.elytra.flying |
| 233 | item.hoe.till |
| 234 | item.shield.block |
| 235 | item.shovel.flatten |
| 236 | liquid.lava |
| 237 | liquid.lavapop |
| 238 | liquid.swim |
| 239 | liquid.water |
| 240 | minecart.base |
| 241 | minecart.inside |
| 242 | mob.bat.death |
| 243 | mob.bat.hurt |
| 244 | mob.bat.idle |
| 245 | mob.bat.takeoff |
| 246 | mob.blaze.breathe |
| 247 | mob.blaze.death |
| 248 | mob.blaze.hit |
| 249 | mob.cat.hiss |
| 250 | mob.cat.hit |
| 251 | mob.cat.meow |
| 252 | mob.cat.purr |
| 253 | mob.cat.purreow |
| 254 | mob.chicken.hurt |
| 255 | mob.chicken.idle |
| 256 | mob.chicken.plop |
| 257 | mob.chicken.step |
| 258 | mob.cow.hurt |
| 259 | mob.cow.idle |
| 260 | mob.cow.step |
| 261 | mob.creeper.death |
| 262 | mob.creeper.hurt |
| 263 | mob.enderdragon.end |
| 264 | mob.enderdragon.growl |
| 265 | mob.enderdragon.hit |
| 266 | mob.enderdragon.wings |
| 267 | mob.enderman.scream |
| 268 | mob.enderman.stare |
| 269 | mob.endermen.death |
| 270 | mob.endermen.hit |
| 271 | mob.endermen.idle |
| 272 | mob.ghast.charge |
| 273 | mob.ghast.death |
| 274 | mob.ghast.fireball |
| 275 | mob.ghast.moan |
| 276 | mob.ghast.scream |
| 277 | mob.guardian.attack |
| 278 | mob.guardian.curse |
| 279 | mob.guardian.death |
| 280 | mob.guardian.elder_death |
| 281 | mob.guardian.elder_hit |
| 282 | mob.guardian.elder_idle |
| 283 | mob.guardian.flop |
| 284 | mob.guardian.hit |
| 285 | mob.guardian.land_death |
| 286 | mob.guardian.land_hit |
| 287 | mob.guardian.land_idle |
| 288 | mob.horse.angry |
| 289 | mob.horse.armor |
| 290 | mob.horse.breathe |
| 291 | mob.horse.death |
| 292 | mob.horse.donkey.angry |
| 293 | mob.horse.donkey.death |
| 294 | mob.horse.donkey.hit |
| 295 | mob.horse.donkey.idle |
| 296 | mob.horse.gallop |
| 297 | mob.horse.hit |
| 298 | mob.horse.idle |
| 299 | mob.horse.jump |
| 300 | mob.horse.land |
| 301 | mob.horse.leather |
| 302 | mob.horse.skeleton.death |
| 303 | mob.horse.skeleton.hit |
| 304 | mob.horse.skeleton.idle |
| 305 | mob.horse.soft |
| 306 | mob.horse.wood |
| 307 | mob.horse.zombie.death |
| 308 | mob.horse.zombie.hit |
| 309 | mob.horse.zombie.idle |
| 310 | mob.irongolem.death |
| 311 | mob.irongolem.hit |
| 312 | mob.irongolem.throw |
| 313 | mob.irongolem.walk |
| 314 | mob.magmacube.big |
| 315 | mob.magmacube.jump |
| 316 | mob.magmacube.small |
| 317 | mob.pig.death |
| 318 | mob.pig.idle |
| 319 | mob.pig.step |
| 320 | mob.rabbit.death |
| 321 | mob.sheep.idle |
| 322 | mob.sheep.shear |
| 323 | mob.sheep.step |
| 324 | mob.silverfish.hit |
| 325 | mob.silverfish.idle |
| 326 | mob.silverfish.kill |
| 327 | mob.silverfish.step |
| 328 | mob.skeleton.death |
| 329 | mob.skeleton.hurt |
| 330 | mob.skeleton.idle |
| 331 | mob.skeleton.step |
| 332 | mob.slime.attack |
| 333 | mob.slime.big |
| 334 | mob.slime.small |
| 335 | mob.spider.death |
| 336 | mob.spider.idle |
| 337 | mob.spider.step |
| 338 | mob.villager.death |
| 339 | mob.villager.haggle |
| 340 | mob.villager.hit |
| 341 | mob.villager.idle |
| 342 | mob.villager.no |
| 343 | mob.wither.death |
| 344 | mob.wither.hurt |
| 345 | mob.wither.idle |
| 346 | mob.wither.shoot |
| 347 | mob.wolf.bark |
| 348 | mob.wolf.death |
| 349 | mob.wolf.growl |
| 350 | mob.wolf.hurt |
| 351 | mob.wolf.panting |
| 352 | mob.wolf.shake |
| 353 | mob.wolf.step |
| 354 | mob.wolf.whine |
| 355 | mob.zombie.death |
| 356 | mob.zombie.hurt |
| 357 | mob.zombie.idle |
| 358 | mob.zombie.infect |
| 359 | mob.zombie.metal |
| 360 | mob.zombie.remedy |
| 361 | mob.zombie.step |
| 362 | mob.zombie.unfect |
| 363 | mob.zombie.wood |
| 364 | mob.zombie.woodbreak |
| 365 | mob.zombiepig.angry |
| 366 | mob.zombiepig.death |
| 367 | mob.zombiepig.hurt |
| 368 | mob.zombiepig.idle |
| 369 | note.bassattack |
| 370 | note.bd |
| 371 | note.harp |
| 372 | note.hat |
| 373 | note.snare |
| 374 | portal.portal |
| 375 | portal.travel |
| 376 | portal.trigger |
| 377 | random.anvil_break |
| 378 | random.bow |
| 379 | random.bowhit |
| 380 | random.break |
| 381 | random.breath |
| 382 | random.burp |
| 383 | random.chestclosed |
| 384 | random.chestopen |
| 385 | random.click |
| 386 | random.door_close |
| 387 | random.drink |
| 388 | random.eat |
| 389 | random.fizz |
| 390 | random.fuse |
| 391 | random.glass |
| 392 | random.pop |
| 393 | random.splash |
| 394 | random.successful_hit |
| 395 | step.cloth |
| 396 | step.grass |
| 397 | step.gravel |
| 398 | step.ladder |
| 399 | step.sand |
| 400 | step.snow |
| 401 | step.stone |
| 402 | step.wood |
| 403 | tile.piston.in |
| 404 | tile.piston.out |

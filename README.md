# mt-41rp split ファームウェア（ZMK）

[mt-41rp split](https://github.com/os55010-org/mt-41rp-split)（左右分割・無線・35キー＋トラックボール）用の ZMK 設定。
格子配列（`left/`・`right/`）とカラムスタッガード（`stagger/`）の**両方の基板に同じファームウェア**を書き込める（回路が同じで、違うのはキーの位置だけ）。
[mt42](https://github.com/os55010/mt42) / [ortho42tb](https://github.com/os55010/ortho42tb) をもとにしている。

## 構成
- MCU: Seeed XIAO nRF52840 × 2（BLE 分割）
- **右手（トラックボール側）がセントラル**。ホストとの接続、ZMK Studio、トラックボールの処理は右手で行う
- トラックボール: PAW3222（[zmk-driver-paw3222](https://github.com/os55010/zmk-driver-paw3222)）。向きは、センサーの出力を 180° 回したあと、さらに時計回りに 90° 回している（`mt41rp_split_right.overlay`）

## ビルド
GitHub Actions（`.github/workflows/build.yml`）で次の 4 つがビルドされる。

| ファイル | 書き込み先 |
|---|---|
| `mt41rp_split_right-xiao_ble_zmk-zmk.uf2`（Studio 有効） | 右手 |
| `mt41rp_split_left-xiao_ble_zmk-zmk.uf2` | 左手 |
| `seqpad-xiao_ble_zmk-zmk.uf2` | sequencer pad（下の「sequencer pad」） |
| `settings_reset-xiao_ble_zmk-zmk.uf2` | ペアリングをやり直すとき左右両方に |

## キーの位置番号
```
  0  1  2  3  4          5  6  7  8  9
 10 11 12 13 14         15 16 17 18 19
 20 21 22 23 24         25 26 27 28 29
          30 31 32   33 34 (TB)
```
30〜32 は左手の親指（外側から）、33・34 は右手の親指（内側から）、TB はトラックボール。

- ZMK Studio の絵（キーの配置）は「Ortholinear」と「Column stagger」の 2 つを入れてある。既定は Ortholinear で、Studio で切り替えられる。どちらを選んでもキーの動作は同じ。
- Ctrl / Win / Alt / Shift はホームロウの長押し: A / S / D / F = Ctrl / Win / Alt / Shift、J / K / L = Ctrl / Win / Alt。L の右のキーは Shift（長押しではなく、ふつうの Shift）。
  反対の手のキー（か親指）を一緒に押したときだけ修飾になる（例: Ctrl+C は J を押したまま C）。
- CapsLock: 右下の端のキーを押したまま G（位置 14）。ホスト側で CapsLock がオンのままになったときの解除にも使う。
- ブートローダー: BLUETOOTH レイヤー（右下の端のキーの長押し）で、右手は P の位置（位置 9）、左手は外側の親指（位置 30、Esc のキー）。

## レイヤー（`config/mt41rp_split.keymap`）
| 番号 | 名前 | 入り方 | 内容 |
|---|---|---|---|
| 0 | DEFAULT | ― | QWERTY。M の右 2 つはマウスの左・右クリック |
| 1 | FUNCTION | 親指の Esc か Enter の長押し | 記号と矢印、PageUp / PageDown、かな・英数 |
| 2 | NUMBER | 親指の Space の長押し | 左手に 1〜9、左の外側の親指が 0 |
| 3 | BLUETOOTH | 右下の端のキー（位置 29）の長押し | 接続先の切り替え（1 段目の左 5 つ）、CapsLock（G の位置）、全消去（Z の位置）、ブートローダー |
| 4 | layer_4 | （キーからは入らない） | マウスの中・戻る・進むボタン |
| 5 | SCROLL | 親指の Tab の長押し | 右手に矢印 |
| 6 | layer_6 | （キーからは入らない） | 右手のホームロウに Ctrl / Win / Alt |

親指は、左手が外側から Esc・Space・Tab、右手が内側から BackSpace・Enter。
レイヤー 1〜5 にいる間は、トラックボールがスクロールになる（`mt41rp_split_right.overlay` の `scroller`）。

## ピンアサイン（ハードウェアの README と基板のネットから確認）
| ネット | 左手 | 右手 |
|---|---|---|
| row1〜row4 | D0〜D3（P0.02 / P0.03 / P0.28 / P0.29） | 同左 |
| col1〜col5 | D6〜D10（P1.11〜P1.15）。col1 が外側（小指） | 同左。col1 が内側（人差し指） |
| 親指の行（row4） | col3〜col5 | col2・col3 |
| sdio / sclk | ― | D4（P0.04）/ D5（P0.05） |
| cs / mot | ― | NFC1（P0.09）/ NFC2（P0.10） |

- マトリクスは COL2ROW。右手は `col-offset = <5>` で、全体を 4 行 × 10 列として扱う
- 右手は NFC ピンを GPIO に使うので、overlay に `&uicr { nfct-pins-as-gpios; };` を入れている
- D6 / D7 を col に使うので `xiao_serial` は無効化している

## 状態 LED（XIAO の RGB LED、`src/status_leds.c`）
| 状態 | LED |
|---|---|
| バッテリーに充電中 | 緑で点灯 |
| ペアリング中 | 青で点滅（0.5 秒ごと） |

- 充電中かどうかは、XIAO の充電 IC（BQ25101）の CHG 出力（P0.17）で判定する。USB をつないでいても、バッテリーがない・満充電なら消える
- ペアリング中の判定
  - 右手: 今の BT プロファイルにホストが登録されていない（`&bt BT_CLR` 後など）
  - 左手: まだ右手とボンディングされておらず、つながっていない（settings_reset 後など）
- 色やピンを変える: `mt41rp_split.dtsi` の `status_leds` ノード（led0 = 赤, led1 = 緑, led2 = 青）
- 無効にする: conf に `CONFIG_MT41RP_STATUS_LEDS=n`

## sequencer pad（`config/boards/shields/seqpad/`、`config/seqpad.keymap`）
[sequencer](https://sequencer.web.os55010.net) 用のコントローラ（[mt-41rp-split の sequencer-pad](https://github.com/os55010-org/mt-41rp-split/tree/main/sequencer-pad)）。
12×4 キーと押し込み付きロータリーエンコーダ 2 個の、分割でない BLE キーボード。

- MCU: Seeed XIAO nRF52840 **Plus**（フレキ基板 `xiao-plus-fpc` にのせる）。ボードは `xiao_ble` のまま使い、Plus で増えたピンは `&gpio1 3` のように直接書いている
- 位置番号: 0 = 左のノブの押し込み、1 = 右のノブの押し込み、2〜49 = キー（左上から右へ、12 個ずつ 4 段）
- マトリクスは 7 行 × 8 列（XIAO Plus で使える GPIO が 19 本なので、行 4 + 列 12 は引けない）。左 6 列 = row1〜4 × col1〜6、右 6 列 = row5〜7 × col1〜8、ノブの押し込み = row1 × col7（左）と row2 × col7（右）

| ネット | XIAO | nRF52840 |
|---|---|---|
| row1〜row4 | D0〜D3 | P0.02 / P0.03 / P0.28 / P0.29 |
| row5〜row7 | D11 / D12 / D13（Plus） | P0.15 / P0.19 / P1.01 |
| col1〜col5 | D6〜D10 | P1.11〜P1.15 |
| col6 / col7 / col8 | D17 / D18 / D15（Plus。D15 は NFC2） | P1.03 / P1.05 / P0.10 |
| 左のノブ A / B | D4 / D5 | P0.04 / P0.05 |
| 右のノブ A / B | D19 / D14（Plus。D14 は NFC1） | P1.07 / P0.09 |

- D14・D15 は NFC のピンなので、overlay に `&uicr { nfct-pins-as-gpios; };` を入れている
- D16（P0.31）は電池の電圧を読むピンなので使っていない

### キーマップ
レイヤーは 2 つで、**左のノブを押すと切り替わる**。切り替えるときにアプリの「鍵盤モード」を入れる F13 / 切る F14 も送るので、パッドとアプリの状態がそろう。

**操作**（起動したとき）
```
 1選択   2鉛筆    3分割  4消しゴム 全体表示 ?      BT1  BT2        BT3  BT消去  USB/BLE ブート
 戻す    やり直す コピー 貼り付け  全選択   複製   ―    ―          ―    ―       ―       ―
 スナップ メトロ  ループ Delete    ―        ―      ↑    BackSpace  ―    ―       ―       ―
 Shift   Esc      保存   再生      ―        ←      ↓    →          ―    ―       ―       ―
```

**鍵盤**: 48 キーが 4 オクターブの鍵盤。横 12 キーが半音 12 個（左が C）で、いちばん下の段が C2〜、上の段ほど 1 オクターブ高い。
送るのは US 配列の上 4 段と同じ場所のキー（`1`〜`=`、`Q`〜`]`、`A`〜`\`、`` ` `` `Z`〜`/` と `NON_US_BSLH`）で、アプリは場所（`KeyboardEvent.code`）で音を決める。

- 左のノブ: 回す = ← / →、押す = レイヤーの切り替え。右のノブ: 回す = 横に縮小 / 拡大（Ctrl + `-` / Ctrl + テンキーの `+`）、押す = 全体を表示（Ctrl+0）
- 同時に鳴らせるのは 6 音まで（ZMK の標準の HID レポート）
- エンコーダは 20 クリック・20 パルスの EC11 / EC12 を想定（`steps = <80>`、`triggers-per-rotation = <20>`）。回す向きが逆なら `seqpad.overlay` の `a-gpios` と `b-gpios` を入れ替える
- **実機ではまだ動かしていない**（ビルドが通ることだけ確認）

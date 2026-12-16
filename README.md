# AH3X Toolkit

[English](#english) · [日本語](#日本語)

## English

AH3X Toolkit is a training and match analysis mod for the Windows Steam version of *Arcana Heart 3 LOVEMAX SIXSTARS!!!!!! XTEND*. Review inputs and frame data in Training and Replay Theater, and practice specific match situations as often as you like.

[Download (Releases)](https://github.com/MrX-1827/AH3X-Toolkit/releases)

## Features

You can use AH3X Toolkit with Angel. If both tools provide the same feature, such as slow playback in Training, enable it in only one tool.

### Training Mode

| Feature | Details |
| --- | --- |
| **KEY DISPLAY** | Shows your inputs and how long you held each one, in frames, on the side you control. Enable both sides to keep the history visible when you switch to the dummy. |
| **HITSTUN GAUGE / FRAME VIEWER** | Check stun and recovery, move startup and active frames, and cancel windows during tech recovery. |
| **SLOW PLAYBACK** | Choose from five speeds between 50% and 90%. If you tap START or a shortcut for resetting positions, switching control, or recording or playing back dummy actions on a skipped frame, the input carries over to the next active frame. |
| **Reversal recording and playback** | Record up to 300 frames (5 seconds at normal speed). Playback starts as soon as the dummy can accept inputs after a hit, block, tech, or wake-up. |
| **Manual dummy control** | In offline Training, **Opponent's Actions** shows **1P Controller** or **2P Controller**, whichever you aren’t using. You can also use a keyboard. |
| **Extended dummy recording** | Extends the standard dummy recording limit from 10 seconds to 30 seconds. |
| **Training position reset** | Hold a direction and press Reset to change the starting positions.<br>← + Reset — left corner<br>↙ + Reset — left corner, sides swapped<br>↓ + Reset — center<br>↑ + Reset — center, sides swapped<br>→ + Reset — right corner<br>↘ + Reset — right corner, sides swapped |
| **INPUT DELAY** | Add 1–9 frames of input delay to practice under conditions similar to online play. Set it to 0 to turn it off. |
| **DISABLE AUTO HEAL** | Turn off automatic health recovery in Training. |
| **VITALITY** | Display current health. With **DISABLE AUTO HEAL** enabled, you can track total damage, including damage from poison and life drain. |
| **FORCE GAUGE → LOCK AT 100%** | Keep the Force Gauge at 100% during practice. This setting also appeared in the original *Arcana Heart 3* on PlayStation 3 and Xbox 360. With the Arcana of Life, you can practice while transformed into Parace L'sia. |
| **Fusion Sword Feder Lv display** | See Gottfried’s current **Fusion Sword Feder Lv** next to the character portrait. |
| **Saligrama Luck Lv display** | See Saligrama’s current Luck level next to the character portrait. |
| **Gottfried Fusion Sword Feder Lv** | Set the level from Lv 0 to Lv 16. |
| **Pistrix Charge Lv** | Set the Discharge Break level from Lv 0 to Lv 2. |
| **Oreichalkos Onyx Lv** | Set the level from Lv 1 to Lv 3. |
| **Saligrama Luck Lv / Dice → Luck MAX** | Keep Luck at its maximum so that Lucky♪ always triggers. |
| **Saligrama Luck Lv / Dice → Dice 4-6 only** | Make the dice roll only 4, 5, or 6, as with Bhadra Soma. |
| **Saligrama Luck Lv / Dice → Dice 1 only** | Make the dice roll only 1, as with Chandra. |
| **Dark Heart Infiltrate Gauge** | Keep the Infiltrate Gauge at maximum. |
| **Yoriko Talisman** | Keep Yoriko in her powered-up state. |

### Replay Theater

| Feature | Details |
| --- | --- |
| **KEY DISPLAY** | See directional and button inputs and how many frames each input was held. |
| **HITSTUN GAUGE / FRAME VIEWER** | Check stun and recovery, move startup and active frames, and cancel windows during tech recovery. |
| **SLOW PLAYBACK** | Choose from five speeds between 50% and 90%. |
| **HITBOX** | With Angel installed, display hitboxes in Replay Theater. |
| **Playback controls** | **F2** Pause<br>**F3** Advance one frame<br>**F9** Rewind to the previous 300-frame checkpoint<br>**F10** Skip forward 300 frames<br>Rewind and fast-forward stay within the current round. |
| **Replay Takeover** | Take control of 1P or 2P during a replay. The other character follows the recorded inputs, so you can try a different response to the same situation. |
| **HIDE 1P ID / HIDE 2P ID** | Hide each player’s Steam ID independently. |
| **VITALITY** | Display current health and check total damage, including damage from poison and life drain. |
| **Fusion Sword Feder Lv display** | See Gottfried’s current **Fusion Sword Feder Lv** next to the character portrait. |
| **Saligrama Luck Lv display** | See Saligrama’s current Luck level next to the character portrait. |

### Other Features

| Feature | Details |
| --- | --- |
| **Player Match room host ID** | Restores the room host’s ID, which stopped appearing after the October 2026 Steam update. |

## Installation

1. Download and extract the **Windows** ZIP from [Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases).
2. Close the game and copy `d3d9.dll` from the root of the ZIP into the same folder as the game’s `AALib.exe`. If a DLL with that name already exists, back it up before replacing it.
3. Launch the game. Press **F1** to show the Toolkit window if it is hidden. Open **HELP** to check the controls and the DLL version below the download link.
4. Click the triangle in the upper-left corner to expand or collapse the settings window.

Your settings are saved automatically in `AH3X_Overlay.ini`. You can change the display language at the bottom of the **TRAINING** tab. Choose **Follow Game** to use the game’s language setting.

### Recording a Reversal

In offline Training, while waiting for a Ranked Match, or in Training in a Player Match room, select **TRAINING SETTINGS 2/3 → Reversal → Recording Start**. Close the settings and select **START**. After the countdown, control the dummy to record its actions. Press Reset during recording to finish early. **Reversal** automatically switches to **Play** when recording ends.

To practice a sequence after a Guard Cancel or an Extend Blast, start recording while the dummy is blocking an attack, then include the Guard Cancel or Extend Blast in the recorded sequence.

Select **CANCEL** at the confirmation screen to keep your previous recording.

### Training while waiting for a match

- Leaving Training or entering a match clears your Reversal recording.
- If a Ranked Match interrupts a Reversal or standard dummy recording, Reversal may be disabled when you return to Training. If you see a warning, leave Training and enter it again.

## Bug Reports and Building from Source

Report bugs in [Issues](https://github.com/MrX-1827/AH3X-Toolkit/issues). Include the DLL version shown in **HELP**, the game mode, steps to reproduce the issue, and your Angel version if you use it. For input issues, include the controller number, play side, button assignments, playback speed, and input delay. Attach the latest session from `AH3X_Overlay.log` after removing any personal information.

Download the **Source** ZIP attached to the corresponding [release](https://github.com/MrX-1827/AH3X-Toolkit/releases). Follow [BUILD.md](BUILD.md) in that package.

## Credits

Thanks to super-continent for [Angel](https://github.com/super-continent/Angel), which provides the hitbox display.

The Japanese GUI uses M+ BITMAP FONTS (Copyright 2002–2005 COZ). See the [font license](source/third_party/mplus_bitmap/LICENSE_J).

---

## 日本語

WindowsのSteam版『アルカナハート3 LOVEMAX SIXSTARS!!!!!! XTEND』向けの練習・対戦分析MODです。トレーニングとリプレイシアターで、入力やフレームを確認し、気になった対戦場面を繰り返し練習できます。

[ダウンロード（Releases）](https://github.com/MrX-1827/AH3X-Toolkit/releases)

## 主な機能

Angelと併用できます。トレーニングのスロー再生など、両方にある機能は片方だけで有効にしてください。

### トレーニングモード機能拡充

| 項目 | 詳細 |
| --- | --- |
|**入力履歴**|操作中のキャラクター側に方向やボタンの入力と持続フレーム数を表示します。ダミー操作に切り替えても履歴を見たい場合は、両側を表示してください。|
|**受け身ゲージ**/**フレームビューワー**|硬直、技の発生・持続、受け身中のキャンセル可能区間などを確認できます。|
|**スロー再生**|50～90％の5段階から選べます。間引かれたフレームでのSTART、位置リセット、操作切替、通常記録・再生の短押しは次のフレームで補います。|
|**リバーサルの記録・再生**|最大300フレーム（等速で5秒）記録できます。被弾、ガード、受け身、起き上がり後など、トレーニングダミーが入力を受け付けるタイミングで再生します。|
|**別のコントローラーでダミーを操作**|オフライントレーニングモード専用です。「相手の動作」に、自分が使っていない方の「1Pコントローラー」または「2Pコントローラー」が表示されます。キーボードでも使えます。|
|**通常ダミー記録時間延長**|標準では10秒間しか記録できないトレーニングダミーの操作を、30秒間記録できるように延長しました。|
|**画面位置リセットの拡張**|特定の方向にレバーを入力しながらリセットすると、リセット後の配置を変更できます。<BR>←+リセット 画面左端<BR>↙+リセット 画面左端・位置入れ替え<BR>↓+リセット 画面中央<BR>↑+リセット 画面中央・位置入れ替え<BR>→+リセット 画面右端<BR>↘+リセット 画面右端・位置入れ替え|
|**入力遅延追加**|トレーニング中の入力を1～9フレーム遅らせます。0で無効になります。ネットワーク対戦での遅延を想定した練習ができます。|
|**自動回復の停止**|自動体力回復をOFFにできます。|
|**現在体力可視化**|上記の自動体力回復OFF機能と併用することにより、毒ダメージや吸収ダメージを含めたトータルダメージを確認できます。|
|**フォースゲージ100%固定**|PS3/Xbox版のアルカナハート3無印にあった機能です。フォースゲージが減らなくなります。命アルカナを使用し、パラセ・ルシアに変身したまま練習ができます。|
|**ゴットフリートの剱強フェーダーLv可視化**|キャラクターアイコン付近に表示します。|
|**シャーリグラーマの運Lv可視化**|キャラクターアイコン付近に表示します。|
|**ゴットフリートの剱強フェーダーLv固定**|Lv0～16で固定できます。|
|**ピストリクスのディスチャージブレイクLv固定**|Lv0～2で固定できます。|
|**オレイカルコスのオニュクスLv固定**|Lv1～3で固定できます。|
|**シャーリグラーマの運LvMAX**|運を最大値に固定し、Lucky♪が確実に発動するようになります。|
|**シャーリグラーマのサイコロをシゴロ賽に変更**|バドラソーマを発動した状態になり、サイコロが4～6しか出なくなります。|
|**シャーリグラーマのサイコロをピンゾロ賽に変更**|チャンドラを発動した状態になり、サイコロが1しか出なくなります。|
|**ダークハートの空間浸食ゲージMAX固定**|常に最大値で固定します。|
|**頼子の儀式強化状態固定**|常に強化された状態に固定します。|

### リプレイシアター機能拡充

| 項目 | 詳細 |
| --- | --- |
|**入力履歴**|レバー入力やボタンの押下と、各入力の持続フレームを確認できます。|
|**受け身ゲージ**/**フレームビューワー**|硬直、技の発生・持続、受け身中のキャンセル可能区間などを確認できます。|
|**スロー再生**|50～90％の5段階から選べます。|
|**ヒットボックス表示**|Angelと併用すると、リプレイシアターでヒットボックスが可視化できます。|
|**一時停止・コマ送り・巻き戻し・早送り**|F2 一時停止<BR>F3 コマ送り<BR>F9 巻戻し(300フレーム)<BR>F10 早送り(300フレーム)<BR>巻戻しと早送りはラウンドをまたいでの使用はできません。|
|**操作引き継ぎ**|リプレイ途中から1Pまたは2Pを操作できます。もう片側は記録済みの入力で動くため、同じ場面で別の行動を試せます。|
|**SteamID 非表示**|1Pと2PそれぞれのSteamIDを非表示にできます。|
|**現在体力可視化**|毒ダメージや吸収ダメージを含めたトータルダメージを確認できます。|
|**ゴットフリートの剱強フェーダーLv可視化**|キャラクターアイコン付近に表示します。|
|**シャーリグラーマの運Lv可視化**|キャラクターアイコン付近に表示します。|

### その他の機能拡充

| 項目 | 詳細 |
| --- | --- |
|**プレイヤーマッチのID可視化**|2026年10月のSteamアップデート以降、部屋を建てた人のIDが見えない問題を修正しました。|

## 導入方法

1. [Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases) からWindows用の配布ZIPをダウンロードし、展開します。
2. ゲームを終了し、ZIP直下の `d3d9.dll` を、ゲームの `AALib.exe` と同じフォルダーにコピーします。同じ名前のDLLがある場合は、上書き前に退避してください。
3. ゲームを起動します。設定画面が非表示の場合は **F1** を押します。**HELP** タブで基本操作を、配布先URLの下でDLLのバージョンを確認できます。
4. 設定画面の左上の三角ボタンで展開・折りたたみができます。

設定は `AH3X_Overlay.ini` に自動保存されます。表示言語は **TRAINING** タブの最下部で変更できます。**ゲーム準拠** を選ぶと、ゲーム側の言語設定に従います。

### リバーサルの記録方法

オフラインまたはランクマッチ・ルームマッチの待受トレーニングで、 **TRAINING SETTINGS 2/3 → リバーサル → 記録開始** を選びます。設定を閉じて **START** を選び、カウントダウン後にダミーを操作します。記録中に通常のトレーニングリセットを押すと、その時点で確定できます。記録が終わると設定は自動で **再生** に切り替わります。

ガードキャンセル後やエクステンドブラスト後にリバーサル行動を行わせたい場合は、トレーニングダミーに攻撃をガードさせた状態で記録を開始し、ガードキャンセルやエクステンドブラストを含めたリバーサルを記録して下さい。

確認画面で **CANCEL** を選んだ場合は、以前の記録を維持します。

### 対戦待受中のトレーニング

- 待受トレーニングの終了や対戦への移行すると、リバーサルの記録は消去されます。
- ランクマッチの待受トレーニングでリバーサル行動記録、トレーニングダミー記録中に対戦が成立した場合、仕様のためリバーサルは無効になります。警告が出た場合は、一度トレーニングを終了して入り直してください。

## 不具合報告・ビルド

不具合は [Issues](https://github.com/MrX-1827/AH3X-Toolkit/issues) へ、**HELP** のDLLバージョン、ゲームモード、再現手順、併用中のAngelのバージョンを添えてご報告ください。入力の問題では、コントローラー番号、プレイサイド、ボタン割り当て、スロー速度、入力遅延も記載してください。`AH3X_Overlay.log` は最新の起動分を確認し、個人情報を除いてから添付してください。

[Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases) の該当バージョンに添付された **Source** ZIPを展開し、同梱の [BUILD.md](BUILD.md) を参照してください。

## クレジット

ヒットボックス表示にはsuper-continent氏のAngelを使用させて頂いております。ありがとうございます。 https://github.com/super-continent/Angel

日本語表示には M+ BITMAP FONTS（Copyright 2002–2005 COZ）を使用しています。[フォントのライセンス](source/third_party/mplus_bitmap/LICENSE_J)

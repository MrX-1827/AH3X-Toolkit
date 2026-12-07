# AH3X Toolkit

[English](#english) · [日本語](#日本語)

## English

AH3X Toolkit is a training and match analysis mod for the Windows Steam version of *Arcana Heart 3 LOVEMAX SIXSTARS!!!!!! XTEND*. Review inputs and frame data in offline Training and Replay Theater, and practice specific match situations as often as you like.

[Download (Releases)](https://github.com/MrX-1827/AH3X-Toolkit/releases)

## Features

AH3X Toolkit can run alongside Angel. If both tools offer the same feature, such as slow playback in Training, enable it in just one tool. Enabling it in both does not cause an error.

### Training Mode

| Feature | Details |
| --- | --- |
| **KEY DISPLAY** | See directional and button inputs and how many frames each input was held. |
| **HITSTUN GAUGE / FRAME VIEWER** | Check stun and recovery, move startup and active frames, and cancel windows during tech recovery. |
| **SLOW PLAYBACK** | Choose from five speeds between 50% and 90% in Training and Replay Theater. |
| **Reversal recording and playback** | Record up to five seconds of dummy actions. The recording plays back when the game can accept the input after a hit, block, tech, or wake-up. Recordings can include a Guard Cancel or an Extend Blast. |
| **2P Controller** | Select **2P Controller** under **Opponent's Actions** to control the training dummy with the controller or keyboard assigned to Player 2. |
| **Extended dummy recording** | Record up to 30 seconds with the built-in training dummy recorder. The original limit was 10 seconds. |
| **Training position reset** | Hold a direction and press your assigned Reset input.<br>← + Reset: left corner<br>↙ + Reset: left corner + swap sides<br>↓ + Reset: center<br>↑ + Reset: center + swap sides<br>→ + Reset: right corner<br>↘ + Reset: right corner + swap sides |
| **INPUT DELAY** | Add 1 to 9 frames of input delay to practice under conditions similar to online play. |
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
| **SLOW PLAYBACK** | Choose from five speeds between 50% and 90% in Training and Replay Theater. |
| **HITBOX** | With Angel installed, display hitboxes in Replay Theater. |
| **Pause, frame advance, rewind, and fast-forward** | **F2** pauses or resumes playback.<br>**F3** advances one frame and stays paused.<br>**F9** rewinds to the previous checkpoint. Checkpoints are saved every 300 frames during the round.<br>**F10** skips forward 300 frames.<br>Rewind and fast-forward stay within the current round. |
| **Replay Takeover** | In the replay pause menu, select **Continue playing as Player 1** or **Continue playing as Player 2**. The other player follows the recorded inputs, so you can try a different response to the same situation. |
| **HIDE 1P ID / HIDE 2P ID** | Hide each player’s Steam ID independently. |
| **VITALITY** | Display current health and check total damage, including damage from poison and life drain. |
| **Fusion Sword Feder Lv display** | See Gottfried’s current **Fusion Sword Feder Lv** next to the character portrait. |
| **Saligrama Luck Lv display** | See Saligrama’s current Luck level next to the character portrait. |

### Other Features

| Feature | Details |
| --- | --- |
| **Player Match room host ID** | Restores the room host’s ID, which stopped appearing after the October 2026 Steam update. |

## Installation

1. Download and extract the Windows ZIP from [Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases).
2. Close the game and copy `d3d9.dll` from the root of the ZIP into the same folder as the game’s `AALib.exe`. If a DLL with that name already exists, back it up before replacing it.
3. Launch the game. The Toolkit settings window opens automatically. See the **HELP** tab for the basic controls.
4. Click the triangle in the upper-left corner of the settings window to collapse it. Press **F1** to show or hide the window.

Your settings are saved automatically in `AH3X_Overlay.ini`. The language selector is at the bottom of the **TRAINING** tab. In the English GUI it is labeled **言語設定**. Choose **Follow Game** to use the game’s text language.

### Recording a Reversal

In offline Training, open **TRAINING SETTINGS (2/3)** and set **Reversal** to **Recording Start**. Close Training Settings and select **START**. After the countdown, control the dummy to record its actions. Press your usual Training reset input during recording to finish early. Once recording ends, **Reversal** switches to **Play** automatically.

To practice a sequence after a Guard Cancel or an Extend Blast, start recording while the dummy is blocking an attack, then include the Guard Cancel or Extend Blast in the recorded sequence.

## Bug Reports and Building from Source

Report bugs in [Issues](https://github.com/MrX-1827/AH3X-Toolkit/issues). Include your Toolkit version, the game mode, steps to reproduce the issue, and `AH3X_Overlay.log` from immediately after it occurred. If you use Angel, include its version as well.

See [BUILD.md](BUILD.md) for instructions on building from source.

## Credits

Thanks to super-continent for [Angel](https://github.com/super-continent/Angel), which provides the hitbox display.

The Japanese GUI uses M+ BITMAP FONTS (Copyright 2002–2005 COZ). See the [font license](source/third_party/mplus_bitmap/LICENSE_J).

---

## 日本語

WindowsのSteam版『アルカナハート3 LOVEMAX SIXSTARS!!!!!! XTEND』向けの練習・対戦分析MODです。オフラインのトレーニングとリプレイシアターで、入力やフレームを確認し、気になった対戦場面を繰り返し練習できます。

[ダウンロード（Releases）](https://github.com/MrX-1827/AH3X-Toolkit/releases)

## 主な機能

全ての機能は、Angelと併用が可能です。
重複する機能（トレーニングモードのスロー再生など）は、同時にONにしてもエラーにはなりませんが、どちらかだけONにして下さい。

### トレーニングモード機能拡充

| 項目 | 詳細 |
| --- | --- |
|**入力履歴**|レバー入力やボタンの押下と、各入力の持続フレームを確認できます。|
|**受け身ゲージ**/**フレームビューワー**|硬直、技の発生・持続、受け身中のキャンセル可能区間などを確認できます。|
|**スロー再生**|トレーニングとリプレイシアターで50～90％の5段階から選べます。|
|**リバーサルの記録・再生**|ダミーの行動を最大5秒記録し、被弾、ガード、受け身、起き上がり後などに、ゲームが入力を受け付けるタイミングで再生します。ガードキャンセルやエクステンドブラストを含めてリバーサルを記録できます。|
|**ダミーの行動設定に2Pコントローラーを追加**|2Pに割り当てたコントローラーやキーボードでダミーを操作できます。|
|**トレーニングダミー記録時間を延長**|標準で10秒の記録だったのを30秒に延長しました。|
|**画面位置リセットの拡張**|中央や画面端への位置リセット、左右入れ替えリセットを追加しました。<BR>リセット方法は下記です。<BR>←+リセット 画面左端<BR>↙+リセット 画面左端・位置入れ替え<BR>↓+リセット 画面中央<BR>↑+リセット 画面中央・位置入れ替え<BR>→+リセット 画面右端<BR>↘+リセット 画面右端・位置入れ替え|
|**入力遅延追加**|ネットワーク対戦を想定した1F～9F遅延状態でトレーニングできる設定を追加しました。|
|**自動回復の停止**|自動体力回復をOFFにできます。|
|**現在体力可視化**|上記の自動体力回復OFF機能と併用することにより、毒ダメージや吸収ダメージを含めたトータルダメージを確認できます。|
|**フォースゲージ100%固定**|PS3/Xbox版のアルカナハート3無印にあった機能です。フォースゲージが減らなくなります。命アルカナを使用し、パラセ・ルシアに変身したまま練習ができます。|
|**ゴットフリートの剱強フェーダーLv可視化**|キャラクターアイコン付近に表示します。|
|**シャーリグラーマの運Lv可視化**|キャラクターアイコン付近に表示します。|
|**ゴットフリートの剱強フェーダーLv固定**|Lv0～16で固定できます。|
|**ピストリクスのディスチャージブレイクLv固定**|Lv0～2で固定できます。|
|**オレイカルコスのオニュクスLv固定**|Lv1～3で固定できます。|
|**シャーリグラーマの運LvMAX**|運を最大値に固定し、Lucky♪が確実に発動するようになります。|
|**シャーリグラーマのサイコロを456賽に変更**|バドラソーマを発動した状態になり、サイコロが4～6しか出なくなります。|
|**シャーリグラーマのサイコロをピンゾロ賽に変更**|チャンドラを発動した状態になり、サイコロが1しか出なくなります。|
|**ダークハートの空間浸食ゲージMAX固定**|常に最大値で固定します。|
|**頼子の儀式強化状態固定**|常に強化された状態に固定します。|

### リプレイシアター機能拡充

| 項目 | 詳細 |
| --- | --- |
|**入力履歴**|レバー入力やボタンの押下と、各入力の持続フレームを確認できます。|
|**受け身ゲージ**/**フレームビューワー**|硬直、技の発生・持続、受け身中のキャンセル可能区間などを確認できます。|
|**スロー再生**|トレーニングとリプレイシアターで50～90％の5段階から選べます。|
|**ヒットボックス表示**|Angelと併用すると、リプレイシアターでヒットボックスが可視化できます。|
|**一時停止・コマ送り・巻き戻し・早送り**|F2 一時停止<BR>F3 コマ送り<BR>F9 巻戻し(300フレーム)<BR>F10 早送り(300フレーム)<BR>巻戻しと早送りはラウンドをまたいでの使用はできません。|
|**操作引き継ぎ**|リプレイ途中から1Pまたは2Pを操作できます。もう片側は記録済みの入力で動くため、同じ場面で別の対応を試せます。|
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
3. ゲームを起動すると、Toolkitの設定画面が表示されます。基本操作は HELP タブで確認できます。
4. 設定画面の左上にある三角ボタンをクリックすると設定画面は折りたたまれます。F1 で設定画面の表示・非表示を切り替えられます。

設定は `AH3X_Overlay.ini` に自動保存されます。表示言語は **TRAINING** タブの最下部で変更できます。**ゲーム準拠** を選ぶと、ゲーム側のテキスト言語に従います。

### リバーサルの記録方法

オフライントレーニングの **TRAINING SETTINGS 2/3 → リバーサル → 記録開始** を選びます。設定を閉じて **START** を選び、カウントダウン後にダミーを操作します。記録中に通常のトレーニングリセットを押すと、その時点で確定できます。記録が終わると設定は自動で **再生** に切り替わります。
ガードキャンセル後やエクステンドブラスト後にリバーサル行動を行わせたい場合は、トレーニングダミーに攻撃をガードさせた状態で記録を開始し、ガードキャンセルやエクステンドブラストを含めたリバーサルを記録して下さい。

## 不具合報告・ビルド

不具合は [Issues](https://github.com/MrX-1827/AH3X-Toolkit/issues) に、Toolkitのバージョン、発生したゲームモード、再現手順、発生直後の `AH3X_Overlay.log` を添えて報告してください。Angelを併用している場合は、そのバージョンも記載してください。

ソースからのビルド方法は [BUILD.md](BUILD.md) を参照してください。

## クレジット

ヒットボックス表示にはsuper-continent氏のAngelを使用させて頂いております。ありがとうございます。 https://github.com/super-continent/Angel
日本語表示には M+ BITMAP FONTS（Copyright 2002–2005 COZ）を使用しています。[フォントのライセンス](source/third_party/mplus_bitmap/LICENSE_J)

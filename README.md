# AH3X Toolkit

[English](#english) · [日本語](#日本語)

## English

AH3X Toolkit is a training and match analysis mod for the Windows Steam version of *Arcana Heart 3 LOVEMAX SIXSTARS!!!!!! XTEND*. Review inputs and frame data in Training and Replay Theater, and practice specific match situations as often as you like.

[Download (Releases)](https://github.com/MrX-1827/AH3X-Toolkit/releases) · [Installation](#installation) · [Characters and Arcana](#changing-characters-and-arcana) · [Reversal](#reversal)

## Features

You can use AH3X Toolkit with Angel. If both tools provide the same feature, such as slow playback in Training, enable it in only one tool.

### Training Mode

| Feature | Details |
| --- | --- |
| **KEY DISPLAY** | Shows your inputs and how long you held each one, in frames, on the side you control. Enable both sides to keep the history visible when you switch to the dummy. |
| **HITSTUN GAUGE / FRAME VIEWER** | Check stun and recovery, move startup and active frames, and cancel windows during tech recovery. |
| **SLOW PLAYBACK** | Choose from five speeds between 50% and 90%. If you tap START or a shortcut for resetting positions, switching control, or recording or playing back dummy actions on a skipped frame, the input carries over to the next active frame. |
| **[Characters and Arcana](#changing-characters-and-arcana)** | Change the character or Arcana on either side from **TRAINING SETTINGS** and restart on the same stage. |
| **[Reversal](#reversal)** | Choose a move with **List** or record up to 300 frames with **Custom**. The dummy attempts the action after a hit, block, tech or wake-up, when the move is available. |
| **Manual dummy control** | In offline Training, **Opponent's Actions** shows **1P Controller** or **2P Controller**, whichever you aren’t using. You can also use a keyboard. |
| **Extended dummy recording** | Extends the standard dummy recording limit from 10 seconds to 30 seconds. |
| **Training position reset** | Hold a direction and press Reset to change the starting positions.<br>← + Reset — left corner<br>↙ + Reset — left corner, sides swapped<br>↓ + Reset — center<br>↑ + Reset — center, sides swapped<br>→ + Reset — right corner<br>↘ + Reset — right corner, sides swapped |
| **INPUT DELAY** | Add 1–9 frames of input delay to practice under conditions similar to online play. Set it to 0 to turn it off. |
| **DISABLE AUTO HEAL** | Turn off automatic health recovery in Training. |
| **VITALITY** | Display current health. With **DISABLE AUTO HEAL** enabled, you can track total damage, including damage from poison and life drain. |
| **FORCE GAUGE → LOCK AT 100%** | Prevent the Force Gauge from draining over time during Extend Force. Arcana Eclipse and Arcana Blaze still consume Force, and recovery follows the game’s rules. This setting also appeared in the original *Arcana Heart 3* on PlayStation 3 and Xbox 360. With the Arcana of Life, you can practice while transformed into Parace L'sia. |
| **Fusion Sword Feder Lv display** | See Gottfried’s current **Fusion Sword Feder Lv** next to the character portrait. |
| **Saligrama Luck Lv display** | See Saligrama’s current Luck level next to the character portrait. |
| **Gottfried Fusion Sword Feder Lv** | Set the level from Lv 0 to Lv 16. Applied on entry, position reset and setting changes. The level can change during play. |
| **Pistrix Charge Lv** | Set the Discharge Break level from Lv 0 to Lv 2. Applied on entry, position reset and setting changes. The level can change during play. |
| **Oreichalkos Onyx Lv** | Set the level from Lv 1 to Lv 3. Applied on entry, position reset and setting changes. The level can change during play. |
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
| **Playback controls** | **F2** Pause<br>**F3** Advance one frame<br>**F9** Return to the previous checkpoint with rewind enabled (checkpoints are normally 300 frames apart)<br>**F10** Skip forward up to 300 frames (unavailable after taking control)<br>Rewind and fast-forward stay within the current round. |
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

1. Go to [Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases) and download the latest DLL package (`AH3X_Toolkit_X.XX.zip`, where `X.XX` is the version number). Extract the ZIP.
2. Close the game and copy `d3d9.dll` from the root of the ZIP into the same folder as the game’s `AALib.exe`. If a DLL with that name already exists, back it up before replacing it.
3. Launch the game. If the AH3X Toolkit window appears in-game, installation is complete.
4. Click the triangle in the upper-left corner to expand or collapse the settings window.

Your settings are saved automatically in `AH3X_Overlay.ini`. You can change the display language at the bottom of the **TRAINING** tab. Choose **Follow Game** to use the game’s language setting.

### Changing characters and Arcana

You can change your character, the dummy’s character, or either side’s Arcana without returning to Character Select. This works in offline Training and while waiting for a Ranked Match or Player Match.

1. Pause the game and go to page **4/4** of **TRAINING SETTINGS**. From the first page, you can go back one page to reach it.
2. Press Up or Down to highlight **Player Character**, **Player Arcana**, **Opponent Character** or **Opponent Arcana**. Press Left or Right to change the selection. Changes appear in gold.
3. Confirm **Restart** to apply the changes. Training resumes automatically on the same stage after a short loading screen.

**Restart clears your Reversal list selection and Custom recording and sets Reversal to No.** To keep the current setup, choose **Close** or press Cancel. Both resume Training and discard the pending changes.

If you see only three pages, switch control back to your own character, stop any recording or playback, and check that the dummy is not assigned to a second controller.

### Reversal

Open **TRAINING SETTINGS** on the **second page**. Highlight **Reversal** and press Left or Right to choose **No**, **List** or **Custom**.

#### Choose a move

1. Set **Reversal** to **List** and confirm **List Selection**.
2. Press **LB/RB** to switch between **Normal**, **Special**, **Super** and **Arcana**. On a keyboard, use the page controls shown on screen.
3. Press Up or Down to select a move and confirm. Some moves have a separate tab for follow-ups. Choose each step in order. Cancel goes back one level.
4. Close Training Settings and try the setup. After applying a character or Arcana change, set Reversal to List and select a move again.

**To change a saved selection**, highlight **List Selection** and press Left or Right until **Confirm to Select** appears. Then confirm to reopen the list.

#### Record your own sequence

1. Set **Reversal** to **Custom**. Highlight **Custom Recording**. If a recording already exists, press Left or Right until **Confirm to Record** appears.
2. Confirm, then choose **START** at the prompt. After the countdown, control the dummy for up to 300 frames (5 seconds at normal speed). Press Reset to finish early.
3. The dummy will play back the sequence as a Reversal. To practice a Guard Cancel or Extend Blast, record the dummy blocking an attack and then performing the action.

Choose **CANCEL** at the initial prompt to keep the previous clip. Reopening Settings during recording can overwrite it with a partial clip.

#### Switching control and waiting for a match

| Training mode | Original control assignment | Control swapped |
| --- | --- | --- |
| Offline | List and Custom | List and Custom |
| Ranked Match standby | List and Custom | Reversal disabled |
| Player Match standby | List and Custom | Reversal disabled |

When control is swapped in standby Training, a message below **Close** explains why the Reversal rows are hidden. Switch back to use them. Leaving Training or entering a match clears the recording.

If a Ranked Match interrupts recording and both characters end up assigned to the same device, a separate warning asks you to leave Training and enter it again.

### Frame Viewer in menus

By default, the Frame Viewer hides while Training Settings, the Reversal list or the Command List is open. To keep it visible, clear **HIDE IN GAME MENUS** under **F1 → TRAINING → FRAME VIEWER**.

## Bug Reports and Building from Source

Report bugs in [Issues](https://github.com/MrX-1827/AH3X-Toolkit/issues). Include the DLL version shown in **HELP**, the game mode, steps to reproduce the issue, and your Angel version if you use it. For input issues, include the controller number, play side, button assignments, playback speed, and input delay. Attach the latest session from `AH3X_Overlay.log` after removing any personal information.

Download the **Source** ZIP attached to the corresponding [release](https://github.com/MrX-1827/AH3X-Toolkit/releases). Follow [BUILD.md](BUILD.md) in that package.

## Credits

Thanks to super-continent for [Angel](https://github.com/super-continent/Angel), which provides the hitbox display.

The Japanese GUI uses M+ BITMAP FONTS (Copyright 2002–2005 COZ). See the [font license](source/third_party/mplus_bitmap/LICENSE_J).

---

## 日本語

WindowsのSteam版『アルカナハート3 LOVEMAX SIXSTARS!!!!!! XTEND』向けの練習・対戦分析MODです。トレーニングとリプレイシアターで、入力やフレームを確認し、気になった対戦場面を繰り返し練習できます。

[ダウンロード（Releases）](https://github.com/MrX-1827/AH3X-Toolkit/releases) · [導入方法](#導入方法) · [キャラクターとアルカナの変更](#キャラクターとアルカナの変更) · [リバーサルの設定](#リバーサルの設定)

## 主な機能

Angelと併用できます。トレーニングのスロー再生など、両方にある機能は片方だけで有効にしてください。

### トレーニングモード機能拡充

| 項目 | 詳細 |
| --- | --- |
|**入力履歴**|操作中のキャラクター側に方向やボタンの入力と持続フレーム数を表示します。ダミー操作に切り替えても履歴を見たい場合は、両側を表示してください。|
|**受け身ゲージ**/**フレームビューワー**|硬直、技の発生・持続、受け身中のキャンセル可能区間などを確認できます。|
|**スロー再生**|50～90％の5段階から選べます。間引かれたフレームでのSTART、位置リセット、操作切替、通常記録・再生の短押しは次のフレームで補います。|
|**[キャラクターとアルカナの変更](#キャラクターとアルカナの変更)**|TRAINING SETTINGSから自分と相手のキャラクター・アルカナを変更し、同じステージで練習を再開できます。|
|**[リバーサル](#リバーサルの設定)**|「リスト」で技を選ぶか、「カスタム」で最大300フレームの操作を記録できます。被弾、ガード、受け身、起き上がりの後など、選んだ行動が可能なタイミングでダミーが反撃します。|
|**別のコントローラーでダミーを操作**|オフライントレーニングモード専用です。「相手の動作」に、自分が使っていない方の「1Pコントローラー」または「2Pコントローラー」が表示されます。キーボードでも使えます。|
|**通常ダミー記録時間延長**|標準では10秒間しか記録できないトレーニングダミーの操作を、30秒間記録できるように延長しました。|
|**画面位置リセットの拡張**|特定の方向にレバーを入力しながらリセットすると、リセット後の配置を変更できます。<BR>←+リセット 画面左端<BR>↙+リセット 画面左端・位置入れ替え<BR>↓+リセット 画面中央<BR>↑+リセット 画面中央・位置入れ替え<BR>→+リセット 画面右端<BR>↘+リセット 画面右端・位置入れ替え|
|**入力遅延追加**|トレーニング中の入力を1～9フレーム遅らせます。0で無効になります。ネットワーク対戦での遅延を想定した練習ができます。|
|**自動回復の停止**|自動体力回復をOFFにできます。|
|**現在体力可視化**|上記の自動体力回復OFF機能と併用することにより、毒ダメージや吸収ダメージを含めたトータルダメージを確認できます。|
|**フォースゲージ100%固定**|PS3/Xbox版のアルカナハート3無印にあった機能です。エクステンドフォース中の時間経過による減少を止めます。アルカナエクリプスとアルカナブレイズの消費・回復はゲームの仕様に従います。命アルカナを使用し、パラセ・ルシアに変身したまま練習ができます。|
|**ゴットフリートの剱強フェーダーLv可視化**|キャラクターアイコン付近に表示します。|
|**シャーリグラーマの運Lv可視化**|キャラクターアイコン付近に表示します。|
|**ゴットフリートの剱強フェーダーLv固定**|Lv0～16を練習開始・位置リセット・設定変更時に適用します。その後はゲーム内で変動します。|
|**ピストリクスのディスチャージブレイクLv固定**|Lv0～2を練習開始・位置リセット・設定変更時に適用します。その後はゲーム内で変動します。|
|**オレイカルコスのオニュクスLv固定**|Lv1～3を練習開始・位置リセット・設定変更時に適用します。その後はゲーム内で変動します。|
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
|**一時停止・コマ送り・巻き戻し・早送り**|F2 一時停止<BR>F3 コマ送り<BR>F9 巻き戻し有効時に直前の保存地点へ戻る（保存間隔は原則300F）<BR>F10 最大300F早送り（操作引き継ぎ中は使用不可）<BR>巻戻しと早送りはラウンドをまたいでの使用はできません。|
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

1. [Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases) から最新版のDLL配布用ZIP（`AH3X_Toolkit_X.XX.zip`）をダウンロードし、展開します。
2. ゲームを終了し、ZIP直下の `d3d9.dll` を、ゲームの `AALib.exe` と同じフォルダーにコピーします。同じ名前のDLLがある場合は、上書き前に退避してください。
3. ゲームを起動します。ゲーム画面内にAH3X Toolkitのウィンドウが出現していれば導入完了です。
4. 設定画面の左上の三角ボタンで展開・折りたたみができます。

設定は `AH3X_Overlay.ini` に自動保存されます。表示言語は **TRAINING** タブの最下部で変更できます。**ゲーム準拠** を選ぶと、ゲーム側の言語設定に従います。

### キャラクターとアルカナの変更

キャラクターセレクト画面に戻らずに、自分と相手のキャラクター・アルカナを個別に変更できます。オフラインのトレーニングと、ランクマッチ・プレイヤーマッチの待受トレーニングで使えます。

1. ポーズをかけ、**TRAINING SETTINGS** の **4/4** ページを開きます。1ページ目から前のページに戻ると、直接開けます。
2. 上下で「自分のキャラクター」「自分のアルカナ」「相手のキャラクター」「相手のアルカナ」から項目を選び、左右で変更します。変更した項目の値は金色で表示されます。
3. 「リスタート」で決定すると、変更が反映されます。短い読み込みの後、同じステージで自動的に練習が再開します。

**「リスタート」を実行すると、リバーサルは「しない」に戻り、リストの選択内容とカスタム記録が消去されます。** 今の設定を残す場合は「閉じる」を選ぶか、キャンセルボタンを押してください。変更を破棄して練習を再開します。

3ページしか表示されない場合は、操作を自分のキャラクターに戻し、記録・再生を終了してください。「相手の動作」で別のコントローラーを選択していないかも確認してください。

### リバーサルの設定

**TRAINING SETTINGS** の **2ページ目**で「リバーサル」にカーソルを合わせ、左右で「しない」「リスト」「カスタム」を切り替えます。

#### 技をリストから選ぶ

1. 「リバーサル」を「リスト」にして、「リスト選択」で決定します。
2. **LB・RB** で「通常技」「必殺技」「超必殺技」「アルカナ技」のタブを切り替えます。キーボードでは画面に表示されるページ切り替えキーを使います。
3. 上下で技を選んで決定します。派生専用のタブがある場合は初段から順に選びます。キャンセルで一つ前に戻れます。
4. 設定画面を閉じて練習を始めます。キャラクターやアルカナの変更を反映した後は、もう一度「リスト」に設定して技を選んでください。

**技を選び直すとき**は「リスト選択」にカーソルを合わせ、左右を押して技名を「決定ボタンで選択」に切り替えます。決定するとリストが開きます。

#### 自分で入力した連携を再生する

1. 「リバーサル」を「カスタム」にして「カスタム記録」に移動します。記録済みの場合は、左右を押して「決定ボタンで記録開始」に切り替えます。
2. 決定後、確認画面で **START** を選びます。カウントダウン後にダミーを操作してください。最大300フレーム（等速で5秒）まで記録でき、位置リセットで途中確定できます。
3. 記録が終わると、ダミーがリバーサルでその操作を再生します。ガードキャンセルやエクステンドブラストを試す場合は、ダミーにガードさせて、その後の操作まで記録します。

最初の開始確認で **CANCEL** を選ぶと以前の記録が残ります。記録を始めてから設定を開き直すと、途中までの内容で上書きされることがあります。

#### 操作キャラクターの入れ替えと対戦待受

| トレーニングの種類 | 入れ替え前 | 入れ替え中 |
| --- | --- | --- |
| オフライン | リスト・カスタム | リスト・カスタム |
| ランクマッチ待受 | リスト・カスタム | リバーサル無効 |
| プレイヤーマッチ待受 | リスト・カスタム | リバーサル無効 |

対戦待受中に操作キャラクターを入れ替えると、リバーサルの項目が非表示になり、「閉じる」の下に理由が表示されます。操作を元に戻すと再び設定できます。トレーニングを終了するか、対戦に移行すると記録は消去されます。

ランクマッチ成立で記録が中断され、両キャラクターに同じ操作機器が割り当てられた場合は、別の警告が表示されます。この場合はトレーニングをいったん終了し、入り直してください。

### ゲーム内メニューでのフレームビューワー表示

初期設定では、トレーニング設定、リバーサルリスト、コマンドリストを開いている間、フレームビューワーを非表示にします。表示したままにするには、**F1 → TRAINING → フレームビューワー** で「ゲーム内メニュー中は非表示」のチェックを外してください。

## 不具合報告・ビルド

不具合は [Issues](https://github.com/MrX-1827/AH3X-Toolkit/issues) へ、**HELP** のDLLバージョン、ゲームモード、再現手順、併用中のAngelのバージョンを添えてご報告ください。入力の問題では、コントローラー番号、プレイサイド、ボタン割り当て、スロー速度、入力遅延も記載してください。`AH3X_Overlay.log` は最新の起動分を確認し、個人情報を除いてから添付してください。

[Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases) の該当バージョンに添付された **Source** ZIPを展開し、同梱の [BUILD.md](BUILD.md) を参照してください。

## クレジット

ヒットボックス表示にはsuper-continent氏のAngelを使用させて頂いております。ありがとうございます。 https://github.com/super-continent/Angel

日本語表示には M+ BITMAP FONTS（Copyright 2002–2005 COZ）を使用しています。[フォントのライセンス](source/third_party/mplus_bitmap/LICENSE_J)

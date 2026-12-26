# Building AH3X Toolkit 3.10 / ビルド方法

Download the **AH3X_Toolkit_3.10_Source.zip** asset from [Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases). Extract it and run the following commands from the folder containing the build scripts. The automatically generated GitHub source archives contain the repository files.

[Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases) で **AH3X_Toolkit_3.10_Source.zip** を選びます。展開してビルドスクリプトがあるフォルダーで実行してください。GitHubが自動生成する「Source code」にはリポジトリ上のファイルが入っています。

## Windows / MSYS2 MINGW32

Use the 32-bit MinGW GCC toolchain and Python 3. Verify that GCC reports `i686-w64-mingw32`. This is an alternative build path. It was not run for this release.

MSYS2のMINGW32環境に32ビット用GCCとPython 3を用意します。最初のコマンドの出力が `i686-w64-mingw32` であることを確認してください。この版ではWindows上のビルドは未検証です。

```sh
gcc -dumpmachine
bash Build_MINGW32.sh build/normal normal noexpiry release
```

## Linux / Reference build / 配布版のビルド環境

Python 3, Zig 0.12.0 and GNU ld 2.44 with i386pe support. Run in a Python virtual environment.

Python 3、Zig 0.12.0、i386pe対応のGNU ld 2.44を使用しました。Python仮想環境で実行してください。

```sh
python3 -m pip install ziglang==0.12.0
bash Build_Linux_Zig.sh build/normal normal noexpiry release
sha256sum build/normal/d3d9.dll
```

The output is `build/normal/d3d9.dll` for Windows x86. The build script checks the DLL. To install, close the game, back up your DLL and copy the new file next to `AALib.exe`.

出力先は `build/normal/d3d9.dll` です。ビルド時にDLLを検査します。導入時はゲームを終了し、元のDLLを退避してから、新しいDLLを `AALib.exe` と同じフォルダーにコピーしてください。

### Reference DLL SHA-256

```text
afad29b1fc7c24eceff67bdcd27084ce091bd7a3b2a82e60d81e6e6c20c46b64
```

## Release checks / 配布版の検査

Linux x86-64, Python 3.11+, GCC, GNU binutils (nm, objdump), pefile, unicorn and capstone. Supply your own local game and Angel samples. These checks use partial emulation and simulated inputs. No Windows process or online match is launched.

Linux x86-64でPython 3.11以降、GCC、GNU binutils、pefile、unicorn、capstoneを用意してください。ゲーム本体とAngelは別途手元の検体を指定します。ゲームの直接起動や実通信を伴わない部分エミュレーションです。

```sh
python3 -m pip install pefile unicorn capstone
python3 -B run_release_tests.py build/normal/d3d9.dll /path/to/dinput8.dll /path/to/AALib.exe --out checks --jobs 2
```

The optional `--logs` argument takes the historical test directory. After editing `tests/roster.json`, regenerate `source/dll/src/h11_roster.h` with the first command below. The second command checks the result. The header is included in the source archive.

過去の検証ログを使う場合は `--logs` に保存先を指定してください。技データ `tests/roster.json` の編集後は、1行目でヘッダーを再生成し、2行目で一致を確認します。生成済みのヘッダーは同梱しています。

```sh
python3 tools/roster_header.py --write
python3 tools/roster_header.py
```

### Additional Custom playback checks / カスタム再生の追加検査

Each case compares button presses with and without hitstop. Cases 0–2 also check held inputs and button combinations. Cases 1 and 2 simulate leaving standby Training during hitstop.

各ケースでヒットストップの有無による押下位置の違いを検査します。0～2では長押しと同時押しも確認します。1と2ではヒットストップ中に待受トレーニングが終了した場合も検査します。

```sh
for i in 0 1 2 3 4 5; do
  python3 -B tests/custom_sequences.py build/normal/d3d9.dll /path/to/dinput8.dll /path/to/AALib.exe "$i" || exit 1
done
```

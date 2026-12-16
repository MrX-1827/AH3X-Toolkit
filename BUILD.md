# Building AH3X Toolkit 3.02 / ビルド方法

Download the **AH3X_Toolkit_3.02_Source.zip** asset from [Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases). Extract it and run the following commands from the folder containing the build scripts. The automatically generated GitHub source archives contain the repository files.

[Releases](https://github.com/MrX-1827/AH3X-Toolkit/releases) で **AH3X_Toolkit_3.02_Source.zip** を選びます。展開してビルドスクリプトがあるフォルダーで実行してください。GitHubが自動生成する「Source code」にはリポジトリ上のファイルが入っています。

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
36dfdf98e2b903d8e6004a3208445ab24c15e6b6252f015088bbc1b76dbc98c0
```

## Optional checks / 任意の検証

Use your own compatible game and Angel files. The test suite uses Python 3, pefile, Capstone, Unicorn, a host C compiler and GNU binutils. Some tests check specific reference file hashes. See `CHECKS.txt` in the Source ZIP for results. Optional log-based cases require matching local fixtures. A build alone requires no game or Angel files.

検証時は対応するゲーム本体とAngelを各自で用意してください。一部の試験は参照ファイルのハッシュを確認します。過去ログを使う任意の試験は、対象ログを用意した場合のみ実行できます。ビルドだけならゲーム本体・Angel・ログは不要です。

```sh
python3 -m pip install pefile capstone unicorn
dll=build/normal/d3d9.dll
game=/path/to/AALib.exe
angel=/path/to/dinput8.dll
python3 -B run_release_tests.py "$dll" "$angel" "$game" --out checks
python3 -B run_rc4_checks.py "$dll" "$angel" "$game" extra-checks
for test in side_cases p2final shortcut_local shortcut_r9_local shortcut_19m
do
    python3 -B "tests/$test.py" "$dll" "$angel" "$game"
done
python3 -B tests/start_branch_local.py "$game"
python3 -B tests/start_fix_local.py "$dll" "$game"
```

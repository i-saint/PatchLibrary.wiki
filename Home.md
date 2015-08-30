Luongです。質問があります。

PatchLibraryを使用してUnityでビルドされたアプリのDLLの差し替えを行っていますが、
上手くできていないです。やっている手順は以下の通りです。
1．アプリを起動。（PIDをメモしておく）
2．コマンドラインで「PatchLibraryProxy64.exe /target:pid:7068 /patch:./TestUnityPlugin.dll」
　TestUnityPlugin.dllはツールフォルダの直下においてある。
3．特にエラーログなど出ないが、DLLの差し替えができない。

ちなみにVisualStudioでビルドされたアプリでは、上記の手順でやるとDLLの差し替が上手くできました。

上記現象についてどういうことが起こっているでしょうか。



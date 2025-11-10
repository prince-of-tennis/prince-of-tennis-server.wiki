# 実行方法
実行するために、`CMake`というツールを使用している。  
これを使うことで、Makefileよりも簡単にビルドなどを行うことができる。
## 初期化
[`CMakeLists.txt`](https://github.com/prince-of-tennis/prince-of-tennis-server/blob/main/CMakeLists.txt)というファイルにビルドの処理を記述している。  
このCMakeLists.txtを書き換えたら一番最初に初期設定をしなければいけない。  
以下のコマンドをリポジトリのディレクトリで実行する。
```bash
cmake -B build
```
これで、`build`というフォルダが生成される。  
このファイルはビルド関連のファイルが入っており、これを使って実際にビルドをしていく。  
また、Gitには認識されないように設定してある。
## ビルド
実際にビルドするには以下のコマンドだけでいい。
```bash
cmake --build build
```
これで、`build/server`という実行ファイルが生成されるので、
```bash
./build/server
```
で実行できる。
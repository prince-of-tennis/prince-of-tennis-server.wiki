C++ではCと違って便利な関数や機能が用意されている。そのため、C++の難しい概念などは使わずにその便利な機能だけを使用する形で実装できればいいと考えている。  
メインで使うことになる機能は、
- `string`
- `vector`
- `unique_ptr`

の２つが挙げられるのでその使い方をここに書いておく。

## string
Cでは文字列を扱う時、
```c
char str[128];
```
などサイズを指定しなければいけなかったり、ポインタで扱うこともできるがそれも少し大変である。  
そこで、C++では`string`というクラスが用意されている。  
これを使用するには、
```cpp
#include <string>
using namespace std;
```  
を記述しなければいけない。  
使い方は、
```cpp
#include <string>

using namespace std;

int main(void)
{
    string str = "Hello";
    return 0;
}
```
このプログラムでは、変数`str`に文字列`Hello`を代入している。  
これを`printf()`する時は、`c_str()`という関数を使用する。
```cpp
#include <stdio.h>
#include <string>

using namespace std;

int main(void)
{
    string str = "Hello";
    printf("%s", str.c_str());

    return 0;
}
```
また、`string`は文字列の連結や追加、削除の操作も簡単で例を出すと
```cpp
#include <stdio.h>
#include <string>

using namespace std;

int main(void)
{
    string str1 = "Hello";
    string str2 = "world";

    string result1 = str1 + str2;    // 文字列の連結
    string result2 = result1.append("!!!!!!!!");  // 文字列の追加
    string result3 = result2;  // 文字列のコピー
}
```
この他にも色々な便利な機能があるので [C++ 標準ライブラリ string](https://ja.wikibooks.org/wiki/C%2B%2B/%E6%A8%99%E6%BA%96%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA/string)を見るとよい。

## vector
Cで配列があったがそれは最初に配列のサイズを指定しなければいけなかった。また、配列のサイズを変えようとすると`malloc()`などのポインタの操作が必須である。  
そこで、C++では`vector`というクラスが用意されており、それを使うことで可変な配列(要素数が変わってもいい)を扱うことができる。  
  
これを使用するには
```cpp
#include <vector>
using namespace std;
```
をしておく必要がある。　　
`vector`型の変数(インスタンス)を生成するには、
```cpp
vector<使用する型> nums(初期の要素数);
```
にする。また、これの他にも複数の初期化方法があり
```cpp
vector<int> nums = { 0, 1, 2, 3 };  // 要素を指定する
vector<int> nums;                   // 空の配列で初期化
```
がある。これはそれぞれ状況によって使い分ける。  
このvectorでは要素の追加や削除などが簡単にできる。
- 値を取得する
```cpp
vector<int> nums = { 0, 1, 2, 3, 4};
printf("%d\n", nums[2]);  // 配列と同じようにアクセスできる。
```
- 一番後ろに値を追加する
```cpp
vector<int> nums = { 0, 1, 2, 3, 4};
nums.push_back(5);  // { 0, 1, 2, 3, 4, 5 } になる
```
- 一番後ろの値を除去する
```cpp
vector<int> nums = { 0, 1, 2, 3, 4};
nums.pop_back();  // { 0, 1, 2, 3 } になる
```

- 全ての要素を除去する
```cpp
vector<int> nums = { 0, 1, 2, 3, 4};
nums.clear();  // { } になる
```

- 安全に値の取得をする(指定した数字が範囲外の時、例外を出してくれる)
```cpp
vector<int> nums = { 0, 1, 2, 3, 4};
printf("%d\n", nums.at(5));  // ここで例外を出すのでクラッシュしない(libc++abi: terminating due to uncaught exception of type std::out_of_range: vector)
```

- 配列のサイズを取得する
```cpp
vector<int> nums = { 0, 1, 2, 3, 4};
printf("%d\n", nums.size());
```

この他にも色々な機能があるので[C++ 標準ライブラリ vector](https://ja.wikibooks.org/wiki/C%2B%2B/%E6%A8%99%E6%BA%96%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA/vector)を見るとよい。

## unique_ptr
Cではポインタを色々な箇所で使用しているが、そのまま使用するとメモリーリークやメモリアクセスエラー(コアダンプ)してしまうことが多い。そこで、**スマートポインタ**という機能があり、これを使用することでポインタの複雑な操作をあまり考えずにC++が裏で勝手にやってもらうということができるようになる。  
その１つに`unieuq_ptr`というクラスが定義されているのでこれを使用する。  
  
この`unique_ptr`では、**ある変数のアドレスを所持しているポインタは必ず１つだけである** ということが保証される。これにより、変数が勝手に解放されておりコアダンプしてしまうことが少なくなる。また、自動でC++が、このポインタを使わなくなったらメモリから解放するという機能があるので、`free()`する手間がなくなる。  
  
この資料では、Cのコードと対比させながら使い方を紹介する。 
また、これを使用するには
```cpp
#include <memory>
using namespace std;
``` 
を記述してく必要がある。
  
int型の変数のポインタを扱う時は、
```c
int *ptr = (int*)malloc(sizeof(int));
ptr* = 3;
```
`unique_ptr`を使うと
```cpp
unique_ptr<int> p = make_unique<int>(num);
```
このように、
|ポインタの型|ポインタを定義して、初期値を代入する(`malloc`と同じ)|
|---------------|-----------------|
|`unique_ptr<型>`|`make_unique<型>(初期化用の値)`|
  
少し難しいと思うので、とりあえず. **`malloc`を使う場面があったら、変わりに`unique_ptr<>`の型で`make_unique`を使っておけばいい**と考えていい
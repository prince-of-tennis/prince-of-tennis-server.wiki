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
Cで配列があったがそれは最初に配列のサイズを指定しなければいけなかった。また、配列
# 読みやすいコードの書き方

# 概要

本レクチャーでは、読みやすいコードの書き方を紹介する。

リーダブルコードという書籍を参考にしている。本書籍は「エンジニアが読みべき本」のような話題になると絶対といっていいほど挙げられる良書である。気になった方は是非読んでみてほしい。

![alt text](image.png)

---

# 理解しやすいコードとは

<p align="center"><img src="images/01_understandable.svg" width="400" alt="理解しやすいコードとは"></p>

本題に入る前に先に理解しやすいコードとは何か定義しておく。

理解しやすいコードとは**ほかの人が最短時間で理解できる**ように書かれたコードである。

この**理解**とは、変更を加えたりバグを見つけたりすることができるというレベルを指している。

理解しやすいコードを書けるようになるには**常に一歩下がって「このコードは理解しやすいだろうか？」**と自問自答してみることが大切。

---

# コードの美しさ

<p align="center"><img src="images/02_beauty.svg" width="280" alt="コードの美しさ"></p>

コードの美しさとは、その名の通りコードの見た目の美しさである。

文字が詰まっていて一行一行の長さも長すぎて折り返しているようなコードを見た時に読む気が失せた経験はないだろうか。
見た目の美しさを改善することは、読む側の負担を少なくすることに直結する。

コードの美しさを改善するためのテクニックをいくつか紹介する。

## 一貫性のある簡潔な改行位置を守る

❌ **悪い例**

```python
user1 = create_user("Taro", 20,
    "taro@example.com")  # 途中で改行している
user2 = create_user(
    "Hanako",
    25, "hanako@example.com"
    )  # 改行位置も閉じ括弧の位置もバラバラ
user3 = create_user("Jiro",
                    30,
                    "jiro@example.com")  # 開き括弧に揃えている
```

✅ **良い例**

```python
user1 = create_user(
    "Taro",
    20,
    "taro@example.com",
)
user2 = create_user(
    "Hanako",
    25,
    "hanako@example.com",
)
user3 = create_user(
    "Jiro",
    30,
    "jiro@example.com",
)
```

## メソッドを使用できるところは使用して、コードを整列させる

❌ **悪い例**

```python
number_array = [1, 2, 3, 4, 5]

def add_value_for_array(array, num):
    trimmed_array = []
    for i in range(1, len(array) - 1):
        trimmed_array.append(array[i])

    result = []
    for elem in trimmed_array:
        result.append(elem + num)

    return result
print(add_value_for_array(number_array, 5))
```

✅ **良い例**

```python
number_array = [1, 2, 3, 4, 5]

def add_value_for_array(array, num):
    trimmed_array = array[1:-1]
    result = [elem + num for elem in trimmed_array]

    return result

print(add_value_for_array(number_array, 5))
```

## 縦の線をまっすぐにする

オブジェクトなどで縦の線を揃えるように意識して並べる。

❌ **悪い例**

```python
array = [
    [1,2,3],[4,5,6],
    [7,8,9],[10,11,12],[13,14,15]
]
```

✅ **良い例**

```python
array = [
    [1,2,3],
    [4,5,6],
    [7,8,9],
    [10,11,12],
    [13,14,15]
]
```

## 一貫性と意味のある並びにする

もし```number_array = [1, 2, 3, 4, 5]```という配列を用意して、「よし！数字の配列は昇順にしよう！」　と決めたら、他の箇所でも昇順にする。ある場所では昇順、ある場所では降順のように一貫性のない並びにはしない。どの並び順にするかは、コードにおいて最適な並び順にする。

## 宣言をブロックにまとめる・コードを「段落」に分割する

❌ **悪い例**

```python
test_string1 = "apple"
test_string2 = "grape"
existing_strings = ["apple", "banana", "orange"]
def check_existing_string(target_string, existing_strings):
    if target_string in existing_strings:
        print("OK")
    else:
        print("NG")
check_existing_string(test_string1, existing_strings)
check_existing_string(test_string2, existing_strings)
```

上記は動作はするものの、改行や段落分けがされておらず、実行のためのコードが関数の上にあるなど、わかりにくい順番で置かれている。

✅ **良い例**

```python
def check_existing_string(target_string, existing_strings):
    # リストの要素に存在する文字列かどうかを調べる
    if target_string in existing_strings:
        print("OK")
    else:
        print("NG")


existing_strings = ["apple", "banana", "orange"]

test_string1 = "apple"
test_string2 = "grape"

check_existing_string(test_string1, existing_strings)
check_existing_string(test_string2, existing_strings)
```

このように、適宜段落や改行を挟み、コメントを掲載することでわかりやすいコードになる。
コメントの書き方については次章で。

# コメントすべきことを知る

<p align="center"><img src="images/03_what_to_comment.svg" width="280" alt="コメントすべきことを知る"></p>

## コメントするべきでは「ない」こと

- コードからすぐわかることをコメントに書かない
- 関数の名前と引数をそのまま文章形式で書くような「コメントのためのコメント」のようなことをしない
- わかりにくい関数名を補助するようなコメントの場合は、まず関数名を変更する

❌ **悪い例**

```python
# 2つの数字を足し合わせる関数
def numfunc(num_a, num_b):
    # ここで2つの数字を足し合わせる
    return num_a + num_b
```
関数名が適当すぎるし、不要なコメントがついている。

✅ **良い例**

```python
def add_two_numbers(num_a, num_b):
    return num_a + num_b
```

## 自分の考えを記録する
コードを書いているときに気づいた大切な点を記載しておく。
例えば、コードに対して欠陥がある場合は```TODO:サブクラスを作って整理```などのように記載する。
欠陥や改善点を皆に知らせることを忌避しない。
よくある記法を以下に示す。

| 記法 | 典型的な意味 |
| --- | --- |
| TODO: | 後で手を付ける |
| FIXME: | 既知の不具合があるコード |
| HACK: | あまりキレイじゃない解決策 |
| XXX: | 危険！大きな問題がある |


他にも、定数を定めたときになぜその値にしたのか？などは書いた人にしかわからないので、考えを記載しておく。

```python
# 10個が購入上限のため
MAX_ITEMS = 10
```

この時に**読み手（ここでは、コードを自分のように熟知していない人のこと）の立場になって何をコメントするべきか考える**ことが大切。

## 全体コメントと要約コメント

例えば、新しくコードに触れる人にそのコードを説明するという場面がある。
ソースコードを見ただけではわからない全体情報を口頭で補足しなければならない。
この口頭で補足しなければならない情報はコメントとして残しておくべき。

口頭で補足が必要そうな、大きな関数の塊などにも適宜要約コメントを挟んでおくと理解がしやすい。

## コメントの書き方
- まずは思っていることを書く。
（例：「やばい！これはリストに重複があったら面倒なことになる」）

- もっと詳細な言葉に書き換える。
（例：やばい→注意、これ→このコード、面倒なこと→実装が難しい「注意：このコードはリストに重複があったら実装が難しくなります」）

# コメントは正確で簡潔に

<p align="center"><img src="images/04_precise_comment.svg" width="280" alt="コメントは正確で簡潔に"></p>

## 代名詞を避ける

「データをキャッシュに入れる、ただし、先にそのサイズをチェックする」
この場合の「その」は何を指すか曖昧。データ？キャッシュ？
なるべく具体的に指し示すようにする。「データをキャッシュに入れる、ただし、先にそのデータサイズをチェックする」

## 入出力のコメントに実例を使う

❌ **悪い例**

```python
# "src"の先頭や末尾にある"chars"を除去する
def strip_chars(src, chars):
    ...
```
srcの末尾に複数のcharsがあったらどうなるのか？などさまざまなケースに答えるコメントになっていない。

✅ **良い例**

```python
# 実例：strip_chars("abba/a/ba", "ab") は "/a/" を返す
def strip_chars(src, chars):
    ...
```

これでどのような動きになるかわかりやすくなった。

## 情報密度の高い言葉を使う

❌ **悪い例**

```python
# 所在地から余分な空白を除去する。それから「Avenue」を「Ave.」にするなどの成形を施す。
# こうすれば、表記がわずかに違う所在地でも同じものであると判別できる。
```

コメントが長すぎる。やっていることは正規化（比較や分析を容易にするために、データの単位やスケールを共通の基準に整えること）だ。だから下記のように書く。

✅ **良い例**

```python
# 所在地を正規化する（例："Avenue" -> "Ave."）
```

このようにコメントを簡潔にする。

# 巨大な式を分割する

<p align="center"><img src="images/05_split_expression.svg" width="280" alt="巨大な式を分割する"></p>

## 説明変数を導入する

下記のようなコードがある。文からaを取り出して表示しようとしている。

❌ **悪い例**

```python
text = "Hello! My name is Taro."
print(list(text[19:])[0])  # 「a」が表示される
```

その式でやっていることを変数名として（説明変数）代入するだけで、何をしているのかわかりやすくなる。

✅ **良い例**

```python
text = "Hello! My name is Taro."
pick_out_a = list(text[19:])[0]
print(pick_out_a)
```

## 同じ式がいくつも出てきたら要約変数でまとめる。

関数内で同じ式が出てくることがある。

❌ **悪い例**

```python
def calculate_area_and_perimeter(length, width):
    total = length * width + 2 * (length + width) + 10 * (length * width) - (width + length)
    return total
```

このような場合は要約変数で関数の上部に抽出して使用する。
行数は増えるが、コンパクトで読みやすいコードになる。

✅ **良い例**

```python
def calculate_area_and_perimeter(length, width):
    area = length * width
    perimeter = 2 * (length + width)
    temp_calculation = 10 * area - (width + length)

    total = area + perimeter + temp_calculation
    return total
```

# 一度に1つのことを

<p align="center"><img src="images/06_one_thing.svg" width="280" alt="一度に1つのことを"></p>

一つの関数で一つのことを処理するようにして、コードの再利用性を高めたりメンテナンスをしやすくしたりする効果がある。
一度に1つのことをすることは関数だけでなく、例えば条件分岐のブロックのレベルでもやるべきことである。

## 一度に一つのタスクを処理する

例えば、あるスコアに対してupボタンを押したら+１されて、downボタンを押したら-１されるような実装をする。

❌ **悪い例**

```python
def vote_changed(old_vote, new_vote):
    score = get_score()

    if new_vote != old_vote:
        if new_vote == "Up":
            score += (2 if old_vote == "Down" else 1)
        elif new_vote == "Down":
            score -= (2 if old_vote == "Up" else 1)
        elif new_vote == "":
            score += (-1 if old_vote == "Up" else 1)
    set_score(score)

vote_changed(old_vote, new_vote)
```

ここで行なっているタスクを分解してみると、
1.old_voteとnew_voteを数値に変換する
2.scoreを更新する
そのため、下記のコードに改良することができる。

✅ **良い例**

```python
# old_voteとnew_voteを数値に変換する
def vote_value(vote):
    if vote == "Up":
        return +1
    if vote == "Down":
        return -1
    return 0

# scoreを更新する
def vote_changed(old_vote, new_vote):
    score = get_score()

    score -= vote_value(old_vote)
    score += vote_value(new_vote)

    set_score(score)
```

読みにくい、何をしているのかわかりにくいコードがあればまず、そこで行われているタスクを全て列挙する。そして、別の関数やクラスに分割できるタスクを分割する。
ここで最も難しいことはプログラムがおこなっていることを正確に説明してタスクに落とし込むことである。

# コードに思いを込める

<p align="center"><img src="images/07_intent.svg" width="280" alt="コードに思いを込める"></p>

自分よりも知識が少ない人が理解できるような「簡単な言葉」で説明する必要がある。
ポイントは下記の三点。

- コードの動作を簡単な言葉で同僚にもわかるように説明する
- その説明の中で使っているキーワードやフレーズに注目する
- その説明に合わせてコードを書く

ロジックを単純化するには、まずロジックを簡単な言葉で説明する。
そして、まず提供されているライブラリやメソッドによって簡潔なコードにできないか検討する。
再度ロジックを簡単な言葉で説明して改善していく。

問題を声に出して説明するだけで解決策が見つかることがある。

# 短いコードを書く

<p align="center"><img src="images/08_short_code.svg" width="280" alt="短いコードを書く"></p>

コードはなるべく書かないほうが、保守の手間も少なくて済むし、コードが増えすぎたプロジェクトはその後の開発も難しくなる。
コードをなるべく書かないようにするポイントは以下の三点。

## 不必要な機能をプロダクトから削除する、過剰な機能は持たせない

念の為の機能は作っても使わない。そのとき必要な機能を実装する。

## 最も簡単に問題を解決できるような要求を考える

問題を解決するために、何をコードに要求して実装すれば良いのかよく考える。
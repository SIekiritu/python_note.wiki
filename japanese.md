Welcome to the python_note wiki!
基本的な文法

# 1. コメント
```
# 一行コメント


'''複数行コメント'''
```
# 2.変数には型がありますか?

いいえ、文字列変数は、変数が文字列であることを意味するのではなく、変数に文字列が格納されることを意味します。

# 3.型変換

int(x)  # x を整数に変換

float(x) #x を浮動小数点数に変換

str(x) # x を文字列に変換

# 4.識別子 (Python では大文字と小文字が区別されます)

これは、ユーザーがプログラミング時に変数、クラス、メソッドなどに名前を付けるために使用する一連の名前です。

キーワードを識別子として使用することはできません。

False、True、None、and、as、assert、break、class、continue、def、del、elif、else、except、、finally、for、from、global、if、import、in、is、lambda、nonlocal、not、or、pass、raise、return、try、while、with、yield

# 5.オペレーター
![image](https://github.com/SIekiritu/python_note/assets/99315967/d0b21b7c-0e1f-46a5-afac-77744a79f629)



# 6.文字列

定義
![image](https://github.com/SIekiritu/python_note/assets/99315967/5b8446bb-e4cd-4f37-a357-a62ef752bbe0)


文字列フォーマット 1 (str1)
精度制御の構文は次のとおりです。 m.n 形式制御 (%5d、%5.2f、%.2f など)。m と .n は両方とも省略できます。

文字列フォーマット 2 (str2 など、f に注意してください)
この方法: タイプを無視し、精度を制御しません。精度が要求されない場合に素早く使用するのに適しています。
```
name = "張三"
age = 25
salary = 300000.0
str1 = "名前:%s,年龄:%d,給与:%.2f" % (name, age, salary)
str2 = f"名前:{name},年龄:{age},給与:{salary}"
print(str1 +'\n'+ str2)
```
结果

名前:張三,年龄:25,給与:300000.00
名前:張三,年龄:25,給与:300000.0
# 7.表达式
```
name = "張三"
age = 25
salary = 300000.0
aveSalary = salary/12
print(f"名前:{name},年龄:{age},給与:{salary}")
print("%s的月工资:%.2f" % (name, aveSalary))
```
结果

名前:張三,年龄:25,給与:300000.0

張三の月給:25000.00

# 8.データの入出力

input()、取得されるのは文字列であることに注意してください; print()、出力。
```
name = input("name:")
age = input("age:")  # inputは文字列を取得します
age = int(age)  # 型変換
salary = 300000.0
aveSalary = salary/12
print(f"名前:{name},年龄:{age},給与:{salary}")
print("%s的月工资:%.2f" % (name, aveSalary))
```
结果

name:李四
age:28
名前:李四,年龄:28,給与:300000.0
李四の月給:25000.00
# 9.条件文

if elif ... else

スリーチャンスナンバー推測の例
```
import random
num = random.randint(1, 10)

for i in range(0, 3):
    inputNum = input("推測した数字を入力してください：")
    inputNum = int(inputNum)
    if inputNum == num:
        print("おめでとうございます、あなたの予想は正しかったです！")
        exit()
    elif inputNum > num:
        print(f"{inputNum}大きい")
    else:
        print(f"{inputNum}小さい")
print("残念ながら、チャンスはありません。答えは次のとおりです。：", num)
```
# 10.ループ文

whileループ文、forループ文。

実行できる機能は基本的に同じですが、いくつかの違いがあります。

while ループのループ条件はカスタマイズされており、ループ条件を自分で制御できます。

for ループは、コンテンツのバッチ (厳密にはシーケンス タイプのコンテンツ: 文字列、リスト、タプルなど) を 1 つずつ処理する「ポーリング」メカニズムであり、処理するデータを受動的に取得することしかできません。

'''
出力九九（whileの例）
'''
```
i = 1
while i <= 9:
    j = 1
    while j <= i:
         # \t: タブ文字; end='' の役割: 出力は折り返されません
        print(f"{j}*{i}={j*i}\t", end='')
        j += 1
    print()  # 改行を出力する
    i += 1
```
结果
```
1*1=1
1*2=2 2*2=4
1*3=3 2*3=6 3*3=9
1*4=4 2*4=8 3*4=12 4*4=16
1*5=5 2*5=10 3*5=15 4*5=20 5*5=25
1*6=6 2*6=12 3*6=18 4*6=24 5*6=30 6*6=36
1*7=7 2*7=14 3*7=21 4*7=28 5*7=35 6*7=42 7*7=49
1*8=8 2*8=16 3*8=24 4*8=32 5*8=40 6*8=48 7*8=56 8*8=64
1*9=9 2*9=18 3*9=27 4*9=36 5*9=45 6*9=54 7*9=63 8*9=72 9*9=81
```
for の例: 数字の中に a はいくつありますか?

注：for a in name の変数はループ内の一時変数であり、スコープはループ内にあります。アクセスする必要がある場合は、この変数をループの外で定義してください。
```
name = "zhangsan is a boy"
count = 0
for a in name:
    if a == 'a': 
        count += 1
print(f"a は{count}つあります")
```
結果: a は 3 つあります

continue と break

continueキーワード: このサイクルを中断し、次のサイクルに直接入る

break：エンドループ

# 11.関数

意味
def 関数名 (パラメータで渡される):
    関数本体
    returnを返す

注:
 1. 最初に関数を定義してから、その関数を呼び出します。
 2. パラメータは必須ではないため、省略できます。
    戻り値は必須ではないので省略できます。

仮パラメータと実パラメータ

![image](https://github.com/SIekiritu/python_note/assets/99315967/0a18b15b-abf3-4f00-ae44-2e8d725e9de5)


戻り値

![image](https://github.com/SIekiritu/python_note/assets/99315967/65b53710-ba96-4185-8a79-bc2eb57881a7)


None戻り値

Noneは'NoneType'型のリテラルで、空、意味がないことを表すために使用されます。

関数はどのように None を返すのですか: return ステートメントを使用せずに None を返します。積極的に None を返します。

使用シナリオ: 関数の戻り値、判定が False に相当する場合、変数の定義

関数のドキュメント (関数を説明する複数行のコメント)

```
def count_a(name):
    """
    :param name:テストする文字列
    :return: 文字列内の a の数
    """

    count = 0
    for a in name:
        if a == 'a':
            count += 1
    return count

str = "ZhangSan is a boy"
num = count_a(str)
print(f"{num}のaがあります")
```

関数スコープ内の変数

![image](https://github.com/SIekiritu/python_note/assets/99315967/efdba7ad-1036-42fa-b959-67e0ba4322c4)


# # データコンテナ

#　1. まとめ

1.データコンテナとは何ですか?

複数の要素を格納できる Python データ型

2. Python にはどのようなデータ コンテナがありますか?

list (リスト)、tuple (タプル)、str (文字列)、set (コレクション)、dict (辞書)。

それぞれに特徴がありますが、いずれも複数の要素を収容できるという特徴を満たしています。

# 2.list (リスト)

1.意味
```
myList = ["贾宝玉", "林黛玉", "薛宝钗", 1, 2, 3]
print(myList)
myList[-1] = "王熙凤"
print(myList[-1])
print(myList[2])
ループ
for name in myList:
    print("姓名：", name)
```
結果

['贾宝玉', '林黛玉', '薛宝钗', 1, 2, 3]

王熙凤

薛宝钗

![image](https://github.com/SIekiritu/python_note/assets/99315967/8c8b309f-3449-4f60-8fd2-52d494a69998)



2.いくつかの操作

![image](https://github.com/SIekiritu/python_note/assets/99315967/686aca55-7615-40d6-8d03-9081fbc44bbe)



# 3.tuple (タプル)

1.意味：

a_tuple = ("贾宝玉", "林黛玉", "薛宝钗", 1, 2)

print(a_tuple)
結果

('贾宝玉', '林黛玉', '薛宝钗', 1, 2)

2.タプルの特徴:

 複数のデータを収容できます。

 さまざまな種類のデータ (混合) に対応可能

 データは順番に格納されます (添字インデックス)

 重複データの存在を許可する

 変更（要素の追加や削除など）はできません。

 ループのサポート

 ほとんどの機能はリストと同じですが、変更できない機能が異なります。

3.一般的な方法

![image](https://github.com/SIekiritu/python_note/assets/99315967/bdb53fdd-232d-4c79-b099-6c13b859aa59)


# 4.string(文字列)

1.データ コンテナーとしての文字列には次の特性があります。

文字列のみを保存できます

任意の長さ (メモリ サイズに応じて)

添字インデックスのサポート

重複した文字列の存在を許可する

変更（要素の追加や削除など）はできません。

ループのサポート

2.一般的な方法

例:strip() と split() のデモンストレーション
```
a = "  \n渡辺\n河合  \n"
b = a.strip()  # 文字列の先頭と末尾にあるスペースと改行を削除して、文字列を返します。
 b:'渡辺\n河合'
c = a.split()  # 文字列を分割してリストを返すには、スペースと \n を区切り文字として使用します。
 c:['渡辺', '河合']
```
例: 分割文字列
```
my_str = "itheima itcast boxuegu"
numIT = my_str.count("it")  # 文字列内の「it」の数を数えます
new_my_str = my_str.replace(" ", "|")  # | に置き換えます。
str_list = new_my_str.split("|")  # 分割文字列

print(f"文字列 {my_str} には {numIT} 個の文字があります")
print(f"文字列 {my_str} 内の | をスペースに置き換えた後の新しい文字列: {new_my_str}")
print(f"新しい文字列 {new_my_str} 内の | で分割されたリストは: {str_list}")

```
結果：
文字列 itheima itcast boxuegu に it 文字が 2 つあります
文字列 itheima itcast boxuegu 内の | を置き換えた後の新しい文字列: itheima|itcast|boxuegu
新しい文字列 itheima|itcast|boxuegu 内で | で分割されたリストは次のようになります: ['itheima', 'itcast', 'boxuegu']

# 5.シーケンス

1.シーケンスとは何ですか?

添え字インデックスをサポートする、連続的で順序付けられたコンテンツを含むデータ コンテナーのタイプ (リスト、タプル、文字列) 

2.シーケンスをスライスする方法
```
heima = "你好好学习，你天天向上，加油！"
new_heima = heima[12:2:-1] # '加，上向天天你，习学'
シーケンス[開始:終了:ステップ]
```

開始は省略可能ですが、省略した場合は先頭から開始します。

終了は省略可能で、省略した場合は最後で終了となります。

ステップ サイズは省略可能で、省略されたステップ サイズは 1 です (負の数にすることもでき、逆の順序で実行することを示します)。

"""
シーケンスをスライスして”上向天天“を取得します
"""
```
heima = "你好好学习，你天天向上，加油！"
你天天向上を取得します
heima = heima.split("，")[1]  # 真ん中の文字列を取得します
逆文字列
new_heima = heima[::-1]  # 逆スライス：上向天天你
new_heima = new_heima.replace("你", "")  # 你をからに置換：上向天天
print(new_heima)  # 出力： 上向天天
```
# 6.集合（set）

1.集合には次の特徴があります。

複数のデータに対応可能

さまざまな種類のデータ (混合) に対応可能

データは順序付けされていない状態で保存されます (添え字インデックスはサポートされていません)
。
重複データの存在は許可されません

変更可能（要素の追加や削除など）

for ループをサポートしますが、while はサポートしません

2.意味

"""
集合練習： 情報の重複排除
"""
```
my_list = ["贾宝玉", "林黛玉", "王熙凤", "贾宝玉", "林黛玉", "王熙凤", "XiFeng", "DaiYu", "XiFeng", "DaiYu"]
my_set = set()
# my_set = {}  # 定義されているのは集合ではなく辞書です
for beauty in my_list:
    my_set.add(beauty)
print(f"リスト{my_list}をセット{my_set}に格納した結果")
```
"""
结果
リスト['贾宝玉', '林黛玉', '王熙凤', '贾宝玉', '林黛玉', '王熙凤', 'XiFeng', 'DaiYu', 'XiFeng', 'DaiYu']集合に保存後 {'王熙凤', 'DaiYu', '贾宝玉', 'XiFeng', '林黛玉'}
"""
3.常用操作

# 7.辞書（dict）

![image](https://github.com/SIekiritu/python_note/assets/99315967/4383f487-daaa-48d4-aada-c437c3b5142a)


常用操作

![image](https://github.com/SIekiritu/python_note/assets/99315967/d362d6ef-0e93-4550-9b6b-0d74b863714f)

例

"""
辞書の例: 昇給、昇進
"""
```
company = {'新一': {'住居': '東京豊島', '月収': 8000, 'レベル': 5},
              '新二': {'住居': '大阪', '月収': 6000, 'レベル': 5},
              '新三': {'埼玉県': '恒武源', '月収': 5000, 'レベル': 4},
              '新四': {'住居': '千葉県', '月収': 900, 'レベル': 2},
              '新五': {'住居': '豊島', '月収': 900, 'レベル': 2}}
for person in company:
     找出大丫头们，给她们涨工资，升级
    if company[person]['レベル'] == 2:
        company[person]['レベル'] += 1
        company[person]['月収'] += 1000

print(company)
```
# 8.まとめ

![image](https://github.com/SIekiritu/python_note/assets/99315967/a73f5cd4-51fa-47ef-ba59-0eea1654735f)



さまざまなタイプのデータ コンテナーの特性に基づいて、そのアプリケーション シナリオは次のとおりです。

リスト: データのバッチ、変更可能で反復可能なストレージ シナリオ

タプル: データのバッチ、変更不可能で反復可能なストレージ シナリオ

文字列: 文字列の保存シナリオ

集合: データのバッチ、重複排除ストレージのシナリオ

辞書: データのバッチ。キーによって値を取得できるストレージ シナリオ


共通操作

![image](https://github.com/SIekiritu/python_note/assets/99315967/3351bd79-eb35-4417-b938-b7243abfa251)


# Python ファイル操作

# 1. ファイルのエンコード

コンテンツとバイナリ間のやり取りのロジックを記録した一連のルールで、UTF-8 が一般的に使用されます。

#2. ファイル操作

![image](https://github.com/SIekiritu/python_note/assets/99315967/46e996c7-7801-4315-9db1-1c583c1d02b5)


﻿

"""
open(file,mode,encoding)例：ファイル内の文字列の数を数える
"""
```
coding=utf-8

f = open("红楼梦.txt", 'r', encoding='UTF-8')

hongLou = f.read()  # ファイルからすべての情報を読み取り、文字列を返します。
count1 = hongLou.count("丫鬟")
print(f"方法 1: ファイル "紅楼夢.txt" には {count1} 個の 丫鬟 があります)

lines = f.readlines()  # ファイルの内容全体を取得してリストを返します。各行はリストの要素です。
count2 = 0
for line in lines:
    print(line.strip())  # ストリップは、文字列内の先頭と末尾のスペースと改行を削除します。
    names = line.split()  # 文字列を分割してリストを返すには、スペースと \n を区切り文字として使用します。
    for name in names:
        if name == "丫鬟":
            count2 += 1

print(f"方法 2: ファイル "紅楼夢.txt" には {count2} 個の丫鬟 があります)

f.close()
```
ファイルの書き込みと追加
1. ファイルを書き込むには、open 関数の「w」モードを使用します。

ファイルに追加するには、open 関数の「a」モードを使用します。

2. 次のような書き込みと追加の方法は同じです。

write()、コンテンツを書き込む

flash()、ハードディスクの内容を更新します

3.注意事项:

w/a モードでは、ファイルが存在しない場合は新しいファイルが作成されます。

w モードでは、ファイルが存在する場合、元のコンテンツはクリアされます。a モードでは、元のコンテンツの後に追加のコンテンツが書き込まれます。

close()メソッドとflush()メソッドの機能

```
f1 = open("红楼梦1.txt", "w", encoding="UTF-8")  # utf8 文字化け対策コード
f1.write("石头记")
f1.close()
```
```
f1 = open("红楼梦1.txt", "a", encoding="UTF-8")
f1.write("\n木石前盟")
f1.close()
```
ファイル：红楼梦1.txt

石头记

木石前盟

バックアップファイルの例
```
fileName = "金陵十二钗.txt"
#バックアップファイル名
new_fileName = "金陵十二钗.txt.bak"

#ファイルを読み取る
with open(fileName, 'r', encoding='utf-8') as f:
    jinChai = f.readlines()
out_file = open(new_fileName, 'w', encoding='utf-8')
#バックアップファイルの書き込み
for line in jinChai:
     #又副册のデータ削除
    if line.split()[1] == "又副册":
        break
    out_file.write(line)

out_file.close()
```
ファイル：金陵十二钗.txt

林黛玉 正册
薛宝钗 正册
贾元春 正册
贾迎春 正册
贾探春 正册
贾惜春 正册
贾巧姐 正册
史湘云 正册
妙玉 正册
王熙凤 正册
李纨 正册
秦可卿 正册
香菱 副册
薛宝琴 副册
尤二姐 副册
尤三姐 副册
邢岫烟 副册
李纹 副册
李绮 副册
夏金桂 副册
秋桐 副册
小红 副册
龄官 副册
娇杏 副册
晴雯 又副册
袭人 又副册
平儿 又副册
鸳鸯 又副册
紫鹃 又副册
莺儿 又副册
玉钏 又副册
金钏 又副册
彩云 又副册
司棋 又副册
芳官 又副册
麝月 又副册
文件：金陵十二钗.txt.bak

林黛玉 正册
薛宝钗 正册
贾元春 正册
贾迎春 正册
贾探春 正册
贾惜春 正册
贾巧姐 正册
史湘云 正册
妙玉 正册
王熙凤 正册
李纨 正册
秦可卿 正册
香菱 副册
薛宝琴 副册
尤二姐 副册
尤三姐 副册
邢岫烟 副册
李纹 副册
李绮 副册
夏金桂 副册
秋桐 副册
小红 副册
龄官 副册
娇杏 副册
# # 第九章--異常（bug）

# 1.異常とそのキャッチ方法

![image](https://github.com/SIekiritu/python_note/assets/99315967/909a9a26-42b0-404d-aa6e-e4c3b6fd395f)



"""
異常キャッチ
"""

file_name = "红楼梦1.txt"
存在しないファイルを開く
1. 異常が発生した場合は、Except でステートメントを実行し、すべての異常をキャッチします
```
try:
    f = open(file_name, 'r', encoding='utf-8')
except Exception as e:
    # 異常が発生した場合、プログラムは停止せずに次のステートメントが実行されます。
    print(e)
    f = open(file_name, 'w', encoding='utf-8')
```
# 2. 指定された異常をキャッチする
```
try:
    1/0
except ZeroDivisionError as e:
    print("除数を0にすることはできません")
    print(e)
```

# 3. 複数の異常をキャッチする
 else とfinally はオプションです
```
try:
    print(1/1)
except (ZeroDivisionError, NameError) as e:
    print("除数を0にすることはできません")
    print(e)
else:
    print("else ステートメントの内容を異常なく実行します")
finally:
    print("異常の有無にかかわらず、finally の内容が実行されます。")
    f.close()
```
異常キャッチ 2、---異常の推移性

"""
異常キャッチ 2、---異常の推移性
"""
```
def readTxt(file_name):
    f = open(file_name, 'r', encoding='utf-8')
    for name in f:
        print(name)

file_name = "红楼梦1.txt"
```
存在しないファイルを開く
```
try:
    readTxt(file_name)
except Exception as e:
    # 異常が発生した場合、プログラムは停止せずに次のステートメントが実行されます。
    print(e)
```
# # 2.pythonモジュール

# 1.モジュールとは何ですか?

モジュールは、インポートして使用できるクラス、関数、変数などを含む Python コード ファイルです。

# 2. モジュールのインポート方法

[from　モジュール名] import [モジュール|クラス|変数|関数|*] [as 别名]

# 3.from は省略できます。直接インポートするだけです

asは省略できるので「.」を使用して階層関係を決定します

モジュールのインポートは通常、コード ファイルの先頭に記述されます。

# 4.カスタムモジュール

![image](https://github.com/SIekiritu/python_note/assets/99315967/5601997f-a351-49e6-98c1-3b1befea9fd6)

__all__はimport * 時にどの関数をインポートできるかを制御できます 

使用法：__all__ = ['fun1','fun2']

例：__main__

"""
カスタムモジュール day4_bug.py
"""
```
def readTxt(file_name):
    f = open(file_name, 'r', encoding='utf-8')
    for name in f:
        print(name, end='')
```
mainはなく、呼び出し時に実行されます
```
file_name = "红楼梦.txt"

readTxt(file_name)
```

__main__モジュールが参照されるときに、main の部分が実行されないことが保証されます。

pycharmショートカットキー：mainと入力して直接ジャンプしますif __name__ == '__main__':

```
if __name__ == '__main__':
    file_name = "红楼梦1.txt"
    readTxt(file_name)
```
このモジュールを参照してください

"""
カスタムモジュールの呼び出し
"""
```
from day4_bug import readTxt
readTxt("../day03/红楼梦.txt")
```
実行結果：__main__で囲まれていないファイルの内容が呼び出されるため、紅楼夢.txtの内容が出力されます。

红楼梦.txtファイルの内容は次のとおりです：
王熙凤
贾宝玉
贾琏
贾政
贾敏
../day03/红楼梦.txtファイルの内容は次のとおりです：
贾宝玉 住处 怡红院 月钱 8000
林黛玉 住处 潇湘馆 月钱 6000
薛宝钗 住处 蘅芜院 月钱 5000
袭人 住处 怡红院 月钱 900
晴雯 住处 怡红院 月钱 900

3.pythonパッケージ

![image](https://github.com/SIekiritu/python_note/assets/99315967/0cebcb88-81b1-4212-8124-22c4da914a1d)



例

![image](https://github.com/SIekiritu/python_note/assets/99315967/1a1b7965-df0a-48f6-b4c6-d3e8931b745b)


# # 第10-12章--可視化図

# 1.jsonデータ形式

![image](https://github.com/SIekiritu/python_note/assets/99315967/f062901f-5cb5-4834-8251-728a09dfaa00)



# 2.PyEchartsパッケージ

![image](https://github.com/SIekiritu/python_note/assets/99315967/087a268f-d903-4cd4-ae64-c0bdba21f1df)



オンラインドキュメント：https://pyecharts.org/#/zh-cn/intro

![image](https://github.com/SIekiritu/python_note/assets/99315967/454b10da-d7c3-421b-b8cd-7c31710b4706)



例

![image](https://github.com/SIekiritu/python_note/assets/99315967/661fdda5-3764-40ef-b158-ee8bd7bae6fe)


## フェーズ 2 の第 1 章 --オブジェクト指向

# 1.クラス定義

![image](https://github.com/SIekiritu/python_note/assets/99315967/02b64066-4154-4cfe-93c8-b83ac1ab84d2)

# 2.オブジェクト指向プログラミング

オブジェクト指向プログラミングとは、オブジェクトを使用したプログラミングです。

つまり、クラスを設計し、クラスに基づいてオブジェクトを作成し、オブジェクトを使用して特定の作業を完了します。

# 3.いくつかの組み込みメソッド

![image](https://github.com/SIekiritu/python_note/assets/99315967/c90d5bd3-e364-4891-ab3a-3362be3ebd83)


# 4.プライベートメンバー、カプセル化

![image](https://github.com/SIekiritu/python_note/assets/99315967/a252a587-ebea-44be-a4f2-cd004fb2575b)


# 5.継承 -- 単一継承、多重継承

![image](https://github.com/SIekiritu/python_note/assets/99315967/74893ee6-5fcf-4736-a369-34bb2fdd40ba)


親クラスのメンバーのメソッドとプロパティをオーバーライドする

![image](https://github.com/SIekiritu/python_note/assets/99315967/6a7e486a-0d21-4fc0-8252-027d9ad90655)

# 6.型の注釈

コード内にデータ型を記述する

![image](https://github.com/SIekiritu/python_note/assets/99315967/36666e54-6609-453b-8274-1048cd699b60)


メソッドの注釈

![image](https://github.com/SIekiritu/python_note/assets/99315967/3a29813d-b34a-4199-bc2a-d441753a060c)


Union 型の Union typeの 注釈

![image](https://github.com/SIekiritu/python_note/assets/99315967/ee6eece3-1298-4b98-9a10-04860f13dafc)


# 7.ポリモーフィズム

![image](https://github.com/SIekiritu/python_note/assets/99315967/b601f704-4417-4e0e-8688-7f02992579ee)


例

![image](https://github.com/SIekiritu/python_note/assets/99315967/701cc239-5f3e-483e-baaa-026b085cf2b7)


##  フェーズ 2 の第 2 章--SQL

# 1.SQLの基本

1. SQL言語とは何ですか?効果は何ですか？

SQL: 構造化クエリ言語。データベースの操作に使用され、ほとんどのデータベース ソフトウェアで一般的に使用されます。

2. SQL の特徴:
大文字小文字を区別しません
; で終わる必要があります。
単一行および複数行のコメントをサポート
単一行コメント: -- コメントの内容 (-- の後にはスペースが必要です)
単一行コメント: #コメントの内容 (# の後にスペースは使用できませんが、スペースを追加することをお勧めします)
複数行のコメント: /* コメントの内容 */
3. SQL言語の分類

データ定義：DDLData Definition Language）ライブラリの作成と削除、テーブルの作成と削除など create、drop、show
データ操作：DML（Data Manipulation Language）データの追加、変更、削除などを行う。
データ制御: DCL（Data Control Language）は、ユーザーの追加、削除、パスワードの変更、権限管理などを行います。
データ クエリ: DQL（Data Query Language） は、要件に基づいてデータをクエリおよび計算します。语言的分类

数据定义：DDL（Data Definition Language）库的创建删除、表的创建删除等create、drop、show
数据操纵：DML（Data Manipulation Language）新增、修改、删除数据等
数据控制：DCL（Data Control Language）新增、删除用户、密码修改、权限管理等
数据查询：DQL（Data Query Language）基于需求查询和计算数据
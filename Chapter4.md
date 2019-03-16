# 備忘録 『プロを目指す人のためのRuby入門』Chapter4

[⬅️　Home](https://github.com/naoki-k/Ruby-Cherry-Book/wiki/)

## 目次
- [配列](#配列)
- [ブロック](#ブロック)
- [each文](#each文)
- [map文](#map文)
- [select文](#select文)
- [reject文](#reject文)
- [find文](#find文)
- [inject文](#inject文)
- [ブロックの簡略化](#ブロックの簡略化)
### Range
- [Rangeの宣言](#Rangeの宣言)
- [Rangeの用法](#Rangeの用法)
### Arrayを詳しく
- [要素の取得](#要素の取得)
- [要素の追加](#要素の追加)
- [要素の削除](#要素の削除)
- [集合の結合](#集合の結合)
- [集合の演算](#集合の演算)
- [Setクラス](#Setクラス)
- [多重代入](#多重代入)
- [配列要素](#配列要素)
### blockを詳しく
- [インデックスの取得](#インデックスの取得)
- [複数のブロック引数](#複数のブロック引数)
- [ブロックローカル変数](#ブロックローカル変数)
### 繰り返しを詳しく
- [times](#times)
- [upto(downto)](#upto0downto)
- [step](#step)
- [while(until)](#while0until)
- [for](#for)
- [loop](#loop)
- [break,next,redo](#break0next0redo)
- [throw,catch](#throw0catch)
---
---

## ◇配列
> 宣言
```ruby
array = []
```
> 末尾に値を追加
```ruby
array << 値
```
> 大きさを取得
```ruby
array.size
array.length
```
> 要素を削除
```ruby
array.delete_at(index)
```
<a href="#start-of-content">⬆️</a>

## ◇ブロック
```ruby
オブジェクト.メソッド do |ブロック引数|
   処理
end
```
```ruby
オブジェクト.メソッド { |ブロック引数| 処理 }
```
> ブロック引数は省略可
> ブロック内変数のスコープはブロック内
<a href="#start-of-content">⬆️</a>

## ◇each文
> 要素を一つずつ取り出す
```ruby
オブジェクト.each do |ブロック引数|
   処理
end
```
<a href="#start-of-content">⬆️</a>

## ◇map文
> 評価した結果を配列で返す
```ruby
オブジェクト.each do |ブロック引数|
   処理
end
```
> エイリアスメソッドはcllect
<a href="#start-of-content">⬆️</a>

## ◇select文
> 評価が真の要素を配列で返す
```ruby
オブジェクト.select do |ブロック引数|
   処理
end
```
> エイリアスメソッドはfind_all
<a href="#start-of-content">⬆️</a>

## ◇reject文
> 評価が偽の要素を配列で返す
```ruby
オブジェクト.reject do |ブロック引数|
   処理
end
```
<a href="#start-of-content">⬆️</a>

## ◇find文
> 評価が真の最初の要素を返す
```ruby
オブジェクト.find do |ブロック引数|
   処理
end
```
> エイリアスメソッドはdetect
<a href="#start-of-content">⬆️</a>

## ◇inject文
> たたみ込み(平行移動の)演算をした結果を返す
```ruby
オブジェクト.inject(たたみ込み変数の初期値) do |たたみ込み変数, ブロック引数|
   処理
end
```
> エイリアスメソッドはreduce
<a href="#start-of-content">⬆️</a>

## ◇ブロックの簡略化
> 簡略化には条件あり
```ruby
オブジェクト.メソッド(&:処理メソッド)
```
> 条件1 ブロック引数が1個だけ  
> 条件2 処理メソッドに引数がない  
> 条件3 処理メソッドを一つ呼びだす以外の処理がない
<a href="#start-of-content">⬆️</a>

## ◇Rangeの宣言
> Rangeオブジェクトの作成
```ruby
最初の値..最後の値 (最後の値を含む)
最初の値...最後の値 (最後の値を含まない)
```
<a href="#start-of-content">⬆️</a>

## ◇Rangeの用法
> 配列の要素を抜き出す
```ruby
array[range] # => [indexがrangeの範囲の要素]
```

> 範囲の条件演算
```ruby
range.include?(x) # => xがrangeの範囲内ならtrue
```

> case文
```ruby
case オブジェクト
when range1
when range2
else
end
```

> 配列の作成
```ruby
(1..5).to_a
```
```ruby
# スプラット展開
[*1..5]
```

> 繰り返し処理
```ruby
(1..5).each { |ブロック引数| 処理 }
```
> stepメソッドで間隔を変更
```ruby
(1..5).step(2) { |ブロック引数| 処理 }
```
<a href="#start-of-content">⬆️</a>

## ◇要素の取得
> 要素を範囲で抜き出し  
> 値を与えると抜き出し範囲を一つの値に変更できる
```ruby
array[index,取得する長さ]
```
> 負の添え字
```ruby
array[-1] # => 最後の要素を取得
array[-2] # => 最後から二番目の取得
```
> last
```ruby
array.last # => 最後の要素を取得
array.last(2) # => 最後から二番目の取得
```
> first
```ruby
array.first # => 最初の要素を取得
array.first(2) # => 最初から二番目の取得
```
<a href="#start-of-content">⬆️</a>

## ◇要素の追加
```ruby
array << 値
array.push(値1,値2..)
```
<a href="#start-of-content">⬆️</a>

## ◇要素の削除
> 値が値１の要素を削除
```ruby
array.delete(値1)
```
<a href="#start-of-content">⬆️</a>

## ◇集合の結合
> 引数の配列を取り込む

> 破壊的なメソッド
```ruby
array1.concat(array2)
```
> 二つの配列を結合した新しい配列を作成
```ruby
array1 + array2
```
<a href="#start-of-content">⬆️</a>

## ◇集合の演算
> 和集合
```ruby
array1 | array2
```
> 差集合
```ruby
array1 - array2
```
> 積集合
```ruby
array1 & array2
```
<a href="#start-of-content">⬆️</a>

## ◇Setクラス
> 配列演算に特化したクラス
```ruby
require 'set'
set = Set.new([値1,値2...])
```
<a href="#start-of-content">⬆️</a>

## ◇多重代入
```ruby
a, b = 1,2,3
b # => 2
```
```ruby
a, *b = 1,2,3
b # => [2,3]
```
<a href="#start-of-content">⬆️</a>

## ◇配列要素
> splat展開
```ruby
array1 = [1]
array2 = [2,3]

array1.push(array2) # => [1,[2,3]]
array1.push(*array2) # => [1,2,3]
```
<a href="#start-of-content">⬆️</a>

## ◇インデックスの取得

```ruby
オブジェクト.メソッド.with_index { |ブロック引数, index| }
```
<a href="#start-of-content">⬆️</a>

## ◇複数のブロック引数
> 配列を要素とするコレクションを使う

```ruby
correction = [
[arg1, arg2],
[arg1, arg2],
[arg1, arg2],
]

correction.メソッド { |arg1, arg2| }

```
<a href="#start-of-content">⬆️</a>

## ◇ブロックローカル変数
> ブロック内のローカル変数を作成

```ruby
correction.メソッド { |arg; val| }
```
<a href="#start-of-content">⬆️</a>

## ◇times
> n回の繰り返し

```ruby
n.times { |n| }
```
<a href="#start-of-content">⬆️</a>

## ◇upto0downto
> nからmまで　(n<m)

```ruby
n.upto(m) { |n| }
```

> mからnまで　(n<m)

```ruby
m.downto(n) { |m| }
```
<a href="#start-of-content">⬆️</a>

## ◇step
> step刻みで増減

```ruby
n.step(m,step) { |n| }

```
<a href="#start-of-content">⬆️</a>

## ◇while0until

```ruby
while 条件式 (真であれば実行)
  処理
end
```
```ruby
until 条件式 (偽であれば実行)
  処理
end
```
<a href="#start-of-content">⬆️</a>

## ◇for

```ruby
for 変数 in 配列やハッシュ
  処理
end
```
<a href="#start-of-content">⬆️</a>

## ◇loop
> breakで抜け出す

```ruby
loop do
  処理
end 
```
<a href="#start-of-content">⬆️</a>

## ◇break0next0redo
> break 繰り返し文の外に抜ける  
> next 今回の繰り返し処理をスキップ  
> redo 今回の繰り返し処理をやり直し  

<a href="#start-of-content">⬆️</a>

## ◇throw0catch
> 複数の繰り返し文の外に抜け出す  
> 同じタグのthrowでcatch文の外に出る

```ruby
catch タグ do
  繰り返し処理など
  throw タグ
end
```
<a href="#start-of-content">⬆️</a>
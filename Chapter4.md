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
```ruby
# stepメソッドで間隔を変更
(1..5).step(2) { |ブロック引数| 処理 }
```
<a href="#start-of-content">⬆️</a>
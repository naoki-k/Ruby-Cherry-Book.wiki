# 備忘録 『プロを目指す人のためのRuby入門』Chapter4

[⬅️　Home](https://github.com/naoki-k/Ruby-Cherry-Book/wiki/)

## 目次
- [配列](#配列)
- [ブロック](#ブロック)
- [each文](#each文)
- [map文](#map文)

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
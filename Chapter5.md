# 備忘録 『プロを目指す人のためのRuby入門』Chapter5

[⬅️　Home](https://github.com/naoki-k/Ruby-Cherry-Book/wiki/)

## 目次
- [ハッシュ](#ハッシュ)
- [シンボル](#シンボル)
- [メソッドのキーワード引数](#メソッドのキーワード引数)
- [keys,values](#keys0values)
- [has_key?(key?,include?,member?)](#key)
- [ハッシュの展開](#ハッシュの展開)
- [任意のキーワードを引数にする](#任意のキーワードを引数にする)
- [配列⇄ハッシュ](#配列toハッシュ)
- [ハッシュの初期値](#ハッシュの初期値)
- [見つからなかったキーを自動的に追加する](#見つからなかったキーを自動的に追加する)
- [文字列⇄シンボル](#文字列toシンボル)

---
---

## ◇ハッシュ
> ハッシュの宣言
```ruby
{}
```

> キーと値を作る
```ruby
{ キー1 => 値1, キー2 => 値2, キー3 => 値3 }
```

```ruby
{ :シンボル1 => 値1, :シンボル2 => 値2, :シンボル3 => 値3 }
```

```ruby
{ シンボル1: 値1, シンボル2: 値2, シンボル3: 値3 }
```
<a href="#start-of-content">⬆️</a>

## ◇シンボル
> 同じシンボルは同じオブジェクト

> 処理速度が速い
> イミュータブル

```ruby
:シンボル名
```
<a href="#start-of-content">⬆️</a>

## ◇メソッドのキーワード引数
> 引き数が何を表すかを付け加える  
> 引き数はシンボルと値のハッシュでも渡せる  

```ruby
def メソッド名(キーワード: デフォルト値)
  処理
end
```
<a href="#start-of-content">⬆️</a>

## ◇keys0values
> キーや値を配列で返す

```ruby
hash.keys
hash.values
```
<a href="#start-of-content">⬆️</a>

## ◇key
> has_key? エイリアスメソッド key?,include?,member?  
> 指定されたキーが存在するかを返す

```ruby
hash.has_key?(キー)
```
<a href="#start-of-content">⬆️</a>

## ◇ハッシュの展開

```ruby
{ key => value, ..., **hash }
```
<a href="#start-of-content">⬆️</a>

## ◇任意のキーワードを引数にする
> 指定されていないキーワード引数をハッシュで受け取る  

```ruby
def メソッド名(引数1, **other)
  処理
end

メソッド名(引数1, キーワード1: 値1, キーワード2: 値2)
```
<a href="#start-of-content">⬆️</a>

## ◇配列toハッシュ
> 配列→ハッシュ

```ruby
hash.to_a # => [[key1,value1],[key2,value2],[key3,value3]]
```

> ハッシュ→配列

```ruby
array = [[key1,value1],[key2,value2],[key3,value3]]
array.to_h
```
<a href="#start-of-content">⬆️</a>

## ◇ハッシュの初期値
> 存在しないキーに返す値を設定する

```ruby
hasy = Hash.new(初期値)
```
<a href="#start-of-content">⬆️</a>

## ◇見つからなかったキーを自動的に追加する
> 新規のキーを初期値と共に格納する

```ruby
hash = Hash.new { |hash, key| hash[key] = 初期値 }
```
<a href="#start-of-content">⬆️</a>

## ◇文字列toシンボル

```ruby
string.to_sym
symbol.to_s
```
<a href="#start-of-content">⬆️</a>
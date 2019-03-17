# 備忘録 『プロを目指す人のためのRuby入門』Chapter5

[⬅️　Home](https://github.com/naoki-k/Ruby-Cherry-Book/wiki/)

## 目次
- [ハッシュ](#ハッシュ)
- [シンボル](#シンボル)
- [メソッドのキーワード引数](#メソッドのキーワード引数)
- [keys,values](#keys0values)
- [has_key?(key?,include?,member?)](#has_key?)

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

## ◇has_key?
> エイリアスメソッド key?,include?,member?
> 指定されたキーが存在するかを返す

```ruby
hash.has_key?(キー)
```
<a href="#start-of-content">⬆️</a>
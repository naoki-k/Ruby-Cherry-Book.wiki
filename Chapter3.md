# 備忘録 『プロを目指す人のためのRuby入門』Chapter3

## 目次
### Minitest
- [assert_equal](#assert_equal)

- [メソッドの定義](#メソッドの定義)
- [unless文](#unless文)
- [case文](#case文)
- [三項演算子](#三項演算子)
- [ライブラリの読み込み](#ライブラリの読み込み)

---
---

## assert_equal
```ruby
assert_equal 期待する結果，テスト対象となる値や式
```
<a href="#start-of-content">⬆️</a>

## メソッドの定義
```ruby
def メソッド名(引数1,引数2)
   # 処理
end
```
```ruby
def メソッド名(引数1=デフォルト値)
   # 処理
end
```
最後に評価された式がメソッドの戻り値になる

returnも使える

<a href="#start-of-content">⬆️</a>

## unless文
```ruby
unless 条件
   # 条件が偽の場合
else
   # 条件が真の場合
end
```

<a href="#start-of-content">⬆️</a>

## case文
```ruby
case 対象のオブジェクトや式
when 値1
   # 値1の場合
when 値2
   # 値2の場合
else
   # どれにも一致しない場合
end
```

<a href="#start-of-content">⬆️</a>

## 三項演算子
```ruby
式 ? 真だった場合の処理 : 偽だった場合の処理
```

<a href="#start-of-content">⬆️</a>

## ライブラリの読み込み
```ruby
require ライブラリ名
```

<a href="#start-of-content">⬆️</a>
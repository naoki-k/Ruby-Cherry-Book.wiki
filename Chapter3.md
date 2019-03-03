# 備忘録 『プロを目指す人のためのRuby入門』Chapter3

## 目次
### Minitest
- [autorunのインポート](#autorunのインポート)
- [テストクラス・メソッドの定義](#テストクラス・メソッドの定義)
- [検証用メソッド](#検証用メソッド)

- [メソッドの定義](#メソッドの定義)
- [unless文](#unless文)
- [case文](#case文)
- [三項演算子](#三項演算子)
- [ライブラリの読み込み](#ライブラリの読み込み)

---
---

## autorunのインポート
```ruby
require 'minitest/autorun'
```
<a href="#start-of-content">⬆️</a>

## テストクラス・メソッドの定義
```ruby
class テストクラス名 < Minitest::Test
   def テストメソッド名
      テストコード
   end
end
```
<a href="#start-of-content">⬆️</a>

## 検証用メソッド
> 結果が想定と一致しているか調べる
```ruby
assert_equal 期待する結果，テスト対象となる値や式
```
> 結果が真であるか調べる
```ruby
assert　テスト対象となる値や式
```
> 結果が偽であるか調べる
```ruby
refute テスト対象となる値や式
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
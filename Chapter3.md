# 備忘録 『プロを目指す人のためのRuby入門』Chapter3

[⬅️　Home](https://github.com/naoki-k/Ruby-Cherry-Book/wiki/)

## 目次
- [ファイルの読み込み](#ファイルの読み込み)
- [相対パスと絶対パス](#相対パスと絶対パス)
#### Minitest
- [autorunのインポート](#autorunのインポート)
- [テストクラスとテストメソッドの定義](#テストクラスとテストメソッドの定義)
- [検証用メソッド](#検証用メソッド)
- [セットアップメソッド](#setup)

---
---

## ◇ファイルの読み込み
> 同じディレクトリか絶対パスで読み込み
```ruby
require ''
```
> 相対パスで読み込み
```ruby
require_relative ''
```
<a href="#start-of-content">⬆️</a>

## ◇相対パスと絶対パス
> [これだけは覚えておきたい！絶対パスと相対パスの違いとは【初心者向け】](https://techacademy.jp/magazine/5801)

<a href="#start-of-content">⬆️</a>

## ◇autorunのインポート
```ruby
require 'minitest/autorun'
```
<a href="#start-of-content">⬆️</a>

## ◇テストクラスとテストメソッドの定義
```ruby
class テストクラス名 < Minitest::Test
   def テストメソッド名
      テストコード
   end
end
```
<a href="#start-of-content">⬆️</a>

## ◇検証用メソッド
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

## ◇setup
> テストメソッドが呼ばれる前にこのメソッドが毎回呼ばれる
```ruby
def setup
  処理
end
```
<a href="#start-of-content">⬆️</a>

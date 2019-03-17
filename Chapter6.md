# 備忘録 『プロを目指す人のためのRuby入門』Chapter6

[⬅️　Home](https://github.com/naoki-k/Ruby-Cherry-Book/wiki/)

## 目次
- [正規表現の比較](#正規表現の比較)
- [キャプチャ](#キャプチャ)
- [名前付きキャプチャ](#名前付きキャプチャ)
- [キャプチャ→ローカル変数](#キャプチャtoローカル変数)
- [scan](#scan)
- [[],slice,slice!](#slice)
- [split](#split)
- [gsub,gsub!](#gsub)
- [正規表現のオプション](#正規表現のオプション)

---
---

## ◇正規表現の比較
> '=~' マッチした開始位置或いはnilを返す   
> 開始位置の返り値は真，nilは偽を表し，if文にも使える     
```ruby
string =~ regexp
```

> '!~' true,falseを返す
```ruby
string !~ regexp
```
<a href="#start-of-content">⬆️</a>

## ◇キャプチャ
> 括弧で囲むとキャプチャできる

```ruby
# 一例
text = '2000年2月22日'
capture = text.match(/(\d+)年(\d+)月(\d+)日/)
# => #<MatchData "2000年2月22日" 1:"2000" 2:"2" 3:"22">
```
capture[1] # => "2"
<a href="#start-of-content">⬆️</a>

## ◇名前付きキャプチャ
> '?<name>'でキャプチャに名前を付けられる

```ruby
# 一例
text = '2000年2月22日'
capture = text.match(/(?<year>\d+)年(?<month>\d+)月(?<day>\d+)日/)
capture[year] # => "2000"
```
<a href="#start-of-content">⬆️</a>

## ◇キャプチャtoローカル変数
> キャプチャの名前のローカル変数が作成される

```ruby
# 一例
text = '2000年2月22日'
/(?<year>\d+)年(?<month>\d+)月(?<day>\d+)日/ =~ text
year # => 2000
```
<a href="#start-of-content">⬆️</a>

## ◇scan
> マッチした部分を配列に入れて返す

```ruby
文字列.scan(正規表現)
```
<a href="#start-of-content">⬆️</a>

## ◇slice
> [] \(エイリアスメソッドはslice,slice!)
> 最初にマッチした部分を抜き出す

```ruby
文字列.slice(正規表現)
```
<a href="#start-of-content">⬆️</a>

## ◇split
> 指定文字で文字列を分割する

```ruby
文字列.split('区切り文字')
```
<a href="#start-of-content">⬆️</a>

## ◇gsub
> 指定文字で置き換える

```ruby
文字列. gsub(正規表現, 置き換え文字)
```
<a href="#start-of-content">⬆️</a>

## ◇正規表現のオプション
> 正規表現にオプションをつける

```ruby
/ ...... /オプション文字
```

> i: アルファベットの大文字と小文字を区別しない  
> m: 任意文字の'.'が改行を含む
> x: 空白文字を無視．コメント記法を許可  

<a href="#start-of-content">⬆️</a>
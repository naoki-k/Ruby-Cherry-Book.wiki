# 備忘録 『プロを目指す人のためのRuby入門』Chapter2

## 目次
- [If文](#If文)
- [メソッドの定義](#メソッドの定義)
- [unless文](#unless文)

---
---

## If文
```ruby
if 条件A then
   # 条件Aが真だった場合の処理
elsif 条件B then
   # 条件Bが真だった場合の処理
end
```


## メソッドの定義
```ruby
def メソッド名(引数1,引数2)
   # 処理
end
```
最後に評価された式がメソッドの戻り値になる

returnも使える


## unless文
```ruby
unless 条件
   # 条件が偽の場合
else
   # 条件が真の場合
end
```
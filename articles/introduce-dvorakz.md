---
title: 機能豊富で直感的に設定できるキーボードリマッパー DvorakZ を作った
type: tech
emoji: ⌨️
topics: ["go", "keyboard"]
published: true
---

https://github.com/zakuro9715/DvorakZ

実装は Go 言語。

## 概要

### アピールポイント

- キーボードリマッパーとして十分な便利機能
    - 単純リマップ
    - レイヤー機能
    - 修飾キー付きでのリマップ
    - タスクトレイ
- 直感的で書きやすい設定ファイル
    - `C-a` などのキーコンビネーションも書ける
    - TOML と独自形式（`.dvk`）
- シミュレーター
    - GUI / TUI / Web でシミュレーターを提供
    - [Web シミュレーター](https://zakuro9715.github.io/DvorakZ/simulator.html)

[![Simulator](https://i.gyazo.com/bfd1272e90c4c80cbf753218a82beb54.png)](https://zakuro9715.github.io/DvorakZ/simulator.html)

### 動作環境

- 現在のところ Windows のみ
- macOS や Linux は実機がなく未対応（PR 歓迎）

### インストール

[リリースページ](https://github.com/zakuro9715/DvorakZ/releases/) からバイナリの入った zip をダウンロード。

## 自作を決めるまで

### きっかけ

DvorakJ というソフトウェアを長年使用していたが、公開が停止してしまっている。手元にあるバイナリが失われた場合に再入手できなくなる可能性がある。
一応動いてはいるものの、たまに不安定になったり不便を感じることもあって、なんとかしたいなあと思っていた。

また DvorakJ の設定をうまく理解しておらず、手を入れることができない状態だった。

そんな折、AI の進化により、キーボードリマッパーを自作することが現実的に可能になっていた。世間では自作 IME が流行っていることもあり、キーボードリマッパーでも作ってみるかという気持ちになった。

### 検討した選択肢

https://zenn.dev/zakuro9715/scraps/0df9c017207f47

[Kanata](https://github.com/jtroo/kanata) と [KMonad](https://github.com/kmonad/kmonad) を検討したが、どちらもうまく動作しなかった。

また、機能は豊富であるものの、設定ファイルがわかりづらい。設計思想はわかるが、もっと直感的に書きたい。

## 機能

代表的な機能を紹介。詳細な説明は [ドキュメント](https://zakuro9715.github.io/DvorakZ/dev/docs/config.html) を参照。

TOML または `dvk` 形式で記述する。[リファレンス](https://zakuro9715.github.io/DvorakZ/dev/docs/dvk-reference.html) を参照。

推奨は `dvk` 形式。独自形式だが難しくはないはず。TOML はやや無理のある書き方を強いる面がある。

### 省略

前提として、すべての設定は省略可能。必要なものだけ設定すればよい。

### Global and Layer

リマップ設定は二段階に分かれており、Global でレイヤー非依存の設定を、レイヤーではそのレイヤーの設定を行う。

レイヤーと Global は同じ設定ができ、Global の後にレイヤーの処理が行われる。直感的には、Global は必ず処理されるレイヤーとも考えられる。

### def

`src` でソースを定義し、`def` で対応するリマップを定義する。

```
default: dvorak

src {
  grv 1 2 3 4 5 6 7 8 9 0 - = bspc
  tab q w e r t y u i o p [ ] \
  caps a s d f g h j k l ; ' ret
  lsft z x c v b n m , . / rsft
  lctl lmet lalt spc ralt rmet rctl
}

dvorak {
  def {
    _ _ _ _ _ _ _ _ _ _ _ [ ] _
    _ ' , . p y f g c r l / = _
    _ a o e u i d h t n s - _
    _ ; q j k x b m w v z _
    _ _ _ _ _ _ _
  }
}
```

`default` で起動時のレイアウトを指定する。なお、このようにレイヤーが1つしかない場合、`default` は省略可能。

よく考えるとわかるが、1つしかレイヤーがない場合は Global で足りる。名前をつけたいかという好みの問題。

### Remaps

レイアウトによるリマップとは別に、より直接的なリマップを定義することもできる。

Remaps では、修飾キー付きのリマップも定義できる。source にも destination にも使用できる。

Remaps のみを定義する場合、`src` と `def` は省略できる。

```
main {
  remaps {
    caps: ctrl
    C-m: C-S-m
  }
}
```

### キー名

たいていのキー名は使用できる（[完全なリスト](https://github.com/zakuro9715/DvorakZ/blob/main/keys/key_names.go)）。


### Actions

アクションを定義し、`@action` で呼び出すことができる。Pre-defined なアクションを組み合わせて定義することになる。

Global で定義したアクションは、すべてのレイヤーで使用できる。

また、アクションはインラインでも書ける。短いものならわざわざ定義する必要はない。

下記サンプルでは、`C-0` を押すとレイヤーに関係なく `default` レイヤーに切り替わる。
`C-1` を押すと、`abc` にいるときは `xyz` に、`xyz` にいるときは `abc` に切り替わる。

```
src { 0 1 2 }
global {
  actions {
    reset: layer-switch default
  }
  remaps {
    C-0: @reset
  }
}
default {}
abc {
  def { a b c }
  remaps {
    C-1: layer-switch xyz
  }
}
xyz {
  def { x y z }
  remaps {
    C-1: layer-switch abc
  }
}
```

#### layer-switch / layer-toggle

レイヤーの切り替えは、`layer-switch` で行う。`layer-toggle` は、押している間だけ切り替える。

#### Multi

Multi は複数のアクションを順番に実行する。`(step1, step2)` か `{ ... }` ブロックで記述する。

```
global {
  actions {
    ab: (a, b)
    cd: (c, d)
    abcd: (@ab, @cd)
  }
}
```

`layer-toggle` と passthrough（`_`）を組み合わせると、元のキー（この例では `ctrl`）の動作を維持したまま、押している間だけ特定のレイヤーに切り替えられる。

```
default: abc
src { 0 1 2 }
abc {
  def { a b c }
  remaps {
    ctrl: @xyz-while-held
  }
  actions {
    xyz-while-held: (layer-toggle xyz, _)
  }
}
xyz {
  def { x y z }
}
```

#### Multi-tap / Tap-dance

連続入力に対してアクションを割り当てる。Multi-tap は連続入力でアクションを呼び出す。Tap-dance は1つずつアクションを呼び出す。

次のサンプルの場合、`a a a` と短く入力すると `3` が出力され、`1 2 3` と入力すると `x y z` が出力される。

```
layer {
  taps {
    a a a: 3
  }
  tap-dance {
    1 2 3: x y z
  }
}
```

## その他

### どうして DvorakZ なんていうわかりづらい名前をつけたのか

Dvorak 配列はもはや一切関係ないのに DvorakZ というわかりづらい（ある意味不利な）名前をつけたのは、ひとえに DvorakJ へのリスペクトである。他に良い名前もなかったし、お世話になったので。
キーボードリマッパーと無関係な名前にするよりは、キーボード配列を連想させる名前の方が良いだろうという判断もある。

### Kanata と比べて

Kanata は確かに高機能ではあるが、設定ファイルは直感的になるようにしたつもり。
設定ファイルが直感的に読み書きできるのは大事。

### まだできていないこと

キーボードのリマップは概ね完成しているが、機能は増やそうと思えばいくらでも増やせる。

macOS や Linux への対応もしたい。ただ自分で使っていないので、実装するのがなかなか難しい。AI にやらせても、動作確認ができないのでさすがに取り込めない。

シミュレーターは全体的にまだ怪しい。挙動がランタイムと一致していることを保証したい。

## 最後に

もともと自分用に作っているものだが、それなりに頑張って実装しているので、せっかくなら紹介くらいはしておこうと思い、記事にしてみた。

直感的に設定できて、機能もそれなりに十分なキーボードリマッパーになっているはず。

macOS や Linux のサポートがしたい。AI に作らせた PR でも歓迎します。

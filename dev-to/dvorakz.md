---
title: "DvorakZ: A Feature-Rich Keyboard Remapper with Intuitive Configuration"
published: false
description: "A feature-rich, easy-to-configure keyboard remapper in Go supporting layers, modifier remaps, and multi-tap/tap-dance."
tags: go, keyboard, windows, opensource
---

*This is an English translation of the [original Japanese article on Zenn](https://zenn.dev/zakuro9715/articles/introduce-dvorakz).*

{% github zakuro9715/DvorakZ %}

Written in Go.

## Overview

### Highlights

- Solid set of convenient remapper features
  - Simple remapping
  - Layers
  - Remapping with modifiers
  - System tray
- Intuitive, easy-to-write configuration file
  - Supports key combinations like `C-a`
  - Supports TOML and a custom format (`.dvk`)
- Simulators
  - Available as GUI, TUI, and Web simulators
  - [Web Simulator](https://zakuro9715.github.io/DvorakZ/simulator.html)

[![Simulator](https://i.gyazo.com/bfd1272e90c4c80cbf753218a82beb54.png)](https://zakuro9715.github.io/DvorakZ/simulator.html)

### Supported Platforms

- Windows only for now
- macOS and Linux are not yet supported because I don't have the hardware (PRs welcome)

## Why I Built It

### Motivation

I used a Japanese keyboard remapper called DvorakJ for many years, but it is no longer distributed, meaning if I ever lose my local binary, I won't be able to get it again. While it mostly worked, it occasionally became unstable or felt inconvenient, and I wanted to do something about it.

I also didn't really understand DvorakJ's configuration format, so I couldn't customize it myself.

Around the same time, advances in AI made building my own keyboard remapper realistic. With custom IMEs trending recently as well, I figured I might as well try building a keyboard remapper.

### Alternatives Considered

I looked into [Kanata](https://github.com/jtroo/kanata) and [KMonad](https://github.com/kmonad/kmonad), but neither worked properly for me.

Also, while they are rich in features, their configuration files felt hard to follow. I understand their design philosophy, but I wanted something more intuitive to write.

## Features

Here is an overview of the main features. For full details, see the [documentation](https://zakuro9715.github.io/DvorakZ/dev/docs/config.html).

Configurations can be written in TOML or the `dvk` format. See the [reference](https://zakuro9715.github.io/DvorakZ/dev/docs/dvk-reference.html).

The `dvk` format is recommended. It is a custom format, though it shouldn't be hard to learn. TOML tends to force somewhat awkward syntax.

### Optional Everything

As a general rule, every setting is optional. You only need to configure what you actually use.

### Global and Layer

Remap configuration is split into two stages: Global for layer-independent settings, and layers for layer-specific settings.

Layers and Global support the same settings, and layer processing runs after Global. Intuitively, you can think of Global as a layer that always runs.

### def

Define source keys in `src` and the corresponding remapped layout in `def`.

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

Specify the startup layout with `default`. When there is only one layer like this, `default` can be omitted.

Come to think of it, if you only have one layer, Global alone is enough—it's just a matter of whether you want to give it a name.

### Remaps

Separately from layout-based remapping, you can also define more direct remaps.

In `remaps`, you can also define remaps with modifier keys, for both the source and destination.

If you only define `remaps`, you can omit `src` and `def`.

```
main {
  remaps {
    caps: ctrl
    C-m: C-S-m
  }
}
```

### Key Names

Most standard key names are supported (see the [full list](https://github.com/zakuro9715/DvorakZ/blob/main/keys/key_names.go)).

### Actions

You can define actions and invoke them with `@action`. Actions are defined by combining pre-defined actions.

Actions defined in Global are available across all layers.

You can also write actions inline, so there is no need to define named actions for short ones.

In the example below, pressing `C-0` switches to the `default` layer regardless of the current layer. Pressing `C-1` switches to `xyz` when on `abc`, and to `abc` when on `xyz`.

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

Use `layer-switch` to switch layers. `layer-toggle` switches layers only while the key is held down.

#### Multi

Multi executes multiple actions in sequence. Write it as `(step1, step2)` or as a `{ ... }` block.

```
global {
  actions {
    ab: (a, b)
    cd: (c, d)
    abcd: (@ab, @cd)
  }
}
```

Combining `layer-toggle` with passthrough (`_`) lets you switch to a specific layer while holding a key (in this example, `ctrl`) while keeping the original key's behavior intact.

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

Assign actions to consecutive key presses. Multi-tap triggers an action after a sequence of taps, while Tap-dance triggers actions one by one.

In the example below, pressing `a a a` in quick succession outputs `3`, and pressing `1 2 3` outputs `x y z`.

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

## Miscellaneous

### Why the Confusing Name "DvorakZ"?

Even though it no longer has anything to do with the Dvorak layout, I chose the somewhat confusing (and arguably disadvantageous) name DvorakZ purely out of respect for DvorakJ. I couldn't come up with a better name, and DvorakJ helped me out for a long time. I also figured a name associated with keyboard layouts is better than something completely unrelated to keyboard remappers.

### Compared to Kanata

Kanata is undeniably feature-rich, but I tried to make the configuration file intuitive here. Being able to read and write config files intuitively matters.

### What's Not Done Yet

Core keyboard remapping is mostly finished, though there is no end to the features that could still be added.

I would also like to support macOS and Linux. Since I don't use them myself, implementing support is tough—even if I had an AI write the code, I couldn't merge it without being able to verify it works.

The simulators are still rough around the edges. I want to guarantee that their behavior matches the runtime.

## Closing

I originally started building this for myself, but since I've put a fair amount of effort into it, I thought it was worth writing a short introduction.

It should already be a fairly capable keyboard remapper with intuitive configuration.

I'd love to add macOS and Linux support—PRs are welcome, even AI-generated ones.

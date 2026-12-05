---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
draft: true
description: ""
tags: []
toolchain:
  compilers: ["GCC 13.3", "Clang 18.1"]
  flags: "-O2"
  target: "x86-64 Linux"
---

{{< toolchain >}}

<!-- Hook: the claim most readers believe, in one or two sentences. -->

## The code

```cpp
```

{{< godbolt "https://godbolt.org/z/REPLACE_ME" >}}

## What the compiler emits

```nasm
```

## Why

## Where it breaks down

## Takeaway

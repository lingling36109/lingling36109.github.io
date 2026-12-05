---
title: "Inlining Isn't About Call Overhead"
date: 2026-12-05
draft: true
description: "Students are told to avoid functions for speed. The call itself is cheap. What matters is what the optimizer can see."
tags: ["inlining", "optimization", "gcc", "clang"]
toolchain:
  compilers: ["GCC 13.3", "Clang 18.1"]
  flags: "-O2"
  target: "x86-64 Linux"
---

{{< toolchain >}}

<!-- DRAFT OUTLINE. Every snippet below was compiled with the toolchain above. Replace the notes with your own prose. -->

## The myth

<!-- "Avoid functions, they have overhead." Where students hear it. What's true about it:
     a call/ret plus argument setup costs a few cycles and is well predicted.
     Thesis: function calls aren't slow. Hiding code from the optimizer is. -->

## Example 1: a branch that disappears

```cpp
static int transform(int x, bool clamp) {
    if (clamp) return x < 0 ? 0 : x;
    return x * 2;
}
int f(int x) { return transform(x, true); }
```

{{< godbolt "https://godbolt.org/z/REPLACE_ME" >}}

```nasm
f:
    xor    eax, eax
    test   edi, edi
    cmovns eax, edi      ; Clang emits cmovg: same result
    ret
```

<!-- Walk through it: after inlining, clamp is the constant `true`. Constant propagation folds `if (clamp)`,
     dead-code elimination deletes the `x * 2` path, and what's left, x < 0 ? 0 : x, becomes a cmov. No call, no branch. -->

## The gotcha: `noinline` doesn't give you a clean baseline

```cpp
__attribute__((noinline))
static int transform_ni(int x, bool clamp) { /* same body */ }
int g(int x) { return transform_ni(x, true); }
```

<!-- Expectation: a real call, and a real branch on `clamp` inside the callee. Reality: -->

GCC clones the function with `clamp` hardwired to `true`:

```nasm
transform_ni.constprop.0:
    xor    eax, eax
    test   edi, edi
    cmovns eax, edi
    ret
g:
    jmp    transform_ni.constprop.0
```

<!-- Clang has no clone, but because the static function has exactly one caller, it specializes the body in place.
     Same result. This is interprocedural constant propagation (GCC: IPA-CP; LLVM: IPSCCP), a separate pass from inlining. -->

With GCC's `__attribute__((noipa))` the baseline is honest: the caller has to pass the flag, and the callee keeps both paths:

```nasm
transform_ni:
    xor    eax, eax
    test   edi, edi
    cmovns eax, edi
    add    edi, edi
    test   sil, sil      ; the clamp check survives
    cmove  eax, edi
    ret
g:
    mov    esi, 1        ; caller materializes `true`
    jmp    transform_ni
```

<!-- Note: Clang 18 ignores `noipa` with a -Wunknown-attributes warning. For Clang, put the callee in another
     translation unit (and don't use LTO) to get a true baseline. Lesson: "I turned off inlining" is harder than it sounds. -->

## Example 2: inlining unlocks vectorization

```cpp
static float scale(float x, float k) { return x * k; }

void loop(float* __restrict out, const float* __restrict in, int n) {
    for (int i = 0; i < n; ++i) out[i] = scale(in[i], 2.0f);
}
```

{{< godbolt "https://godbolt.org/z/REPLACE_ME" >}}

Inlined, Clang processes 8 floats per iteration (and turns `* 2.0f` into `x + x`):

```nasm
.LBB0_4:
    movups xmm0, xmmword ptr [rsi + r8]
    movups xmm1, xmmword ptr [rsi + r8 + 16]
    addps  xmm0, xmm0
    addps  xmm1, xmm1
    movups xmmword ptr [rdi + r8], xmm0
    movups xmmword ptr [rdi + r8 + 16], xmm1
    add    r8, 32
    cmp    rdx, r8
    jne    .LBB0_4
    ; ...followed by a scalar loop for the leftover elements
```

Not inlined: one call per element, no vectorization, and the loop state has to move into callee-saved registers:

```nasm
loop_ni:
    push   r15
    push   r14
    push   r12
    push   rbx
    ; ...
.LBB1_2:
    movss  xmm0, dword ptr [rbx + 4*r12]
    call   scale_ni
    movss  dword ptr [r14 + 4*r12], xmm0
    inc    r12
    cmp    r15, r12
    jne    .LBB1_2
```

<!-- Point: the cost of the boundary isn't the call instruction. The vectorizer can't see through it,
     and the calling convention forces register saves around it.
     Aside: GCC 13 doesn't vectorize this loop at -O2 (its -O2 vectorizer cost model is very conservative), but does at -O3. -->

## When inlining can't happen

<!-- - Callee in another translation unit, no LTO
     - Virtual calls / function pointers (unless devirtualized)
     - Recursion
     - Callee too big for the cost model
     - -O0
     - Aside: `inline` is about the one-definition rule, not a command to inline. -->

## The cost side

<!-- Code size and i-cache pressure. Why compilers use heuristics/thresholds.
     Teaser for a later post: how LLVM decides whether to inline. -->

## Takeaway

<!-- Don't avoid functions. Write small, clear ones; keep hot ones visible (headers or LTO); read the assembly when it matters. -->

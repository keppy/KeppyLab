---
draft: false
date: 2026-12-23
description: A software-rendered 3D engine that runs the same world on a Game Boy Advance and in your browser. 77 KB ROM, no GPU, no floats. Walk around in it.
image: blog/images/blackbook-browser.png
categories:
    - demos
    - graphics
comments: true
---
# one 3d world, on a game boy advance and in your browser

[![a courtyard at dusk, rendered by the engine in the browser at 480x300](images/blackbook-browser.png)](https://black-book-demo.vercel.app)

this is a 3d engine built from low-level principles, in the spirit of michael abrash's [graphics programming black book](https://www.jagregory.com/abrash-black-book/). one codebase builds a game boy advance rom and a browser version. the whole rom is 77 KB.

**[walk around in it](https://black-book-demo.vercel.app)**. you need a keyboard.

<!-- more -->

## how to use it

- `WASD` to move, arrow keys to turn
- click the picture for mouse look, `esc` to let go
- press `H` to switch to handheld resolution, the same 120x160 the gba build draws

it's a tech demo: a start room, a corridor, stairs, a courtyard, a hall. no enemies, no sound, no game yet.

## what it is

a software renderer. no gpu, no game engine underneath, and no floating point at runtime, because the gba's 16.78 MHz arm chip has no floating point and no divide instruction either.

here is the same spot on the gba build, running in an emulator:

![the same courtyard rendered by the gba build](images/blackbook-gba.png)

rooms are convex and joined by portals. the renderer walks from the room you're in out through the openings, so walls and floors never need sorting and never get drawn over each other. abrash's first lesson is that design beats tuning, and this is that.

the part i like most is the inner loops. each one is a short list of operations shaped like arm instructions. this one draws a column of wall:

```
ldb      t, tex[v >> 26]    ; fetch a texel
add      v, v, dv           ; step down the texture
ldb      t, cmap[t]         ; light it
stb_inc  t, dst, stride     ; write the pixel, move down
```

the compiler reads that list three ways. for the gba it encodes arm machine code directly. for everything else it becomes ordinary optimized native code. and it adds up the cycles: if a loop goes over its budget, the build fails.

## what was measured

| check | result |
| --- | --- |
| gba frames vs native build | 300 of 300 camera poses, byte-identical |
| cost model vs the gba's timers | 12 cycles per pixel predicted, 12.65 measured |
| gba speed | about 33 fps on a walk through the map, 20 in the heaviest views |
| browser speed | about half a millisecond per frame on my mac |

![the octagon hall on the gba build](images/blackbook-gba-hall.png)

## the caveat

all the gba numbers come from the mGBA emulator. the rom has not been on real hardware yet.

the engine was built with claude code, starting from an empty folder.

<aside class="kl-thoughts" aria-labelledby="keppys-thoughts">
  <p class="kl-eyebrow" id="keppys-thoughts">keppy's thoughts</p>
  <blockquote>we are getting more power for less money more than ever now and I think the old tricks can pay off huge. it isn't clear what a moat will look like but it is clear that the understanding gap is widening and effort put in now is <em>not</em> wasted--quite the opposite I think. watching xqc rage prompt and comparing it with the small localized demos I see inspires me that a whole new era might be right around the corner.</blockquote>
</aside>

[try the demo](https://black-book-demo.vercel.app)

# vex (Blood)

Blood bindings for the [vex](https://github.com/peterhellberg/vex) fantasy console: 320x180 framebuffer, SWEETIE-16 palette (0..15), `env` Wasm imports matching `vex.h` / `vex.zig`.

## Use in a cart

This directory is a Blood package (`package.blood` declares `name: "vex"`). Put it in a workspace alongside your cart, or add it as a Git dependency (`blood pkg add github:owner/Blood@<tag> --allow-ffi`).

Cart `package.blood`:

```blood
Package {
    name: "mycart"
    deps: [Dep { name: "vex", allow_ffi: true }]
    ffi: Ffi {
        symbols: ["boot", "update"]
        common: Link { ld_flags: ["--allow-undefined"] }
    }
}
```

Cart source:

```blood
namespace mycart

@export("boot")
pub fn boot() needs { vex.Env } {
    vex.title(c"MY CART")
}

@export("update")
pub fn update() needs { vex.Env } {
    vex.cls(0)
    vex.text(c"HELLO", 4, 4, 12)
    if vex.down(vex.LEFT) { vex.rect(10, 10, 20, 20, 8) }
}
```

Build with `blood build mycart --emit cdylib --target wasm32-unknown -o cart.wasm` (needs `wasm-ld`, or `BLOOD_WASM_LD`), then run `vex cart.wasm`.

`text` and `title` take a NUL-terminated `std.ffi.CStr` (`c"..."` for static literals); `text_str` / `title_str` accept owned `str` via `std.mem.Arena`. vex's wasm3 interpreter does not support the sign-extension and bulk-memory opcodes Blood emits for arena-backed code, so prefer `c"..."` literals in carts.

## API

Constants: `WIDTH`, `HEIGHT`, `LEFT`..`X`, `MOUSE_LEFT`..`MOUSE_MIDDLE`, `TONE_CHANNELS`, `TONE_PULSE`/`TONE_NOISE`/`TONE_TRI`, `TONE_MODE0`..`TONE_MODE3`, `TONE_PAN_LEFT`/`TONE_PAN_RIGHT`, `TONE_NOTE_MODE`, `TONE_HOLD`, `TONE_RELEASE`, `TONE_PWM`, `TONE_FM`.

Drawing: `cls`, `pset`, `rect`, `rectb`, `circ`, `circb`, `line`, `tri`, `trib`, `blit`, `blitm`, `text`, `text_str`, `title`, `title_str`, `pal`, `palreset`.

Input: `btn`, `btnp`, `down`, `pressed`, `mx`, `my`, `mbtn`, `mdown`.

Audio: `tone`, `tone_slide`, `tone_duration`, `tone_pulse_width`, `tone_volume`, `tone_fm_params`, `tone_flags`, `Note`, `play`, `silence`.

Every function that calls the console declares `needs { vex.Env }`; pure packing helpers need nothing.

# Modding Unity IL2CPP Games on Apple Silicon

### What actually breaks, and two working routes through it

Most "how to install BepInEx" guides on the internet were written for Windows, x86, and Mono-era
Unity. On an M-series Mac with an IL2CPP build, nearly every step of those guides fails, and the
failures are silent — nothing crashes, nothing logs, the mod just does not load.

These are the four traps I hit, in the order I hit them, plus the approach that finally worked.

Scope: single-player games you own, running locally. Nothing here is about multiplayer, DRM, or
distributing modified binaries.

---

## Trap 1 — `arch -x86_64` silently strips `DYLD_*`

The standard advice for running older Intel-only games on Apple Silicon is:

```bash
arch -x86_64 ./Game
```

The standard advice for injecting a dylib is:

```bash
DYLD_INSERT_LIBRARIES=/path/to/mod.dylib ./Game
```

Combine them naively:

```bash
DYLD_INSERT_LIBRARIES=/path/to/mod.dylib arch -x86_64 ./Game
```

and the mod never loads. No error. The binary runs fine under Rosetta. It just acts as if you never
set the variable.

**Why:** `arch(1)` is itself a process. It re-execs the target, and `DYLD_*` variables are stripped
when crossing an exec boundary through a system binary — this is the same hardening that stops you
from setting `DYLD_INSERT_LIBRARIES` in your shell profile and hijacking every process you launch.

**Fixes, in order of preference:**

1. **Do not use `arch` at all.** Make the binary itself universal (or ship an x86_64 slice the loader
   picks), then `exec` it directly from a wrapper — environment survives.
2. Use `posix_spawn` with `POSIX_SPAWN_SETEXEC` and the `archpref` attribute. You control the
   preference without crossing an `arch` process.
3. Put the variable in a wrapper script that `exec`s the real binary (see Trap 2 for the signing
   consequence).

Everything downstream is easier if you never invoke `arch`.

---

## Trap 2 — Touch the bundle, break the signature

The moment you rename the real executable, drop in a wrapper script, or edit any file inside
`Game.app/Contents/`, the bundle's signature no longer matches. On Apple Silicon, the kernel refuses
to execute it — and macOS often reports this as a generic crash or "damaged" dialog rather than a
signature error.

**Re-sign after every change:**

```bash
codesign --force --deep -s - --entitlements entitlements.plist Game.app
```

Notes that cost me time:

- `--deep` is convenient but sloppy. For a nested bundle with embedded frameworks, sign inner items
  first, then the outer bundle. If you get `code object is not signed at all`, it is usually an
  inner framework that `--deep` skipped.
- You need the **original entitlements**. Dumping them with
  `codesign -d --entitlements :- Game.app` *before* your first modification saves a rebuild.
  A Unity player typically carries JIT-related entitlements; dropping them can break the game in
  ways that look like mod bugs.
- `xattr -dr com.apple.quarantine Game.app` if the bundle was downloaded rather than installed by a
  launcher.
- Verify with `codesign -dv --verbose=4 Game.app` and `spctl -a -vv Game.app`. Ad-hoc signing
  (`-s -`) is fine for local use and fails Gatekeeper assessment by design — do not chase that
  warning.

**Also worth knowing:** if the game checks for its launcher (Steam, in the case I worked on), a
wrapper must let the original launcher start the process. Launching the wrapper from Finder gives you
a different environment and the game may bail out early with a launcher-missing error. Test from the
launcher, not the terminal.

---

## Trap 3 — On arm64, code pages are not writable

If your mod plan involves inline hooking — overwriting a few instructions at a function entry — it
will work on Intel and fail on Apple Silicon.

Native arm64 processes run under hardware-enforced W^X: a page is writable or executable, not both,
and a process cannot grant itself `PROT_WRITE` on a page that contains signed code. `mprotect` on a
code page returns an error or is silently ineffective; you get `KERN_PROTECTION_FAILURE` or an
immediate `EXC_BAD_ACCESS` when the CPU fetches the modified instruction.

Run the same binary under Rosetta as x86_64 and the restriction disappears: the translated code lives
in memory the process can modify.

**So you have a fork in the road:**

| Route | Hook code? | Notes |
| --- | --- | --- |
| Run game as x86_64 under Rosetta | yes, inline hooks work | slower; needs the game to have an x86_64 slice |
| Run game natively arm64 | no | must solve the problem by patching **data**, not instructions |

The second route is the one I would take every time. Patching a field value needs no code page
writes, survives most game updates better than instruction offsets do, and does not fight the
kernel.

---

## Trap 4 — BepInEx on very new Unity versions

BepInEx 5.x worked fine for me on Unity 2019.4 titles (Subnautica + Nautilus being the well-trodden
example). On a Unity 6000.x IL2CPP build, the newer BepInEx IL2CPP builds stalled while fetching
Unity runtime libraries — it hangs rather than errors, which is the worst failure mode to debug.

If BepInEx stalls, do not spend a day on it. A single-purpose dylib you control is less work than
fighting someone else's loader, and you learn exactly where every byte goes.

---

## The route that worked: a minimal injected dylib, data patching only

Shape of the mod:

1. A `__attribute__((constructor))` function — runs at image load, before the game's first frame.
2. Wait until IL2CPP is initialised and the class you want is actually loaded.
3. Resolve the runtime IL2CPP API dynamically, do not link against it.
4. Patch **fields** on live objects. Never patch instructions.

### Resolve exports at runtime

Unity's IL2CPP player exports `il2cpp_*` symbols from the game assembly. Do not link against them —
look them up, because not every build exports every symbol:

```c
#include <dlfcn.h>

static void *(*p_il2cpp_domain_get)(void);
static void *(*p_il2cpp_domain_assembly_open)(void *domain, const char *name);
static void *(*p_il2cpp_assembly_get_image)(void *assembly);
static void *(*p_il2cpp_class_from_name)(void *image, const char *ns, const char *name);
static void *(*p_il2cpp_class_get_field_from_name)(void *klass, const char *name);
static size_t (*p_il2cpp_field_get_offset)(void *field);
static void  (*p_il2cpp_field_set_value)(void *obj, void *field, void *value);
```

Resolve with `dlsym(RTLD_DEFAULT, "il2cpp_domain_get")`. **Check the exports first:**

```bash
nm -gU "Game.app/Contents/Frameworks/GameAssembly.dylib" | grep il2cpp_domain_get
```

If `dlsym` returns NULL for everything, the build is stripped; you are now in "find the image base
and use known offsets" territory, which is a much bigger job. Check this before writing any code.

### Patch a field, not a function

Field patching is the whole trick. For an instance field you need the object, the field offset, and a
pointer to your value:

```c
void set_int_field(void *obj, void *klass, const char *field_name, int32_t v)
{
    void *field = p_il2cpp_class_get_field_from_name(klass, field_name);
    if (!field) return;
    p_il2cpp_field_set_value(obj, field, &v);
}
```

For static fields use `il2cpp_field_static_set_value`. For arrays of objects, get the element count
with `il2cpp_array_length` and walk elements with the element size from the class — but verify the
array header size for your build instead of assuming, because a wrong offset writes into the object
header and corrupts the heap in ways that look like a random crash ten minutes later.

Practical pattern that survived: find the container object once (a manager or a state singleton),
then patch every element's fields in a loop, and log each write with its old and new value. When the
game misbehaves, the log tells you which write did it.

### Bail out safely

Every resolvable failure must lead to "log and return", not "crash". If a field name changed after a
game update, an unguarded dereference turns a cosmetic mod into a non-starting game, and you lose an
hour proving the game is fine without the mod.

---

## Debugging kit

```bash
# what slice does this binary have, and is it signed the way I think?
lipo -info "Game.app/Contents/MacOS/Game"
codesign -dv --verbose=4 "Game.app"

# did my dylib even load?
DYLD_PRINT_LIBRARIES=1 ./Game 2>&1 | grep -i mod

# is the symbol I need actually exported?
nm -gU "GameAssembly.dylib" | grep il2cpp

# watch the process rather than guessing
log stream --predicate 'process == "Game"' --level debug
```

Also: write your mod's log to a file you control, not to stdout. When the launcher starts the game,
you cannot see stdout.

---

## Checklist before you lose a day

- [ ] Have I confirmed the game's architecture and whether an x86_64 slice exists?
- [ ] Am I avoiding `arch -x86_64` (which would strip my `DYLD_*` variables)?
- [ ] Did I dump the original entitlements **before** modifying anything?
- [ ] Did I re-sign with `codesign --force -s - --entitlements ...` after my last edit?
- [ ] Am I testing by launching through the game's own launcher?
- [ ] Does my target build export the `il2cpp_*` symbols I need?
- [ ] Is my patch data-only, or am I trying to write a code page on arm64?
- [ ] Does every failure path log and return instead of crashing?

## What I would do differently

Start with data patching and never consider inline hooks. Half the complexity of modding on
Apple Silicon comes from people porting x86 hooking habits onto a platform that deliberately makes
that hard. The moment you accept "I will only change values on live objects", the code signing, the
W^X restrictions, and the Rosetta question all stop mattering as much.

---

Written while modding single-player Unity games on an M-series MacBook Pro, macOS 26/27.
Corrections welcome — especially from anyone who has solved the stripped-`il2cpp_*` case cleanly.

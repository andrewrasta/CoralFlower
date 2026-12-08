# Building CoralFlower

> Ported to the M-Vave SMK-37 by andrii.tsyhanok (ra5ta).

## Prerequisites

1. **JieLi AC79 (`pi32v2`) Toolchain**:
   Run `sh tools/get_toolchain.sh` or set `JIELI_TOOLCHAIN` to your local installation (defaults to `$HOME/.jieli/toolchain`).
2. **JieLi AC79 AIoT SDK**:
   Set `AC79_SDK` to your `fw-AC79_AIoT_SDK` checkout (defaults to `$HOME/fw-AC79_AIoT_SDK`).
3. **Python 3**:
   Used by `tools/build.py` and `tools/fm1pkg_make.py`. Override with `PYTHON=/path/to/python3` if using a virtualenv.

---

## Building for M-VAVE FM-1 (Default)

```sh
export TZ=UTC
./build.sh
```

Produces:
- `build/coralflower.bin` — raw application image
- `build/loader/ota.bin` — 16 KB staged update loader
- `build/coralflower.fwsc` — M-UPGRADE firmware package for FM-1

---

## Building for M-VAVE SMK-37 Pro / Elite & Cuvave MKE-P37

Build a specific SMK-37 model or all three variants at once:

```sh
# SMK-37 Pro only -> build/coralflower-smk37.fwsc
./build.sh smk37

# SMK-37 Elite only -> build/coralflower-smk37-elite.fwsc
./build.sh smk37 elite

# Cuvave MKE-P37 only -> build/coralflower-smk37-mke.fwsc
./build.sh smk37 mke

# All three SMK-37 variants:
./build.sh smk37 all
```

See [SMK37.md](SMK37.md) for control mappings, hardware details, and the SMK-37 flash layout.

---

## Running Host Tests

The pure-C theory, chord, VA synth, and backup tests in `tests/` can be compiled and run with any host C compiler (`cc`/`gcc`/`clang`):

```sh
cc -O2 -Ifirmware/src tests/cf_theory_test.c -o build/cf_theory_test && ./build/cf_theory_test
cc -O2 -Ifirmware/src tests/cf_chord_test.c -o build/cf_chord_test && ./build/cf_chord_test
cc -O2 -Ifirmware/src tests/cf_backup_test.c -o build/cf_backup_test && ./build/cf_backup_test
cc -O2 -Ifirmware/src tests/cr_va_test.c -lm -o build/cr_va_test && ./build/cr_va_test
```

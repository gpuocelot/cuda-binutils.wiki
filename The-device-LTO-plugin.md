# The CUDA device LTO plugin

`ld/cuda-plugin.c` is a loadable linker plugin that performs the device half
of a CUDA LTO link.  It is built as `libcudaplugin.la` and installed into
`$(libdir)/ld-plugins`.

It matters because a CUDA LTO link does not leave the device code in the
host objects: each translation unit is compiled to NVVM IR, and all the IR
has to be merged before the host object can be linked.  The plugin is what
discovers that IR inside the host objects, hands it to the device-link
helper, and puts the merged image back where the runtime can find it.

## What it does

CUDA LTO compiles each translation unit to NVVM IR (a `kind = 8` fatbin
image) instead of a cubin.  The device code of all the units must then be
merged before the host object can be linked.  The plugin does that:

1. **`claim_file_handler`** — every input object that carries a `.nv_fatbin`
   with a `kind = 8` entry is *claimed*.  The plugin extracts the entry
   payload verbatim into a temporary file.  The payload is not interpreted:
   it is whatever the compiler put there (LLVM bitcode in the current flow).

   Claiming is what keeps the host code linked exactly once.  An earlier
   design left the object unclaimed and let the linker take the host code
   from it while the device linker produced a second copy of the same
   symbols, which failed with "multiple definition of __device_stub__".

2. **`all_symbols_read`** — the device link helper is invoked once:

   ```
   clang-cuda-lto-device-link --arch=sm_XX[,sm_YY] \
       --image-out=merged.fatbin -o reg.o \
       --module=M1 --module=M2 --object=O1 --object=O2
   ```

   `--image-out=FILE` is ONE argument, with the `=`.  The helper writes the
   merged `kind = 1` container there and leaves `reg.o` carrying the
   registration only.

   One `--module=` per extracted payload and one `--object=` per claimed
   object, in a stable order and matched pairwise by position.  The lists
   are explicit because the plugin chooses the temporary file names; no
   file extension is used to guess what a file is.

   The helper reads the stub and registration symbol names from the objects
   itself, so the plugin never has to know them.  The pairing is derived by
   the helper, and the rule is NOT "demangle and strip a prefix at the start
   of the string": the stub's mangled name is the kernel's mangled name with
   `__device_stub__` inserted into the last unnamed component, and the
   length grows by exactly 15, so the kernel is recovered by subtracting 15
   from the length and removing the insertion:
   `_Z17__device_stub__kAPi` -> `_Z2kAPi`,
   `_ZN2ns16__device_stub__kEi` -> `_ZN2ns1kEi`.  One rule covers
   namespaces, overloads and C.  The plugin never interprets the payload and
   needs no demangler of its own.

   The merged `kind = 1` image is then taken from the `--image-out` file
   (a helper that ignores the option and puts the image inside `reg.o` is
   still accepted) and written, as a WHOLE container, into the `.nv_fatbin`
   of every claimed object; the rewritten copies and `reg.o` are handed
   back to the linker with `add_input_file`.  The runtime parses
   `.nv_fatbin` as a container, so the payload of a single image is not
   enough there.

3. **`cleanup_handler`** — the temporary files are removed.

There is no nvlink, ptxas or cubin step anywhere: the output of the helper
is a `kind = 1` fatbin holding PTX, which the CUDA runtime JITs itself.

## Options

```
-plugin-opt=arch=sm_86[,sm_90]      the architectures to build for
-plugin-opt=device-link=PATH        the device link helper
```

Without `device-link=` a link that carries a `kind = 8` image fails with a
diagnostic naming the missing option.  A binary without device code is
never produced silently.

## Being passive

When no input carries a `kind = 8` image the plugin claims nothing, runs no
helper and adds no files; the output is byte-identical to a link without the
plugin.  This is checked by the gate suite — the set of checks that measure
the fork against NVIDIA's own tools.

## Reading the fatbin

The plugin API cannot be used to look at the sections: the
`ld_plugin_get_input_section_*` calls only work on a file that has already
been claimed, and the decision whether to claim has to be made first.  The
plugin therefore reads the ELF section headers itself (`cuda_elf_info`,
`cuda_elf_sect`), which needs no BFD and therefore no link dependency.

The plugin is a standalone module: `ld` does not export libiberty, so the
plugin uses plain C library calls and its own `fork`/`exec` instead of
`pex_one`.

## Relationship to `ld/lto-engine.c`

`ld/lto-engine.c` is the *other* LTO path, and the two do not overlap in
function:

| | plugin | `ld/lto-engine.c` |
|---|---|---|
| input | objects carrying a `kind = 8` image | `.bc` files named with `--lto-module=` |
| who merges | the external helper (llvm-link, opt, NVPTX) | the engine adapter in `ld` |
| output | a rewritten object per input | one PTX file |
| user | the CUDA frontend team | direct `ld` users |

The frontend team uses the **plugin** path, because their compiler puts the
IR inside the host objects and their helper does the merging.  The engine
adapter stays as the standalone path for driving an LTO engine from `ld`
without the plugin.  They should not be merged: the plugin is about
*discovering* IR inside objects and delegating the whole device link, while
the adapter is about *driving* an engine over IR the user hands over.

## Tests

The gate suite checks the plugin with 20 checks:

* a `kind = 8` object is claimed, not merely inspected;
* the host code is linked exactly once (the regression above);
* the rewritten objects carry the merged `kind = 1` image with a `.version`
  the runtime accepts;
* the stub helper records its argv: exactly one `--module=` per extracted
  module and one `--object=` per claimed object, in the expected order,
  and it is called exactly once;
* with two `kind = 8` objects there are two of each, in the same order;
* the plugin is completely inert without a `kind = 8` input, and the output
  is byte-identical to a link without the plugin;
* a `kind = 8` link without `-plugin-opt=device-link=` fails with a
  diagnostic naming the option, and produces no output file.

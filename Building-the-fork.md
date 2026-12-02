# Building the CUDA binutils fork

This document covers what the CUDA frontend team (clang-cuda-mini) needs in
order to build and use the fork as a submodule: the configure line, the
dependencies, the two-level build, and how to link with the device LTO plugin.
It matters because three of those things fail quietly: a missing build-time
dependency, a subdirectory that is not re-configured, and an image that does
not carry LLVM.

The three facts below cost real time to discover, so they are written down
here rather than left in chat messages.

## 1. Dependencies

| component | needs | why |
|---|---|---|
| the LTO plugin `ld/cuda-plugin.c` | **libzstd at link time** (`-lzstd`) | it compresses and decompresses the kind=8 payload |
| the BFD NVVM decoder `bfd/cuda-nvvm.c` | libzstd **headers** only if `HAVE_ZSTD` is configured; otherwise it `dlopen`s `libzstd.so.1` at run time | so the decoder works without a build-time dependency |
| the fatbin writer `bfd/nvidia-fatbin-write.c` | the same runtime `dlopen` path | |

So: **a machine without `libzstd-dev` cannot build the plugin.** That is
deliberate — an explicit build-time dependency is more honest than a
run-time failure only on the machines that lack the library.

`zstd` must also be able to compress at **level 5**: that is the level the
NVIDIA `fatbinary` uses, and only level 5 reproduces its payload byte for
byte (measured).

## 2. Configure

The fork is configured with gas disabled — the CUDA assembler is a separate
build tree:

```
/w/binutils/configure --enable-ld \
    --disable-gas --disable-gold --disable-nls --disable-werror \
    --disable-gdb --disable-gdbserver --disable-sim \
    --disable-gprof --disable-gprofng \
    --enable-targets=all \
    --prefix=/w/install-ld
```

## 3. The two-level build

binutils builds in levels: the top directory configures the subdirectories,
each of which has its own `configure`. Two consequences:

* **the `all-ld` target lives in the TOP Makefile, not in `ld/`**:
  ```
  cd /w/build-ld && make -j8 all-ld
  ```
* **after editing `ld/Makefile.in` you must re-run the subdirectory configure**,
  otherwise the generated `ld/Makefile` still has the old rules and the
  change silently does not happen:
  ```
  cd /w/build-ld && make configure-ld
  ```
  This bites specifically with the plugin: its `.la` rule, the object list
  and the `LTLIBRARIES` entry all live in `ld/Makefile.in`, and without
  `make configure-ld` the module is simply never built (no error, just a
  missing `libcudaplugin.so`).

The plugin itself:
```
cd /w/build-ld/ld && make libcudaplugin.la
```

The build itself is the configure line of §2 followed by the `make` of §3.
When the tree is shared with another build, use a private build directory
under `/w/tmp-*`, so that a build in progress is not disturbed.

## 4. Linking with the device LTO plugin

The normal way is through the compiler driver, which supplies the crt objects
and the default library search path:

```
c++ -Wl,--plugin=<build>/ld/.libs/libcudaplugin.so \
    -Wl,-plugin-opt=arch=sm_86 \
    -Wl,-plugin-opt=device-link=/path/to/clang-cuda-lto-device-link \
    main.o a.o b.o -o program
```

Calling `ld-new` **directly** requires adding the crt objects and the system
libraries by hand, because the in-tree linker knows no sysroot and picks up
no GCC specs:

```
ld-new --plugin=<build>/ld/.libs/libcudaplugin.so \
       -plugin-opt=arch=sm_86 \
       -plugin-opt=device-link=<helper> \
       main.o a.o b.o \
       <crt1.o> <crti.o> .../crtbegin.o \
       -L<sysroot>/lib -L<sysroot>/usr/lib \
       -lc -lgcc_s -lgcc -lc++
```

That is expected, not a defect.

## 5. The plugin's contract with the device-link helper

The helper is invoked exactly once, with these arguments:

```
clang-cuda-lto-device-link --arch=sm_XX[,sm_YY] \
        --image-out=FILE -o REG_OBJ \
        --module=FILE [--module=FILE ...] \
        --object=FILE [--object=FILE ...]
```

* `--image-out=FILE` is **one argument**, with the `=`.
* `--module=` lists the extracted per-TU IR payloads, `--object=` lists the
  claimed input objects; the two lists correspond pairwise by position.
* The merged device image is written to `--image-out` as a **whole fatbin
  container** (the runtime parses `.nv_fatbin` as a container, not as the
  payload of one image); `REG_OBJ` carries the registration only.
* On stdout the helper prints, always, also on success:
  ```
  cuda-lto-registration: <stub_symbol> <kernel_mangled>
  cuda-lto-unmatched: <stub_symbol>
  ```
  Every other line is human-readable diagnostic output; the plugin reprints
  it to stderr.
* The plugin checks the helper's **exit status first**, then compares sets:
  every device stub found in the claimed objects must appear exactly once
  among the registration and unmatched lines. A stub that is not registered
  is a link error, because the host would call it and the program would die
  at runtime.

The pairing rule for stub and kernel: the stub's mangled name is the
kernel's mangled name with `__device_stub__` inserted into the last unnamed
component, so the mangled length grows by exactly 15. Subtract 15 and remove
the insertion:

```
_Z17__device_stub__kAPi    -> _Z2kAPi
_Z16__device_stub__ki      -> _Z1ki
_ZN2ns16__device_stub__kEi -> _ZN2ns1kEi
```

One rule covers namespaces, overloads and C. Do NOT match by demangling and
stripping a prefix at the start of the string: that loses namespaces, and
truncating at `(` splices overloads together.

## 6. Where the pieces live

```
binutils/bfd/cuda-nvvm.c        kind=8 decoder (seed from the entry header)
binutils/bfd/nvidia-fatbin-write.c  kind=1 / kind=8 writer
binutils/binutils/cuobjdump.c   --dump-nvvm, --write-fatbin
binutils/ld/cuda-plugin.c       the device LTO plugin
binutils/ld/lto-engine.c        the LTO engine adapter (--lto-engine=...)
binutils/ld/lto-output.c        the output stage (--lto-image=cubin|ptx)
```

[The device LTO plugin](The-device-LTO-plugin) describes the plugin in
detail, including the contract it has with the device-link helper.

## The prepared container image (use this, do not install packages)

Every build and every test that needs LLVM must use the prepared image
`nvbinutils-lto:23`.  It is `nvidia/cuda:13.5.0-devel-ubuntu22.04` with
LLVM 23.1.6 already installed, `clang`, `clang++` and `llc` on PATH, and
the CUDA toolkit in place.

```
docker run --rm -v /home/marcusmae/cuda:/w nvbinutils-lto:23 bash -lc '...'
```

The image is built from this Dockerfile:

```
FROM nvidia/cuda:13.5.0-devel-ubuntu22.04
RUN apt-get update && apt-get install -y wget gnupg ca-certificates && \
    wget -qO- https://apt.llvm.org/llvm-snapshot.gpg.key | gpg --dearmor > /usr/share/keyrings/llvm.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/llvm.gpg] http://apt.llvm.org/jammy/ llvm-toolchain-jammy-23 main" > /etc/apt/sources.list.d/llvm23.list && \
    apt-get update && apt-get install -y llvm-23-dev clang-23 llvm-23 && \
    ln -sf /usr/bin/clang-23 /usr/bin/clang && \
    echo 'export PATH=/usr/lib/llvm-23/bin:$PATH' >> /etc/profile.d/llvm23.sh && \
    rm -rf /var/lib/apt/lists/*
ENV PATH=/usr/lib/llvm-23/bin:/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Save it as `Dockerfile.lto` and build the image once with:

```
docker build -t nvbinutils-lto:23 -f Dockerfile.lto .
```

**Do not run `apt-get install` inside a container.**  Each `docker run`
starts from the image, so an install is repeated on every invocation and
costs minutes per run; it also makes the result depend on network state.
If something is missing from the image, add it to the Dockerfile above,
rebuild the image once, and say so — do not install it ad hoc.

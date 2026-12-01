# djgpp-toolchain

Release hosting for self-built DJGPP cross-toolchain tarballs. The Ferric
DOS projects (ferric-gui-sdk, dillo-dos) pin one of these tarballs in their
Dockerfiles; this repo exists so those builds can fetch it without
credentials. The tarballs contain only public-source software (GCC,
binutils, the DJGPP runtime) — the same distribution model as the
andrewwutw/build-djgpp releases the projects used before.

## Current release

`djgpp-linux64-gcc1420.tar.bz2` (tag `gcc-14.2.0`):

- GCC 14.2.0, GNU binutils 2.46.0, DJGPP libc 2.05 (CVS), Watt-32
- Target: `i586-pc-msdosdjgpp`
- Layout matches the build-djgpp tarballs: a top-level `djgpp/` directory,
  extracted to `/opt` so the toolchain lands at `/opt/djgpp`
- sha256: `68dec26fed5adfd1b643d4c10b44b3a74e3c13e3cb4b26506cfb47102eff29b4`
  (also published as the release's `.sha256` sidecar; consumers pin this
  digest in their Dockerfiles and verify it during the image build)

## Reproducing the tarball

Built with jwt27's `build-gcc` (a maintained fork of andrewwutw's
build-djgpp scripts), on Debian bookworm:

```
./build-djgpp.sh --batch --target=i586-pc-msdosdjgpp \
    --prefix=/opt/djgpp binutils gcc djgpp-cvs watt32
cd /opt && tar -cjf djgpp-linux64-gcc1420.tar.bz2 djgpp
```

The `--prefix=/opt/djgpp` matters: the prefix is baked into the target's
include search paths, and both consumer Dockerfiles extract the tarball
to `/opt`. A tarball built with any other prefix floods consumer builds
with `-Wmissing-include-dirs` warnings (an earlier build of this same
toolchain did exactly that, 182 per build, and was replaced by this one).

# StormByte.Repository.Patches
StormByte's custom patches to allow gentoo system to be built with clang

## libetpan 1.10.1

The [MD5 compatibility patch](net-libs/libetpan-1.10.1/0001-modernize-md5-definitions-for-c23.patch)
replaces old-style function definitions rejected when Autoconf selects C23.
The [MD5 word-size patch](net-libs/libetpan-1.10.1/0002-fix-md5-word-size.patch)
fixes incorrect MD5 and HMAC-MD5 results on 64-bit systems and adds regression
tests. Both apply after Gentoo's patches and were validated with Clang 22, lld
and the `ssl` USE flag enabled.

## FFmpeg 9.1

The patches in [media-video/ffmpeg](media-video/ffmpeg/) are applied in filename
order. For 9.1, `0008` has updated API-test Makefile context; `0007`, `0010`
and `0011` are still needed and apply without changes.

Removed `0009` (Opus active-channel delay pointers) and `0012` (x265 generated
Dolby Vision RPU cleanup): both fixes are already present in the pristine
9.1 release. Remove these obsolete files from
`/etc/portage/patches/media-video/ffmpeg/` as well when deploying this series.

Validated against the signature-verified 9.1 release: all four remaining
patches apply in order with zero fuzz, and the affected codec objects compile.
`fate-api-seek-byte-mkv` passes with `0007` and fails without it (zero packets
after the byte seek instead of four), confirming that fix is still needed.

## mysql-connector-c 26.10.0 on musl

[Resolver compatibility patch](dev-db/mysql-connector-c-26.10.0/0001-detect-reentrant-resolver-for-musl.patch)
detects the complete `res_n*` API and uses the existing `res_search` fallback
when it is unavailable, including on Gentoo musl (not just Alpine).
Copy it into `/etc/portage/patches/dev-db/mysql-connector-c-26.10.0/`
and rebuild the package with `emerge -1av =dev-db/mysql-connector-c-26.10.0`.

## libtirpc 1.3.8 with lld

The [authentication symbol patch](net-libs/libtirpc-1.3.8/0001-conditionally-version-optional-auth-symbols.patch)
includes the TIRPC_1.3.7 authentication exports only when their implementations
are enabled. The [C23 compatibility patch](net-libs/libtirpc-1.3.8/0002-modernize-function-definitions-for-c23.patch)
updates old-style function definitions rejected when newer Autoconf selects C23.
Copy both patches into `/etc/portage/patches/net-libs/libtirpc-1.3.8/` and rebuild
with `emerge -1av =net-libs/libtirpc-1.3.8`.

Validated with Gentoo's patches, Clang 22 and lld using the ebuild's GSSAPI,
AUTH_DES and RPCDB-disabled configuration. The optional AUTH_DES and RPCDB
sources also compile as C23 with symbol versioning disabled. With symbol
versioning enabled, lld still rejects undefined symbols when AUTH_DES is
enabled without GSSAPI, or RPCDB is enabled on a system providing its functions.

## wxGTK 3.2.8.1

The [Scintilla header patch](x11-libs/wxGTK-3.2.8.1/0001-scintilla-include-algorithm.patch)
adds the C++ headers that bundled Scintilla uses and libc++ does not include
transitively: `<algorithm>` for `std::fill`, `std::copy` and `std::replace`,
plus `<stdexcept>`, `<string>`, `<utility>` and `<vector>` in the same files.
Copy it into `/etc/portage/patches/x11-libs/wxGTK-3.2.8.1/` and rebuild with
`emerge -1av =x11-libs/wxGTK-3.2.8.1-r2`.

## Erlang 29.0

The [JIT cstdlib patch](dev-lang/erlang-29.0/0001-jit-include-cstdlib.patch)
includes `<cstdlib>` where the JIT calls `std::abs` on integers and `std::qsort`.
libc++ does not expose those through `<cmath>`. Copy it into
`/etc/portage/patches/dev-lang/erlang-29.0/` and rebuild with
`emerge -1av =dev-lang/erlang-29.0`.

## Assimp 6.0.2

The [poly2tri ostream patch](media-libs/assimp-6.0.2/0001-poly2tri-include-ostream.patch)
includes `<ostream>` in the bundled `shapes.h`. libc++ does not declare `std::ostream` through the headers that file already includes. Copy it into
`/etc/portage/patches/media-libs/assimp-6.0.2/` and rebuild with
`emerge -1av =media-libs/assimp-6.0.2`.

## Audacity 3.7.8

The [MemoryX atomic patch](media-sound/audacity-3.7.8/0001-memoryx-include-atomic.patch)
includes `<atomic>` in `libraries/lib-utility/MemoryX.h`. libc++ does not declare `std::atomic` through `<memory>`, so every file that includes this header fails. Copy it into
`/etc/portage/patches/media-sound/audacity-3.7.8/` and rebuild with
`emerge -1av =media-sound/audacity-3.7.8`.

## Audacity 4.0.2

The [MemoryX atomic patch](media-sound/audacity-4.0.2/0001-memoryx-include-atomic.patch)
is the 3.7.8 fix with the header's new path, `au3/libraries/au3-utility/MemoryX.h`.
The 3.7.8 patch does not apply.
It also needs the [ToChars algorithm patch](media-sound/audacity-4.0.2/0002-tochars-include-algorithm.patch), which includes `<algorithm>` so `std::copy` is declared under libc++.
The [vector patch](media-sound/audacity-4.0.2/0003-include-vector.patch) includes `<vector>` in every file that uses `std::vector` without that header (547 files). Do not also keep `0003-audioiosequences-include-vector.patch`; this one replaces it.
The [external dependency patch](media-sound/audacity-4.0.2/0004-external-deps-libcxx.patch) teaches the vst3sdk and loop-tempo-estimator recipes to apply their own libc++ fixes. Those trees are downloaded at configure time, so a direct source patch cannot reach them.
The [algorithm patch](media-sound/audacity-4.0.2/0005-include-algorithm.patch) does the same for `<algorithm>` (`std::fill`, `std::min`, `std::sort` and the rest) in 326 files. It does not repeat `ToChars.cpp`, which 0002 already fixes, and it must be applied after 0003.
The [VST stub patch](media-sound/audacity-4.0.2/0006-vst-stub-include.patch) fixes `vsteffectsstubmodule.cpp`, which included the real module header instead of `vsteffectsstubmodule.h`. The other stubs already include their own headers.
 Copy it into
`/etc/portage/patches/media-sound/audacity-4.0.2/`.

## media-libs/libsbsms

[0001-buffer-include-algorithm.patch](media-libs/libsbsms-2.3.0/0001-buffer-include-algorithm.patch) includes `<algorithm>` in `buffer.h`. The header uses `min` and `max` through `using namespace std`, which libc++ does not declare otherwise.

## libfilezilla 0.60.1

The [libc header patch](dev-libs/libfilezilla-0.60.1/0001-include-libc-headers.patch)
includes `<cstdlib>` for `abort` / `std::abort` and `<stdlib.h>` for `realpath`.
libc++ does not declare them through the headers these files already include.
`aio.cpp` has the same missing `abort` and is included so the next file does not fail the same way.
Copy it into `/etc/portage/patches/dev-libs/libfilezilla-0.60.1/` and rebuild with
`emerge -1av =dev-libs/libfilezilla-0.60.1-r1`.

The [errno patch](dev-libs/libfilezilla-0.60.1/0002-include-errno.patch) includes `<errno.h>` in `util.cpp`, `unix/poller.cpp` and `aio.cpp`. libc++ does not declare `errno` or `EINTR` through the headers those files already include. Apply it after `0001`.


# StormByte.Repository.Patches
StormByte's custom patches to allow gentoo system to be built with clang

## libetpan 1.10.1 with C23

The [MD5 compatibility patch](net-libs/libetpan-1.10.1/0001-modernize-md5-definitions-for-c23.patch)
replaces old-style function definitions rejected when Autoconf selects C23.
It applies after Gentoo's patches and was validated with Clang 22, lld and the
`ssl` USE flag enabled.

On this 64-bit system, the original bundled MD5 implementation does not match
standard MD5 test vectors. This pre-existing issue is not changed by the patch.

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

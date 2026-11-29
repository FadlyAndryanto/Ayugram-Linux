# AyuGram Linux Builds

Unofficial Linux x86_64 builds of [AyuGram Desktop](https://github.com/AyuGram/AyuGramDesktop), published through this repository's GitHub Releases.

The workflow follows AyuGram's official releases automatically, and can also build a branch, tag, or specific commit on demand.

## Downloads

Get the latest build from the [Releases page](https://github.com/FadlyAndryanto/Ayugram-Linux/releases).

Each release includes:

- `AyuGram-Linux-x86_64-<commit>.tar.gz` — the AyuGram executable.
- `SHA256SUMS.txt` — checksum for the archive.

The archive contains only the `AyuGram` executable. It does not include the CMake build directory, development libraries, or an updater executable.

## Install and run

Download the `.tar.gz` archive, then extract it:

```bash
tar -xzf AyuGram-Linux-x86_64-<commit>.tar.gz
```

Make the binary executable and run it:

```bash
chmod +x AyuGram
./AyuGram
```

You can place the executable wherever you prefer, provided it remains executable. This is a regular Linux binary, not an AppImage; it uses the runtime libraries available on your system, so a compatible Linux environment is required.

To verify the download, run this in the directory containing `SHA256SUMS.txt` and the archive:

```bash
sha256sum -c SHA256SUMS.txt
```

## Automatic builds

GitHub Actions checks the official AyuGram repository every six hours. When a new official release is found, it builds that source revision and publishes a matching release here.

A version that already has a release in this repository is skipped, so scheduled checks do not repeatedly build the same version.

## Build a specific revision

You can start a build manually:

1. Open **Actions** in this repository.
2. Select **Build AyuGram Linux**.
3. Choose **Run workflow**.
4. Enter a value in `source_ref`, or leave it empty to use the latest official release.

`source_ref` accepts:

- A branch name, such as `dev`.
- A tag, such as `v7.2.9`.
- A full 40-character commit SHA.

The `rebuild` option controls what happens when the corresponding release already exists. Leave it disabled for the normal duplicate check. Enable it to replace that release with a fresh build.

Scheduled builds use release tags such as `ayugram-v7.2.9`. Manual builds use tags based on the source commit, such as `ayugram-manual-<short-sha>`.

## How it is built

The workflow checks out the selected AyuGram revision and its Git submodules, then builds it in the prebuilt Telegram Desktop Linux Docker environment:

`ghcr.io/telegramdesktop/tdesktop/centos_env:latest`

The workflow prepares the Ada and TLottie dependencies needed by the build, compiles AyuGram, and uses a GitHub Actions cache for C/C++ compilation where possible. It strips the resulting executable before packaging it.

The build targets **Linux x86_64**.

## Updates

AyuGram's built-in automatic update functionality is disabled in these builds. Updates are distributed through this repository's GitHub Releases instead. To update, download the newer archive, extract it, and replace your existing `AyuGram` executable.

There is no separate `Updater` binary in the release package.

## Notes

- This is an unofficial community build. It is not produced or supported by the AyuGram project.
- The source code comes from the official [AyuGram Desktop repository](https://github.com/AyuGram/AyuGramDesktop).
- Build availability depends on the upstream source and the GitHub Actions workflow completing successfully.

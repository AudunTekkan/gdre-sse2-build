# gdre-sse2-build

Unofficial GitHub Actions workflow for building
[GDRETools/gdsdecomp](https://github.com/GDRETools/gdsdecomp) (MIT)
with an x86_64 SSE2 baseline for CPUs without SSE4.2.

**Windows only.** This project currently builds only the Windows x86_64
standalone package. Linux, macOS, and Android builds are not provided.

Built on the Godot Engine fork `gdre-wb-f964fa714f5` (MIT).
This project is not affiliated with the GDRE Tools authors.

## Download

Prebuilt Windows binaries are available on the
[Releases](https://github.com/AudunTekkan/gdre-sse2-build/releases) page:

- `GDRE_tools-v2.7.4-sse2-windows.zip`

Extract the archive and keep `gdre_tools.exe`, `gdre_tools.pck`, and
`GodotMonoDecompNativeAOT.dll` in the same folder.

## Manual build

Run the **Build GDRE Tools (x86_64 SSE2)** workflow from the Actions tab,
or push a change to `.github/workflows/build-gdre-sse2.yml`.

# RetroEng packages

Binaries of the RetroEng engine (closed source, non-commercial binary
licence).

## C++ SDK 1.0

Prebuilt static libraries with headers, CMake package files, shaders,
documentation and examples, one archive per platform: Windows x64,
Linux x64, Android arm64, macOS arm64 and macOS x64.

Download from [Releases](https://github.com/nautilusbits/retroeng-packages/releases/latest)
and check the archive against `SHA256SUMS`. Start with `docs/README.md`
inside the archive. The licence is `LICENSE.txt` in each archive.

## C# NuGet feed (0.x)

The earlier C# engine; licence: see LICENSE-RetroEng.txt.

Add the feed to your `nuget.config`:

```xml
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="retroeng" value="https://nautilusbits.github.io/retroeng-packages/index.json" />
  </packageSources>
</configuration>
```

Packages: RetroEng.Core, RetroEng.Platform, RetroEng.Render, RetroEng.Audio,
RetroEng.Physics, RetroEng.Net, RetroEng.Editor, RetroEng.Native.

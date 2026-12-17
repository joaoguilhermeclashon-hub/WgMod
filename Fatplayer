name: Build tModLoader Mod
on: [workflow_dispatch]

jobs:
  build:
    runs-on: windows-latest
    steps:
      - name: Checkout mod
        uses: actions/checkout@v4
        with:
          path: ModSources/WgMod

      - name: Setup .NET 8
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Download tModLoader
        shell: pwsh
        run: |
          $url = "https://api.github.com/repos/" + "tModLoader/tModLoader/releases/v2026.1.3.2
          $release = Invoke-RestMethod -Uri $url
          $asset = $release.assets | Where-Object { $_.name -eq "tModLoader.zip" }
          Invoke-WebRequest -Uri $asset.browser_download_url -OutFile "tModLoader.zip"
          Expand-Archive -Path "tModLoader.zip" -DestinationPath "tModLoader"

      - name: Build Mod
        shell: pwsh
        run: |
          $savePath = Join-Path $PWD "SaveData"
          New-Item -ItemType Directory -Force -Path "$savePath\ModSources"
          Copy-Item -Path "ModSources\WgMod" -Destination "$savePath\ModSources\WgMod" -Recurse
          cd tModLoader
          dotnet tModLoader.dll -server -build "$savePath\ModSources\WgMod" -tmlsavedirectory "$savePath"

      - name: Upload .tmod
        uses: actions/upload-artifact@v4
        with:
          name: WgMod-compiled
          path: SaveData/Mods/WgMod.tmod

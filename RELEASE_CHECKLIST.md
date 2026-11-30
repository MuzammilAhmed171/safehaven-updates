# SafeHaven Release Checklist

Har naye version par ye sab GitHub par update hota hai.

## 1. Source repo (private)
Repo: MuzammilAhmed171/safehaven
- App ka source code (client, server, inference, scripts)
- Electron exe ka source code (exe folder: main.js, launcher.mjs, loading.html, package.json, icon)
- Models git me nahi jate, sirf MODELS.md note rehta hai

## 2. Updates repo (public)
Repo: MuzammilAhmed171/safehaven-updates
- version.json: naya version, zip size, sha256, parts ki list (app is se update leti hai)
- releases/v<version> folder: portable zip ke parts
- releases/v<version>-exe folder: exe zip ke parts
- PORTABLE_VERSIONS.md: naye version ki entry (zip naam, size, sha256)
- portable_versions.json: naye version ki entry

## 3. GitHub Release page
- Naya release tag v<version> aur v<version>-exe
- Ek poori zip file asset me, taake direct download ho
- Purane versions ke releases bhi wahi rehte hain

## 4. Check
- Purane version se naye version ka update test
- Testing recording

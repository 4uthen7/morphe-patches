# 🧩 Renji Patches

Android アプリ向けの自作 [Morphe](https://morphe.software) パッチ。

## 使い方

Morphe Manager にこのリポジトリをパッチソースとして追加する。

```
https://github.com/4uthen7/morphe-patches
```

<a href="https://morphe.software/add-source?github=4uthen7/morphe-patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

`dev` ブランチのプレリリースも使う場合は、Morphe Manager のパッチソース設定で **Pre-release** を有効にする。

## パッチ一覧

<!-- PATCHES_START -->
> **[v1.0.0-dev.1](https://github.com/4uthen7/morphe-patches/releases/tag/v1.0.0-dev.1)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`dev`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**1 patch** across **1 app**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Full details](PATCHES.md)

| # | App | Patches | Version | Package |
|---|---|---|---|---|
| 1 | [**XYZ app**](PATCHES.md#xyz-app-comexampleapp) | 1 | `2.0.0`, `1.0.2` | [`com.example.app`](https://play.google.com/store/apps/details?id=com.example.app) |
<!-- PATCHES_END -->

## 開発

```powershell
# パッチバンドルをビルド → patches/build/libs/patches-<version>.mpp
.\gradlew.bat buildAndroid

# ビルドしたバンドルを APK に適用（Morphe Desktop の CLI）
java -jar morphe-desktop-*-all.jar patch --patches=patches/build/libs/patches-<version>.mpp app.apk
```

- パッチ本体: `patches/src/main/kotlin/app/renji/patches/`
- ランタイム拡張 (dex 同梱の Java コード): `extensions/extension/`
- 対象アプリとバージョン: `patches/src/main/kotlin/app/renji/patches/shared/Constants.kt`
- バンドルのバージョン: `gradle.properties`
- ビルドには JDK 21 と Android SDK (platform 36 / build-tools 36.0.0) が必要。
  依存は GitHub Packages から取得するため、`~/.gradle/gradle.properties` に
  `gpr.user` / `gpr.key`（`read:packages` 権限のトークン）を設定しておくこと。

### ブランチとリリース

- 変更は `dev` ブランチに入れる。
- `feat:` / `fix:` のコミットは GitHub Actions により自動でプレリリースになる（`chore:` はならない）。
- 安定版を出すときは `dev` を `main` にマージする（squash しない）。
- リリースは署名鍵 (`MORPHE_SIGNING_KEY`) で署名される。鍵をローテーションした場合は、
  ユーザーが Morphe Manager 側で新しい鍵を承認する必要がある。

パッチの書き方と fingerprint のドキュメント:

- https://github.com/MorpheApp/morphe-patcher/tree/main/docs
- https://github.com/MorpheApp/morphe-documentation/tree/main/docs/morphe-development

## ライセンス

[GNU General Public License v3.0](LICENSE)

# 🧩 Takah Patches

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

<!-- このセクションは release.yml がリリース時に自動生成する。手で編集しないこと。
     各パッチの詳細は PATCHES.md に出力される。 -->

#### 最初のリリースができるとここにパッチ一覧が表示されます。

<!-- PATCHES_END -->

## 開発

```powershell
# パッチバンドルをビルド → patches/build/libs/patches-<version>.mpp
.\gradlew.bat buildAndroid

# ビルドしたバンドルを APK に適用（Morphe Desktop の CLI）
java -jar morphe-desktop-*-all.jar patch --patches=patches/build/libs/patches-<version>.mpp app.apk
```

- パッチ本体: `patches/src/main/kotlin/app/takah/patches/`
- ランタイム拡張 (dex 同梱の Java コード): `extensions/extension/`
- 対象アプリとバージョン: `patches/src/main/kotlin/app/takah/patches/shared/Constants.kt`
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

# FabricProxy-Lite agent notes

Server-side Fabric mod that accepts Velocity modern player-info forwarding. Recurring work is Minecraft / Fabric upgrades, not product features.

There is no unit-test suite. The gate is `./gradlew build` (compile + mixin remap) on the Java version in `gradle/libs.versions.toml`. CI runs that on Linux and Windows.

## Minecraft version upgrade

Follow this playbook unless the user asks for something else. Historical PRs split the work in two (community compat, then maintainer release). An automated agent should do **both** in one PR, matching the maintainer `prepare-vX.Y.0` shape.

### 1. Track upstream

Compare `minecraft`, `java`, `fabric_loader`, `fabric_api`, and `fabric_loom` in `gradle/libs.versions.toml` to:

- Game versions: https://meta.fabricmc.net/v2/versions/game (prefer the newest `stable: true`)
- Loader: https://meta.fabricmc.net/v2/versions/loader (newest `stable: true`)
- Recommended set for a game version: https://fabricmc.net/develop (comment in the TOML) and `FabricMC/fabric-example-mod` on the matching game branch
- Loom: keep the SNAPSHOT line from example-mod / develop unless build fails

Do **not** open a bump PR just because a new Minecraft patch exists. `fabric.mod.json` uses `minecraft: ">=${minecraft}"` and `fabric-api: ">=${fabric_api}"`. A patch that still compiles (example: 26.1 jar on 26.3) is left alone. See [#156](https://github.com/OKTW-Network/FabricProxy-Lite/pull/156). Open a bump only when:

- Yarn/official mappings no longer compile against current mixins, or
- A login/profile/network field or method was renamed, or
- Minecraft requires a newer Java, or
- Fabric Loader / Loom / API minimum must rise for the new game version

### 2. Update dependencies

Edit `gradle/libs.versions.toml` only (values expand into `fabric.mod.json` via `build.gradle.kts`):

- `minecraft` — target game version
- `java` — only if the new Minecraft requires it; also update `.github/workflows/build.yml` matrix and mixin `compatibilityLevel` (`JAVA_21` / `JAVA_25`)
- `fabric_loader`, `fabric_api`, `fabric_loom` — from develop / example-mod
- `fabric_api` — prefer the **lowest** version that still builds for that game version, not always the newest patch (see [#159](https://github.com/OKTW-Network/FabricProxy-Lite/pull/159): `0.169.2+26.4` over `0.169.3+26.4`)
- `project` — bump **minor** (`2.N.0`) for a Minecraft support release; patch (`2.N.M`) is for bugfixes without a game bump

Bump the Gradle wrapper when example-mod or Loom needs it:

```bash
./gradlew wrapper --gradle-version <version>
```

Do not change LICENSE year, `fabric.mod.json` homepage (keep GitHub), or CI JDK distribution (keep Temurin).

### 3. Fix compile breaks (usual hotspots)

Mixin + Mojmap names drift every Minecraft drop. After #146 this project uses official mappings, not Yarn.

Touch in this order when `./gradlew build` fails:

1. `src/main/java/one/oktw/mixin/core/ServerLoginPacketListenerAccessor.java` — `@Accessor` field names (`authenticatedProfile` → `resolvedUserProfile` in 26.4)
2. `src/main/java/one/oktw/mixin/hack/ServerLoginPacketListener_EarlySendPacket.java` — `@Shadow` of that profile field; `handleHello`
3. `src/main/java/one/oktw/PacketHandler.java` — setter name, `ServerboundHelloPacket` constructor
4. `src/main/java/one/oktw/VelocityLib.java` — `GameProfile` constructor, `Identifier`, `FriendlyByteBuf` / `readUtf` / `readUUID`
5. `src/main/java/one/oktw/mixin/hack/ServerLoginPacketListener_SkipKeyPacket.java` — `MinecraftServer.usesAuthentication()`
6. `src/main/java/one/oktw/mixin/hack/ServerGamePacketListener_HackMessageChain.java` — `getSignedMessage`
7. `src/main/java/one/oktw/mixin/core/ConnectionAccessor.java` — `setAddress`

Prefer `@Accessor` without an explicit string when the method name already matches the field (maintainer style in #159). Keep the early-send comment that the profile already arrived from Velocity.

### 4. Compile and test

```bash
./gradlew build
```

That is the automated test. There is no in-repo integration test against Velocity. In the PR body, state that runtime join (Velocity modern forwarding + Fabric server) was not exercised unless you actually ran it.

If Java in the TOML is newer than the image, install that JDK first. CI uses Temurin of the same version on `ubuntu-latest` and `windows-latest`.

### 5. Open the PR

- Branch: `prepare-v<project-version>` (example: `prepare-v2.13.0`)
- Title: `Prepare for version v<project-version>`
- Base: `master`
- Labels used historically: `type: feature`, `status: needs review` (add `status: needs testing` if mixins changed)
- Request review from `james58899` when possible
- Body checklist:
  - Minecraft version (and that this jar is for that version and newer)
  - Linked compat PR or issue if one exists
  - Dependency / Gradle / CI notes
  - `Closes #<issue>` when a support request exists
  - Explicit note if `hack*` mixins changed

Do not mix unrelated refactors (homepage, LICENSE year, Temurin → Microsoft JDK). Those were rejected on [#146](https://github.com/OKTW-Network/FabricProxy-Lite/pull/146).

## Historical two-PR pattern (human PRs)

When a community PR already exists, do not duplicate it. Review/land the compat PR first (bump deps + mixins, **do not** bump `project`), then open `prepare-vX.Y.0` for version / Gradle / CI polish.

| Mod | Minecraft | Compat PR | Prepare / release PR |
| --- | --- | --- | --- |
| 2.13.0 (open) | 26.4 | [#158](https://github.com/OKTW-Network/FabricProxy-Lite/pull/158) | [#159](https://github.com/OKTW-Network/FabricProxy-Lite/pull/159) |
| 2.12.0 | 26.1 (also ran on 26.2–26.3) | [#146](https://github.com/OKTW-Network/FabricProxy-Lite/pull/146) | [#147](https://github.com/OKTW-Network/FabricProxy-Lite/pull/147) |
| 2.11.0 | 1.21.9 | [#134](https://github.com/OKTW-Network/FabricProxy-Lite/pull/134) | [#136](https://github.com/OKTW-Network/FabricProxy-Lite/pull/136) |
| 2.10.0 | 1.21.8 / Java 21 | [#123](https://github.com/OKTW-Network/FabricProxy-Lite/pull/123) | [#126](https://github.com/OKTW-Network/FabricProxy-Lite/pull/126) |

# LYRIX HUD — Stage 1 (minimal HUD)
Media-session detection, LRCLIB synced lookup + cache, line-by-line touch-through overlay.
Build: push to GitHub -> Actions -> "Build APK" -> download artifact `lyrix-hud-debug`.
Local: `gradle assembleDebug` (JDK 17 + Android SDK 34) -> app/build/outputs/apk/debug/.
Stage 2: .lrc import, per-track offset, pinned player UI, adjust mode. Stage 3: cinematic styling.
Run the research brief's device test matrix (esp. in-game multitouch) before adding features.

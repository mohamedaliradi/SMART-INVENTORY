# Android application work area

This directory is reserved for the Android client that will wrap the existing SMART INVENTORY web UI. The original UI and FastAPI backend remain the source of truth.

Read [the Arabic implementation plan](../docs/ANDROID_APP_PLAN_AR.md) before making changes.

No APK is claimed to exist yet. A build requires the Android project/toolchain and, for multi-device use, a configured HTTPS backend URL. Do not hard-code localhost, credentials, or a production endpoint here.

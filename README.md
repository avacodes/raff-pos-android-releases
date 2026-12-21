# Raff POS UAT · Android ARM64

نقطة البيع لبيئة الاختبار فقط. استخدم بيانات تجريبية. لا تحذف التطبيق أو بياناته إذا كانت هناك مبيعات لم تتم مزامنتها.

[تنزيل أحدث إصدار | Latest release](https://github.com/avacodes/raff-pos-android-releases/releases/latest)

This repository distributes supervised test builds for Android ARM64. Use test data only. A new installation must be paired with a UAT business. Keep any previous test installation until its pending sales have synced. Never clear app data to install an update.

## Verification

The app checks the release manifest against a pinned Ed25519 public key and verifies the downloaded installer before use. The public key below is for the Raff UAT update feed.

    -----BEGIN PUBLIC KEY-----
    MCowBQYDK2VwAyEAttUH+BHqsB3SftG8RiPMOLBJHM3jhifjdVFc1Ievfvw=
    -----END PUBLIC KEY-----
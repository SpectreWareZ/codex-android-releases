# Codex for Android — SpectreWareZ Releases

Public download repository for **Codex for Android — SpectreWareZ Edition** (`com.ce.ide`): signed ARM64 APK releases, checksums, and the MCP plugin archives used by the in-app marketplace.

## แอปนี้คืออะไร

**Codex for Android — SpectreWareZ Edition** คือแอป Android แบบ standalone ที่เอา **OpenAI Codex** (CLI + UI ของ VS Code extension `openai.chatgpt`) มารันบนมือถือ ARM64 โดยตรง — ไม่ต้องใช้ Termux, PRoot, Electron หรือต่อ PC

- **Package:** `com.ce.ide`
- ต่อยอดจาก **Codex for Android** ของ [Yhoanes](https://github.com/Yhoanes/codex-android) — ปรับปรุงและดูแล release โดย **SpectreWareZ**
- ใช้บัญชี OpenAI ของผู้ใช้เอง (ChatGPT / GitHub Copilot / OpenAI API key) — ไม่ใช่แอปทางการของ OpenAI

## ข้างในแอปมีอะไร

| ส่วน | รายละเอียด |
| :--- | :--- |
| **Android host (Java)** | `MainActivity` / `LauncherDarkActivity`, `CoreServerService`, WebView shell, bridge ให้ JS คุยกับ Android, ตัวจัดการ runtime, OTA updater |
| **Native guard (`libspectre.so`)** | Rust crate (`spectre-guard`) ตรวจ signing certificate ของ APK เทียบ pinned cert ของ SpectreWareZ, ปฏิเสธ traced process / Frida, เก็บ route OTA/plugin แบบ XOR ใน native |
| **Web UI** | UI ของ Codex รันใน WebView (`webview-bundle.pak`) เลือกภาษาตาม system locale ของเครื่อง (fallback English) |
| **Codex core** | `codex` CLI, `codex-code-mode-host`, `codex-host` (Node.js extension host) ทำงานบน loopback `127.0.0.1:45197` |
| **Bionic userspace** | `ce-box` และ Bionic Linux userspace ที่ `/data/user/0/com.ce.ide/files/usr` (ไม่ใช้ PRoot) |
| **MCP Marketplace** | ติดตั้ง/เปิด-ปิด native ARM64 MCP plugins จากในหน้า Settings → MCP Servers (แคตตาล็อกโหลดจาก repo นี้) |
| **OTA updater** | เช็ค release ใหม่จาก GitHub repo นี้, ตรวจ signer certificate ก่อนติดตั้งทับ (ข้อมูล/login เดิมยังอยู่) |

## ทำงานอย่างไร

1. เปิดแอป → `MainActivity` ตรวจ native guard (`NativeGuard.verify`) ก่อน ถ้าไม่ผ่านจะแสดง dialog และปิดแอป
2. `CoreServerService` ตรวจ/แตก runtime และ start `codex-host` ที่พอร์ต loopback `45197` (มี token/cookie auth)
3. WebView โหลด UI ผ่าน local loopback และคุยกับ core ผ่าน HTTP / WebSocket / Code Mode
4. ผู้ใช้แชตหรือสั่งงาน Codex กับไฟล์ใน workspace (`/storage/emulated/0/Documents/Codex`) และติดตั้ง MCP plugin ได้ทันที
5. อัปเดตผ่าน OTA ได้จากในแอป: ดาวน์โหลด APK ใหม่ → ตรวจ signer cert กับ pinned digest → ติดตั้งทับ

## ความปลอดภัย (Hardened build)

- **R8** ย่อ/obfuscate คลาส Java (คงชื่อ Manifest components, `@JavascriptInterface` และคลาส JNI ตามจำเป็น)
- **`lib/arm64-v8a/libspectre.so`** (Rust): pinned release certificate SHA-256 `c0c57a37...574f4d`, ตรวจ `TracerPid` และ Frida/Gadget agents, route OTA/plugin ไม่อยู่เป็น plaintext ใน DEX
- **APK signing:** ทุก release เซ็นด้วย SpectreWareZ release key เดียวกัน (`CN=SpectreWareZ`) — อัปเดตทับรุ่นเก่าได้โดยข้อมูลเดิมอยู่ครบ
- **OTA:** ต้องเป็น APK ที่ signer ตรงกับ pinned certificate เท่านั้น

## ช่องทาง Release

- **Stable:** [ล่าสุด](https://github.com/SpectreWareZ/codex-android-releases/releases/latest) — เครื่องที่ติดตั้ง stable จะได้รับผ่าน OTA
- **Beta:** ดูที่หน้า [Releases](https://github.com/SpectreWareZ/codex-android-releases/releases) (tag ที่ลงท้าย `-beta` จะเป็น pre-release) — ต้องโหลดและติดตั้งเอง; stable OTA ไม่เสิร์ฟ beta
- แต่ละ release มี `Codex-v<version>.apk` และ `Codex-v<version>.apk.sha256`

## Requirements

- Android 9.0+ (API 28+)
- อุปกรณ์ ARM64 (`arm64-v8a`)
- พื้นที่ว่างอย่างน้อย ~1.2 GB สำหรับ APK + runtime ที่แตกออกมา
- บัญชี OpenAI (ChatGPT / GitHub Copilot / OpenAI API key) สำหรับใช้งาน

## Install

1. ดาวน์โหลด `Codex-v*.apk` จากหน้า Releases (stable หรือ beta ตามต้องการ)
2. อนุญาตให้ติดตั้งจาก browser/file manager เมื่อระบบถาม
3. ติดตั้งและเปิด **Codex**
4. Sign in ด้วย ChatGPT, GitHub Copilot หรือ OpenAI API key

Build ถูกสร้างและเซ็นอัตโนมัติโดย GitHub Actions จาก private source repository `SpectreWareZ/codex-android` — repo นี้ไม่มี source code

## MCP Plugins

Plugin archives ถูก mirror ไว้ที่ `plugins/<id>/<id>.zip` และอ้างอิงจากแคตตาล็อก plugin ในแอป

## Credits & License

Based on **Codex for Android** by [Yhoanes](https://github.com/Yhoanes/codex-android). Original license, NOTICE, and attribution are retained in `LICENSE` and `NOTICE` as required. Modified edition and public release builds maintained by **SpectreWareZ**.

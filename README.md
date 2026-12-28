# Codex for Android — SpectreWareZ Edition

**แอปนี้ฟรี** — ดาวน์โหลด ติดตั้ง และใช้งานได้โดยไม่มีค่าใช้จ่าย

หน้านี้คือหน้า Releases สำหรับดาวน์โหลดไฟล์ติดตั้ง **Codex for Android — SpectreWareZ Edition** (`com.ce.ide`) เป็นแอป Android ARM64 ที่เอา OpenAI Codex มารันบนมือถือโดยตรง ไฟล์ที่ให้โหลดคือ APK ที่เซ็นแล้ว, checksum (`.sha256`) และไฟล์ MCP plugins ที่ใช้ในแอป

## แอปนี้คืออะไร

**Codex for Android** คือแอป Android แบบ standalone ที่รวม **OpenAI Codex CLI** (`codex`) กับ **UI ของ VS Code extension `openai.chatgpt`** ไว้ในตัว และรันบนมือถือ ARM64 โดยตรง

- ไม่ต้องใช้ Termux, PRoot, Electron หรือต่อคอม
- เปิดแอปแล้วแชต/สั่งงาน Codex ได้ทันที ทั้งอ่าน-เขียนไฟล์ใน workspace, รันคำสั่งใน Bionic userspace, ใช้ Git, และติดตั้ง MCP plugins
- ใช้บัญชี OpenAI ของผู้ใช้เอง (ChatGPT / GitHub Copilot / API key) — ไม่ใช่แอปทางการของ OpenAI
- ต่อยอดจาก **Codex for Android** ของ [Yhoanes](https://github.com/Yhoanes/codex-android) — ปรับปรุงและดูแล build โดย **SpectreWareZ**

## สิ่งที่ทำได้ในแอป

- แชตกับ Codex และทำงานกับโปรเจกต์ในเครื่อง (`/storage/emulated/0/Documents/Codex`)
- เลือก/สร้างโฟลเดอร์งานจากแถบ composer ของแอป
- ใช้ Git (git 2.98.0 มาพร้อมแอป) และเครื่องมือใน Bionic userspace ผ่าน `ce-box`
- ติดตั้ง/เปิด-ปิด **Native ARM64 MCP Plugins** จากในหน้า Settings → MCP Servers
- อัปเดตแอปผ่าน OTA ในหน้า Settings → General → Check for updates
- UI ของ Codex รองรับหลายภาษาตาม system locale (รวมไทยและ Arabic RTL)

## ข้างในแอปมีอะไร

| ส่วน | รายละเอียด |
| :--- | :--- |
| **Android host (Java)** | `MainActivity` / `LauncherDarkActivity`, `CoreServerService`, WebView shell, bridge ให้ JS คุยกับ Android, ตัวจัดการ runtime, OTA updater |
| **Native guard (`libspectre.so`)** | Rust crate (`spectre-guard`) ตรวจ signing certificate ของ APK, ปฏิเสธ traced process / Frida, เก็บ route OTA/plugin แบบ XOR ใน native |
| **Web UI** | UI ของ Codex รันใน WebView (`webview-bundle.pak`) |
| **Codex core** | `codex` CLI, `codex-code-mode-host`, `codex-host` (Node.js extension host) ทำงานบน loopback `127.0.0.1:45197` |
| **Bionic userspace** | `ce-box`, `pkg`, `bash`, `rg`, `git` และเครื่องมือ ARM64 ที่ `/data/user/0/com.ce.ide/files/usr` (ไม่ใช้ PRoot) |
| **MCP Marketplace** | ติดตั้ง/เปิด-ปิด native ARM64 MCP plugins (แคตตาล็อกโหลดจาก repo นี้) |
| **OTA updater** | เช็ค release ใหม่, ตรวจ signer certificate ก่อนติดตั้งทับ (ข้อมูล/login เดิมยังอยู่) |

## วิธีติดตั้ง

1. เปิดหน้า [Releases](https://github.com/SpectreWareZ/codex-android-releases/releases) แล้วดาวน์โหลดไฟล์ `Codex-v<version>.apk`
2. เปิดไฟล์ APK แล้วอนุญาตให้ติดตั้งจาก browser/file manager เมื่อระบบถาม
3. เปิดแอป **Codex**
4. Sign in ด้วย ChatGPT, GitHub Copilot หรือ OpenAI API key

## ความต้องการของเครื่อง

- Android 9.0+ (API 28+)
- อุปกรณ์ ARM64 (`arm64-v8a`)
- พื้นที่ว่างอย่างน้อย ~1.2 GB สำหรับ APK + runtime ที่แตกออกมา
- บัญชี OpenAI (ChatGPT / GitHub Copilot / OpenAI API key) สำหรับใช้งาน

## ช่องทาง Release

- **Stable:** [ล่าสุด](https://github.com/SpectreWareZ/codex-android-releases/releases/latest) — เครื่องที่ติดตั้ง stable จะได้รับผ่าน OTA
- **Beta:** ดูที่หน้า [Releases](https://github.com/SpectreWareZ/codex-android-releases/releases) (tag ที่ลงท้าย `-beta` จะเป็น pre-release) — ต้องโหลดและติดตั้งเอง; stable OTA ไม่เสิร์ฟ beta
- แต่ละ release มี `Codex-v<version>.apk` และ `Codex-v<version>.apk.sha256`

## MCP Plugins

Plugin archives ถูก mirror ไว้ที่ `plugins/<id>/<id>.zip` และอ้างอิงจากแคตตาล็อก plugin ในแอป

## Credits & License

Based on **Codex for Android** by [Yhoanes](https://github.com/Yhoanes/codex-android). Original license, NOTICE, and attribution are retained in `LICENSE` and `NOTICE` as required. Modified edition maintained by **SpectreWareZ**. แอปนี้แจกฟรีสำหรับใช้งานตามเงื่อนไขใน `LICENSE` — ไม่ได้มีไว้เพื่อขาย.

Build ถูกสร้างและเซ็นอัตโนมัติโดย GitHub Actions จาก source repository `SpectreWareZ/codex-android` — repo นี้ไม่มี source code

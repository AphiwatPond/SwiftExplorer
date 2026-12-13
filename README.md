<div align="center">
  <img src="assets/cover-banner.jpg" alt="SwiftExplorer — Ultra-Fast File Explorer for Windows 10 & 11" width="100%" />

  <br /><br />

  ![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0EA5E9?style=for-the-badge&logo=windows&logoColor=white)
  ![Engine](https://img.shields.io/badge/Engine-Rust%20%2B%20Tauri%20v2-F59E0B?style=for-the-badge&logo=rust&logoColor=white)
  ![Release](https://img.shields.io/badge/Release-v0.6.0%20AI%20%2B%20Turbo%20Archive-10B981?style=for-the-badge)
  ![Privacy](https://img.shields.io/badge/Privacy-Local%20First%20%26%20DPAPI%20Vault-334155?style=for-the-badge)

  <br />

  ### ⚡ โปรแกรมจัดการไฟล์ความเร็วสูงสำหรับ Windows 10 & 11
  หน้าตาและการใช้งานคุ้นเคยเหมือน Windows Explorer + WinRAR แต่ขับเคลื่อนด้วย **Rust Multi-Core + Win32 Kernel API** เพื่อความเร็วระดับเสี้ยววินาทีและไม่ค้างแม้ไฟล์นับหมื่น

  <br />

  <a href="https://github.com/AphiwatPond/SwiftExplorer/releases/latest">
    <img src="https://img.shields.io/badge/⬇%20DOWNLOAD%20LATEST%20RELEASE-v0.6.0%20(Windows%2064--bit)-0EA5E9?style=for-the-badge" alt="Download SwiftExplorer" height="36" />
  </a>
</div>

<br />

> 🔒 **หมายเหตุ:** Repository นี้สำหรับดาวน์โหลดตัวติดตั้งและโปรแกรมใช้งานจริงเท่านั้น (Binary Release Only) — ซอร์สโค้ดถูกเก็บเป็นส่วนตัวโดยผู้พัฒนา

---

## 📥 ดาวน์โหลด (Download — Windows 10 / 11 64-bit)

ไปที่หน้า **[Releases ล่าสุด (Latest Release)](https://github.com/AphiwatPond/SwiftExplorer/releases/latest)** และเลือกโหลดได้ 2 แบบ:

1. **ตัวติดตั้ง (แนะนำ):** `SwiftExplorer_0.6.0_x64-setup.exe` (~2.3 MB)
   - ติดตั้งอัตโนมัติ สร้างทางลัด Start Menu / Desktop พร้อมไอคอนคมชัด และติดตั้ง WebView2 ให้อัตโนมัติสำหรับเครื่อง Windows 10 ที่ยังไม่มี (ไม่ต้องลง C++, Rust หรือ Node.js เพิ่ม)
2. **แบบพกพา (Portable):** `SwiftExplorer-Portable-x64.exe` (~6.9 MB)
   - ไม่ต้องติดตั้ง ดับเบิลคลิกเปิดใช้งานได้ทันที ไม่มีไฟล์ขยะตกค้าง

*(หากขึ้นหน้าต่าง Windows SmartScreen เนื่องจากยังไม่ได้ซื้อใบรับรองดิจิทัล ให้กด **More info** → **Run anyway**)*

---

## 🖼️ ตัวอย่างหน้าตาโปรแกรม (Dual-Pane & Multi-Tab)

<div align="center">
  <img src="assets/dual-pane-showcase.png" alt="SwiftExplorer — Dual-Pane, Multi-Tab & Drag-and-Drop Workflow" width="100%" />
</div>

---

## 🆕 มีอะไรใหม่ใน v0.6.0

- **⚡ บีบอัดไฟล์เร็วกว่าเดิมสูงสุด 1.91 เท่า + กราฟความเร็วสดสไตล์ Windows 11:**
  - เครื่องยนต์บีบอัด **Smart Single-Pass** เต็มสปีด SSD/Multi-Core (ทดสอบจริงโฟลเดอร์ **19.9 GB** เสร็จใน **2 นาที 17 วินาที** เทียบกับ Windows 11 + WinRAR ที่ใช้ **4 นาที 21 วินาที**)
  - แสดงกราฟความเร็ว `MB/s`, `%`, และเวลาที่เหลือ (`ETA`) แบบเรียลไทม์ ทำงานเบื้องหลังได้โดยไม่ต้องรอค้าง (กดย่อ/ขยาย หรือกดยกเลิก `X` ได้ทันที)
  - รองรับการแตกไฟล์ที่ใส่รหัสผ่าน (Extract Password Modal) และเปิดไฟล์ `.zip` / `.rar` / `.7z` ที่มีชื่อภาษาไทยได้ทันทีโดยไม่ติด Error ของ Windows
- **🤖 Swift AI Assistant (BYOK — ปลอดภัยระดับระบบ):**
  - พิมพ์สั่งงานภาษาไทย/อังกฤษให้ช่วยจัดระเบียบไฟล์, ตั้งชื่อใหม่, ค้นหา, หรือสรุปเนื้อหาในโฟลเดอร์ พร้อมแสดงขั้นตอนการทำงานแบบเรียลไทม์
  - ใส่ API Key ของตัวเอง (Google Gemini — แนะนำรุ่น `gemini-3.5-flash-lite` ตอบไวเสถียร) เก็บเข้ารหัสใน **Windows DPAPI Vault** (`store: false`) พร้อม Path Jail และตัวบล็อกไฟล์ลับ ไม่ส่งเนื้อหาไฟล์โดยไม่ได้รับอนุญาต
- **🛡️ สแกนไวรัสในตัว (Microsoft Defender):**
  - คลิกขวาหรือสั่งผ่าน Swift AI ให้สแกนไวรัสไฟล์/โฟลเดอร์ผ่าน Windows Defender ได้ทันทีจากในโปรแกรม
- **🚀 Zero-Black-Flash & Instant Wake (~15–25 ms):**
  - เปิดโปรแกรมเรียบเนียนไร้จอดำกระพริบ และปลุกจาก System Tray ขึ้นมาใช้งานทันทีในเสี้ยววินาทีผ่าน Win32 Kernel Named Event
- **🌐 รองรับภาษาไทย / อังกฤษ อัตโนมัติ (Auto TH / EN):**
  - ตรวจจับภาษาตามระบบ Windows อัตโนมัติ พร้อมปุ่มสลับภาษา `TH / EN` บนแถบเครื่องมือ
- **📦 เมนูสร้างไฟล์ (New) & บีบอัด (7-Zip / WinRAR) อัจฉริยะ:**
  - ตรวจจับโปรแกรมที่ติดตั้งจริงในเครื่องแต่ละคนอัตโนมัติ (เช่น Word, Excel, PowerPoint, WinRAR, 7-Zip) แยกเมนูให้ชัดเจน ไม่ขึ้นเมนูที่เครื่องไม่มี

---

## ✨ จุดเด่นหลักทั้งหมด

- **🔄 อัปเดตอัตโนมัติแบบ 1-Click ไร้หน้าต่าง Uninstall (ใหม่ใน v0.5.1!):**
  - แถบดาวน์โหลดธีมปกโปรแกรม (**Gunmetal + Gold + Electric Cyan** พร้อมโลโก้สายฟ้าเรืองแสงตรงกลาง) แสดงความเร็ว `MB/s` และ `%` แบบเรียลไทม์
  - โหลดเสร็จขึ้นแจ้งเตือนถามทันทีว่าจะ **รีสตาร์ทเลย** หรือ **ไว้ทีหลัง** พร้อมนับถอยหลังอัตโนมัติ **15 วินาที** — กดรีสตาร์ทแล้วอัปเดตทับเงียบๆ (`/S /UPDATE /R`) เปิดเวอร์ชันใหม่เองทันทีโดยข้อมูลและการตั้งค่าอยู่ครบ!
- **🚀 Extreme Speed Architecture (v0.5.0):**
  - **Rust Parallel Startup Bundle + L2 Disk Icon Cache:** Rust พรีโหลดข้อมูลเปิดแอปทั้งหมดขนานกันตั้งแต่วินาทีที่เปิด `.exe` แล้วส่งรวบใน 1 IPC พร้อมแคชไอคอนลงดิสก์ เปิดโปรแกรมรอบถัดไปเด้งครบแทบทันที 0 ms
  - **Instant Wake System Tray (~30 ms):** ตัวเลือกใน Settings ซ่อนโปรแกรมไว้ใน System Tray เบาๆ กดเรียกกลับมาใช้งานได้ทันทีเหมือนสลับหน้าต่าง
  - **Instant Drive-Wide File Indexer (< 10 ms สไตล์ Everything):** สร้างดัชนีไฟล์ทุกไดรฟ์ในพื้นหลังแบบประหยัด RAM พิมพ์ค้นหาหลายคำ (เช่น `report 2026`) จากหน้า `This PC` หรือโฟลเดอร์ใดก็ได้ โผล่ผลลัพธ์ทันทีในเสี้ยววินาที
  - **Compact Binary IPC (`SWF1`):** ส่งรายการไฟล์ข้าม Rust → UI แบบ Binary แทน JSON ลดขนาดข้อมูลลง ~75% และตัด `JSON.parse` ให้โฟลเดอร์ที่มีไฟล์ 20,000–100,000 ไฟล์เปิดและเลื่อนลื่นปรี๊ด
  - **Win32 Kernel `CopyFile2` (`COPY_FILE_NO_BUFFERING`):** ก๊อปไฟล์ใหญ่ระดับ **10–100 GB** เต็มสปีด NVMe/SSD โดยไม่กิน Windows RAM Cache ทำให้เล่นเกมหรือดูวิดีโอไปพร้อมกันได้ไม่กระตุก
- **⚡ โหลดโฟลเดอร์ & ย้ายไฟล์ระดับเสี้ยววินาที (Win32 Kernel API):**
  - โหลดโฟลเดอร์ผ่าน Win32 `FindFirstFileExW (LARGE_FETCH)` + 0ms RAM Cache + Hover Prefetch (เฉลี่ย **< 1 ms**)
  - Virtual Scrolling ลื่นไหลทั้งโหมด **List** และ **Grid**
  - คัดลอกและย้ายไฟล์ข้ามไดรฟ์แบบ Multi-Threaded พร้อมแถบความคืบหน้า (`%`, `MB/s`, เวลาที่เหลือ, ปุ่ม Cancel)
  - ย้ายไฟล์ในไดรฟ์เดียวกันระดับ **< 1 ms** (O(1) NTFS Atomic Rename)
- **🎯 ฟีเจอร์ครบเหมือน Windows Explorer 100%:**
  - **คลุมดำเลือกหลายไฟล์ (Marquee Selection):** ลากเมาส์คลุมเลือกหลายไฟล์พร้อมกันได้ทั้ง List และ Grid พร้อมเลื่อนจออัตโนมัติเมื่อลากชนขอบ รองรับ Virtual Scrolling ไฟล์เป็นหมื่น + `Ctrl`/`Shift`/`Esc`
  - **กระพริบยืนยันตอน Refresh + ดับเบิ้ลคลิกชัวร์ 100%:** กด `F5`/ปุ่ม Refresh แล้วกระพริบให้เห็นชัดว่ารีจริง และดับเบิ้ลคลิกเปิดไฟล์/โฟลเดอร์ได้ทุกจุดรวมถึงในหน้า Storage & Apps Analyzer
  - **ปุ่มข้างเมาส์ + คีย์บอร์ดเต็มรูปแบบ:** ปุ่มเมาส์ Back/Forward, ลูกศร 2 มิติ (`Shift+Arrow` เลือกช่วง), Type-ahead พิมพ์ชื่อไฟล์กระโดดหาทันที, `Ctrl+Shift+C` ก๊อปพาธ
  - **Address Bar พิมพ์พาธตรงๆ + Autocomplete:** รองรับ `%appdata%`, `%temp%`, `%userprofile%`, `~`, `Recycle Bin` พร้อมแนะนำโฟลเดอร์อัตโนมัติ
  - **หน้าต่างจัดการไฟล์ชื่อซ้ำ (Conflict Dialog):** ถาม **Replace / Skip / Keep both** พร้อมเทียบขนาด-วันที่และติ๊ก *"ใช้กับทุกไฟล์ที่เหลือ"* (Replace บน Move ส่งไฟล์เก่าลง Recycle Bin อย่างปลอดภัย ไม่ลบถาวร)
  - **เมนู "New" สร้างไฟล์หลายชนิด + ถังขยะ (Recycle Bin) ใน Sidebar + Quick Preview (`Spacebar`):** สร้าง Folder / `.txt` / `.md` / `.json` / `.bat` / `.ps1`, เปิด/กู้คืน/ล้าง Recycle Bin ได้ในแอป, กด `Spacebar` พรีวิวรูป/วิดีโอ/เสียง/PDF/โค้ดได้เต็มตา และ **Session Restore** จำขนาดหน้าต่าง/Dual-Pane/โฟลเดอร์ล่าสุดอัตโนมัติ
- **🖱️ Drag & Drop เต็มรูปแบบ:**
  - ลากวางไฟล์ข้ามโฟลเดอร์, ข้ามฝั่ง Dual-Pane, และโยนลง Quick Access / Drive บนแถบซ้ายได้ทันที (กด `Ctrl` ค้างเพื่อ Copy)
  - ลากไฟล์จากภายนอก (Desktop / Explorer / Chrome) เข้ามาวางในโปรแกรม หรือ **ลากไฟล์ออกจาก SwiftExplorer ไปโยนใส่ LINE, Discord, Chrome, Photoshop, CapCut** ได้ทันทีผ่าน Windows OLE `SHDoDragDrop`
- **📊 Storage & Installed Apps Analyzer (อัปเกรดใน v0.3.1!):**
  - แสดง **โปรแกรมที่ติดตั้งทั้งหมดไว้ด้านบนสุด** พร้อมไอคอนจริงและขนาดพื้นที่จริง (คำนวณหลายคอร์ให้โปรแกรมที่ไม่ระบุขนาด) + ปุ่มเปิดโฟลเดอร์ติดตั้งและ Manage/Uninstall
  - ด้านล่างสแกนขนาดทุกโฟลเดอร์และไฟล์ทั้งหมดด้วย Rust Multi-Core พร้อมแท็บ **Top Largest Files** และปุ่มสลับสแกนทั้งไดรฟ์ (`C:\`, `D:\`) ในคลิกเดียว
- **🔄 แถบหัวหน้าต่างคลีนสุดๆ + ฟอนต์มาตรฐาน Windows & ไอคอนคมชัด (อัปเดตใน v0.5.4!):**
  - แถบบนมุมขวาซ่อนปุ่มอัปเดตเมื่อเป็นเวอร์ชันล่าสุด ให้หน้าต่างโล่งคลีน และจะแสดงปุ่ม **`Update`** เฉพาะตอนที่มีเวอร์ชันใหม่พร้อมอัปเดตจริง (เช็กอัปเดตเองได้ตลอดเวลาใน Settings)
  - ฟอนต์ระบบมาตรฐาน Windows 11/10 แยกตามจุดใช้งาน (`Segoe UI Variable Display / Text / Small` + `Leelawadee UI` + `Cascadia Mono`) และไอคอนระบบคมชัดระดับ HiDPI (48px / 256px) พร้อมกรองเมนู BitLocker ที่ไม่ใช้งานออกอัตโนมัติ
  - กด **`Ctrl+Z`** ย้อนกลับ Rename / Move / Copy / New Folder + ปุ่มกรองค้นหาเร็ว (`Images`, `Videos`, `Documents`, `Archives`, `Code`, `> 50 MB`) + ปักหมุด Quick Access + ลากปรับความกว้างคอลัมน์ใน List View + หน้า Settings
- **🔌 เชื่อมต่อกับ Windows & แอปภายนอกอัตโนมัติ:**
  - **System Clipboard (`CF_HDROP`)**: กด `Ctrl+C` / `Ctrl+X` / `Ctrl+V` ก๊อปและวางไฟล์ข้ามไปมาระหว่าง SwiftExplorer กับ LINE, Discord, Chrome, Photoshop, หน้าจอ Desktop และ Windows Explorer ได้ทันที
  - **Real-Time Auto-Refresh**: โหลดหรือแก้ไขไฟล์จากแอปอื่น หน้าต่างอัปเดตให้เองอัตโนมัติทันที (ใช้ `ReadDirectoryChangesW` กิน CPU 0% ตอนว่าง)
  - **Auto External App Menu**: ดึงเมนู **Open with ▸** และเมนูแอปที่ติดตั้งในเครื่องจาก Windows Registry อัตโนมัติพร้อมไอคอนจริง + หน้าต่าง **Properties (`Alt+Enter`)** และ **Show more options (`Shift+คลิกขวา`)** ทั้งบนไฟล์ โฟลเดอร์ ไดรฟ์ และ Quick Access
- **🖼️ ภาพคมชัดระดับ HiDPI & Thumbnail เบาเครื่อง:**
  - ไอคอนจริง Windows ระดับ **256×256 (`SHIL_JUMBO`)** คมกริบไม่แตก
  - **Thumbnail รูปภาพ / วิดีโอ / PDF / PSD / RAW** ผ่าน Windows Shell Cache (`IShellItemImageFactory`) พร้อมคุมโหลดสูงสุด 4 เธรดและจำกัด RAM Cache 24 MB ให้เครื่องเบาและลื่นตลอดเวลา
  - พรีวิวรูปภาพคมชัด + กด **`Spacebar`** เปิดภาพใหญ่เต็มจอ (Quick Lightbox) และคลิกเล่นพรีวิววิดีโอได้ทันทีในแถบขวา
- **🖥️ เชื่อมต่อไฟล์เครื่องของผู้ใช้แต่ละคนอัตโนมัติ 100%:**
  - ตรวจจับไดรฟ์ทั้งหมด (`C:`, `D:`, USB, Network Drive) และโฟลเดอร์ Quick Access ของแต่ละเครื่องโดยอัตโนมัติ
  - ทำงานแบบ **Offline 100%** ไม่มีส่งข้อมูลไฟล์ออกนอกเครื่อง
- **🎨 เหมือน Windows Explorer + WinRAR ในธีมมืดคลีนๆ (`#121212` / `#18181B`):**
  - มี **Tab Bar** แบบ Windows 11 (`Ctrl+T`, `Ctrl+W`, คลิกเมาส์กลางเปิดแท็บใหม่) และหน้า **This PC**
  - แบ่ง 2 หน้าต่าง (**Dual-Pane Split View** — `Ctrl+\`) พร้อมปุ่ม Copy ข้ามฝั่ง
  - **WinRAR / Archive Tool** ทั้งบนแถบเครื่องมือ (`WinRAR ▾`) และคลิกขวา (`WinRAR ▸`) สำหรับอัดไฟล์ `.rar` / `.zip` / `.7z` / `.tar.gz` และแตกไฟล์ `Extract Here` / `Extract to Folder`
- **♻️ ปลอดภัยเสมอ:** ปุ่มลบ (`Delete`) ส่งไฟล์ลง **Windows Recycle Bin** เท่านั้น ไม่ลบถาวร และดัก Error โฟลเดอร์ที่ไม่มีสิทธิ์เข้าถึงไม่ให้โปรแกรมเด้งหลุด

---

## ⌨️ คีย์ลัดที่ใช้ได้เหมือน Windows Explorer

| คีย์ลัด | คำสั่ง |
|---|---|
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | คัดลอก / ตัด / วาง (เชื่อม System Clipboard ข้ามแอปอื่นได้) |
| `Ctrl+Z` | ย้อนกลับคำสั่งล่าสุด (Undo Rename / Move / Copy / New Folder) |
| `Alt+Enter` | เปิดหน้าต่าง Properties ของ Windows |
| `Spacebar` | เปิด / ปิด Quick Preview เต็มจอ (รูป / วิดีโอ / เสียง / PDF / โค้ด / Text + ลูกศรซ้าย-ขวาเลื่อนไฟล์) |
| `Ctrl+Shift+C` | คัดลอก Path ของไฟล์หรือโฟลเดอร์ที่เลือก |
| `ปุ่มข้างเมาส์ (Back / Forward)` | ย้อนกลับ / ไปหน้าโฟลเดอร์ทันที |
| `Shift+คลิกขวา` | เปิดเมนูคลิกขวาแบบเต็มของ Windows Shell ทันที |
| `F2` | เปลี่ยนชื่อไฟล์ (เลือกเฉพาะชื่อไม่คลุมนามสกุล) |
| `Delete` | ลบลง Recycle Bin |
| `Ctrl+Shift+N` | สร้างโฟลเดอร์ใหม่ |
| `Ctrl+T` / `Ctrl+W` / `Ctrl+Tab` | เปิด / ปิด / สลับแท็บ |
| `Ctrl+\` | เปิด / ปิดแบ่ง 2 หน้าต่าง (Dual-Pane) |
| `Alt+P` | เปิด / ปิดแถบพรีวิวและข้อมูลไฟล์ด้านขวา |
| `Ctrl+F` / `F3` | ค้นหาไฟล์ |
| `Ctrl+L` / `Alt+D` | พิมพ์หรือวาง Path |
| `Alt+Left` / `Alt+Right` / `Alt+Up` / `Backspace` | ย้อนกลับ / ไปหน้า / ขึ้นโฟลเดอร์แม่ |
| `F5` | รีเฟรช |

---

## 💻 ความต้องการของระบบ
- **OS:** Windows 10 (64-bit) หรือ Windows 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 (ติดตั้งมาพร้อม Windows 11 แล้ว และตัวติดตั้งจะลงให้อัตโนมัติบน Windows 10)

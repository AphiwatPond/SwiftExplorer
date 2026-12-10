# ⚡ SwiftExplorer — Ultra-Fast File Explorer for Windows 10 & 11

**SwiftExplorer** คือโปรแกรมจัดการไฟล์สำหรับ **Windows 10 และ Windows 11** ที่ออกแบบให้หน้าตาและการใช้งานคุ้นเคยเหมือน Windows Explorer + WinRAR แต่สร้างด้วย **Rust + Tauri v2** เพื่อให้ทุกอย่างทำงานเร็วสุดขีด ไม่ค้างแม้เปิดโฟลเดอร์ที่มีไฟล์หลายหมื่นไฟล์

> 🔒 **หมายเหตุ:** Repository นี้สำหรับดาวน์โหลดตัวติดตั้งและโปรแกรมใช้งานจริงเท่านั้น (Binary Release Only) — ซอร์สโค้ดถูกเก็บเป็นส่วนตัวโดยผู้พัฒนา

---

## 📥 ดาวน์โหลด (Download — Windows 10 / 11 64-bit)

ไปที่หน้า **[Releases ล่าสุด (Latest Release)](https://github.com/pangpond062331-ai/SwiftExplorer/releases/latest)** และเลือกโหลดได้ 2 แบบ:

1. **ตัวติดตั้ง (แนะนำ):** `SwiftExplorer_0.2.0_x64-setup.exe`
   - ติดตั้งอัตโนมัติ สร้างทางลัด Start Menu / Desktop และติดตั้ง WebView2 ให้อัตโนมัติสำหรับเครื่อง Windows 10 ที่ยังไม่มี
2. **แบบพกพา (Portable):** `SwiftExplorer-Portable-x64.exe`
   - ไม่ต้องติดตั้ง ดับเบิลคลิกเปิดใช้งานได้ทันที (ขนาดประมาณ 5 MB)

*(หากขึ้นหน้าต่าง Windows SmartScreen เนื่องจากยังไม่ได้ซื้อใบรับรองดิจิทัล ให้กด **More info** → **Run anyway**)*

---

## ✨ จุดเด่นหลัก

- **⚡ ความเร็วระดับสูงสุด (Rust Multi-Core + Win32 Kernel API):**
  - โหลดโฟลเดอร์ผ่าน Win32 `FindFirstFileExW (LARGE_FETCH)` + 0ms RAM Cache + Hover Prefetch
  - Virtual Scrolling ลื่นไหลทั้งโหมด **List** และ **Grid**
  - คัดลอกและย้ายไฟล์ข้ามไดรฟ์แบบ Multi-Threaded พร้อมแถบความคืบหน้า (`%`, `MB/s`, เวลาที่เหลือ, ปุ่ม Cancel)
  - ย้ายไฟล์ในไดรฟ์เดียวกันระดับ **< 1 ms** (O(1) NTFS Atomic Rename)
  - ค้นหาไฟล์แบบ **Instant Filter** (0ms) และ **Multi-Core Deep Search** ค้นหาโฟลเดอร์ย่อยครบทุก Core CPU
- **🖥️ เชื่อมต่อไฟล์เครื่องของผู้ใช้แต่ละคนอัตโนมัติ 100%:**
  - ตรวจจับไดรฟ์ทั้งหมด (`C:`, `D:`, USB, Network Drive) และโฟลเดอร์ Quick Access (`Desktop`, `Downloads`, `Documents`, `Pictures`, `Music`, `Videos`, `Home`) ของแต่ละเครื่องโดยอัตโนมัติ
  - ทำงานแบบ **Offline 100%** ไม่มีส่งข้อมูลไฟล์ออกนอกเครื่อง
- **🔌 เชื่อมต่อกับ Windows & แอปภายนอกอัตโนมัติ (ใหม่ใน v0.2.0!):**
  - **System Clipboard (`CF_HDROP`)**: กด `Ctrl+C` / `Ctrl+X` / `Ctrl+V` ก๊อปและวางไฟล์ข้ามไปมาระหว่าง SwiftExplorer กับ LINE, Discord, Chrome, Photoshop, หน้าจอ Desktop และ Windows Explorer ได้ทันที
  - **Real-Time Auto-Refresh**: โหลดหรือแก้ไขไฟล์จากแอปอื่น หน้าต่างอัปเดตให้เองอัตโนมัติทันที (ใช้ `ReadDirectoryChangesW` กิน CPU 0% ตอนว่าง)
  - **Auto External App Menu**: ดึงเมนู **Open with ▸** และเมนูแอปที่ติดตั้งในเครื่องจาก Windows Registry อัตโนมัติพร้อมไอคอนจริง (เช่น Word, VS Code, Git Bash, Notepad++ ฯลฯ) + หน้าต่าง **Properties (`Alt+Enter`)** และ **Show more options (`Shift+คลิกขวา`)** ของ Windows จริง
- **🖼️ ภาพคมชัดระดับ HiDPI & Thumbnail เบาเครื่อง (ใหม่ใน v0.2.0!):**
  - ไอคอนจริง Windows ระดับ **256×256 (`SHIL_JUMBO`)** คมกริบไม่แตก
  - **Thumbnail รูปภาพ / วิดีโอ / PDF / PSD / RAW** ผ่าน Windows Shell Cache (`IShellItemImageFactory`) พร้อมคุมโหลดสูงสุด 4 เธรดและจำกัด RAM Cache 24 MB ให้เครื่องเบาและลื่นตลอดเวลา
  - พรีวิวรูปภาพคมชัด + กด **`Spacebar`** เปิดภาพใหญ่เต็มจอ (Quick Lightbox) และคลิกเล่นพรีวิววิดีโอได้ทันทีในแถบขวา
- **🎨 เหมือน Windows Explorer + WinRAR ในธีมมืดคลีนๆ (`#121212` / `#18181B`):**
  - แสดง **ไอคอนจริงของ Windows** ทุกไฟล์ โฟลเดอร์ ชอร์ตคัต (`.lnk`/`.exe`) และไดรฟ์
  - มี **Tab Bar** แบบ Windows 11 (`Ctrl+T`, `Ctrl+W`, คลิกเมาส์กลางเปิดแท็บใหม่) และหน้า **This PC**
  - แบ่ง 2 หน้าต่าง (**Dual-Pane Split View** — `Ctrl+\`) พร้อมปุ่ม Copy ข้ามฝั่ง
  - แถบขวา (**Details & Preview** — `Alt+P`) พรีวิวรูปภาพ (คลิกซูมได้) และพรีวิวไฟล์ข้อความ/โค้ด
  - **WinRAR / Archive Tool** ทั้งบนแถบเครื่องมือ (`WinRAR ▾`) และคลิกขวา (`WinRAR ▸`) สำหรับอัดไฟล์ `.rar` / `.zip` / `.7z` / `.tar.gz` และแตกไฟล์ `Extract Here` / `Extract to Folder`
- **♻️ ปลอดภัยเสมอ:** ปุ่มลบ (`Delete`) ส่งไฟล์ลง **Windows Recycle Bin** เท่านั้น ไม่ลบถาวร และดัก Error โฟลเดอร์ที่ไม่มีสิทธิ์เข้าถึงไม่ให้โปรแกรมเด้งหลุด

---

## ⌨️ คีย์ลัดที่ใช้ได้เหมือน Windows Explorer

| คีย์ลัด | คำสั่ง |
|---|---|
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | คัดลอก / ตัด / วาง (เชื่อม System Clipboard ข้ามแอปอื่นได้) |
| `Alt+Enter` | เปิดหน้าต่าง Properties ของ Windows |
| `Spacebar` | เปิด / ปิดพรีวิวรูปภาพใหญ่เต็มจอ (Quick Lightbox) |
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

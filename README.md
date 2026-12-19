# GHOST Panal WebView Shell

โครงโปรเจกต์ Android WebView สำหรับหน้า UI Mockup **GHOST Panal** (รหัสผ่านเดโม: `GHOST-PANAL-4456`).

## สิ่งที่ต้องเติมเองก่อน Build APK
วางไฟล์ไอคอน PNG ของคุณลงในโฟลเดอร์ `app/src/main/res/` ตามขนาด:
- `mipmap-mdpi/ic_launcher_foreground.png`
- `mipmap-hdpi/ic_launcher_foreground.png`
- `mipmap-xhdpi/ic_launcher_foreground.png`
- `mipmap-xxhdpi/ic_launcher_foreground.png`
- `mipmap-xxxhdpi/ic_launcher_foreground.png`

## Build บน GitHub Actions
1. อัปโหลดโฟลเดอร์นี้ขึ้น Repo (สาขา `main`)
2. เข้าแท็บ **Actions** -> เลือก **Build Debug APK** -> กด **Run workflow**
3. โหลด artifact `ghost-panal-debug-apk`

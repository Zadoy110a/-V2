# KAIRO PACHINKO 3D (Game-Only Edition)

เกมปาจิงโกะ 3D สไตล์โรมัน — **เหลือเฉพาะตัวเกมล้วนๆ** ไม่มีระบบล็อกอิน ไม่มีระบบจัดการหลังบ้าน ไม่มีฐานข้อมูล/เซิร์ฟเวอร์ สามารถบิลด์เป็นไฟล์สแตติกไปวางบนเว็บเกมหรือฝัง `<iframe>` ได้ทันที

## คำสั่งใช้งาน

```bash
# ติดตั้งแพ็กเกจ (ครั้งแรก)
npm install

# เปิดโหมดพัฒนา (Dev Server)
npm run dev

# บิลด์ไฟล์เกมพร้อมใช้งาน (dist-game-only/ + kairo-pachinko-game-only.zip)
npm run build

# เปิดทดลองเล่นไฟล์ที่บิลด์แล้วบนเครื่อง (http://localhost:3001)
npm start
```

## นำไปฝังบนเว็บเกม

อัปโหลดไฟล์ทั้งหมดใน `dist-game-only/` (หรือแตกไฟล์ `kairo-pachinko-game-only.zip`) ไปวางบนโฮสต์หรือโฟลเดอร์ย่อยใดก็ได้ เช่น `/games/pachinko/` แล้วฝังด้วย `<iframe>`:

```html
<iframe
  src="/games/pachinko/index.html?credits=50000&hideTopup=1"
  style="width:100%; height:100vh; border:0; display:block;"
  allow="autoplay; fullscreen"
></iframe>
```

รองรับการเชื่อมกระเป๋าเครดิตกับเว็บหลักผ่าน `window.postMessage` (`KAIRO_SET_CREDITS`, `KAIRO_ADD_CREDITS`, `KAIRO_BET`, `KAIRO_RESULT`, `KAIRO_BALANCE`)

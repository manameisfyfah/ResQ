# ResQ — Emergency Assistance Prototype 🚨

**ResQ** เป็นโปรเจกต์ต้นแบบแอปช่วยเหลือเหตุฉุกเฉิน พัฒนาด้วย **Flutter** และ **Firebase** เพื่อรวมการแจ้งเหตุ SOS, ตำแหน่ง GPS, เครื่องมือช่วยเหลือครอบครัว และ AI chat ไว้ในที่เดียว

🌐 **ทดลองเว็บไซต์:** https://resq-emergency-2026-tt.web.app/

> ⚠️ **Prototype / Portfolio project:** ResQ ไม่ใช่ระบบรับแจ้งเหตุฉุกเฉินอย่างเป็นทางการ การส่ง SOS และการแจ้งเตือนอาจขึ้นอยู่กับการเชื่อมต่ออินเทอร์เน็ตและสิทธิ์ฐานข้อมูล ในเหตุฉุกเฉินจริงควรติดต่อหน่วยฉุกเฉินโดยตรง

## Features

- 🚨 **SOS** — กระบวนการรายงานเหตุฉุกเฉินและสถานะดำเนินการ
- 📍 **GPS & Maps** — แสดงตำแหน่งและแหล่งช่วยเหลือใกล้เคียง
- 🤖 **ResQ AI** — ผู้ช่วยสนทนาผ่าน Firebase AI Logic
- 👨‍👩‍👧‍👦 **Family Contacts** — การจัดการสมาชิกครอบครัวและข้อมูลผู้ติดต่อฉุกเฉิน
- 📝 **Incident History** — หน้าประวัติเหตุและการแจ้งเตือน
- 📱 **Cross-platform** — พัฒนาด้วย Flutter โดยมีเวอร์ชันเว็บสำหรับสาธิต

## Tech stack

**Dart • Flutter • Firebase • Cloud Firestore • Firebase App Check • Firebase AI Logic • Geolocator • flutter_map**

## Live demo

**[Open ResQ](https://resq-emergency-2026-tt.web.app/)**

โปรดอนุญาตการเข้าถึงตำแหน่งเมื่อทดสอบฟีเจอร์ GPS ฟังก์ชันบางส่วนอาจต้องใช้ Firebase App Check หรือกฎ Firestore ที่กำหนดสิทธิ์อย่างเหมาะสม

## Local development

For the full Flutter project (source upload pending):

```powershell
flutter pub get
flutter run -d chrome
```

## Source publishing status

🚧 **In progress:** Repository documentation is published first. The complete Flutter source from the original project has **not yet been uploaded**. Do not treat the repository as a fully clonable Flutter app at this stage.

## Security notes

This application may handle sensitive emergency and location information. Never commit private credentials, user data, browser profiles or service-account keys; protect Firestore with appropriate Security Rules and use App Check.

---

**ResQ • Built as a personal portfolio project** ❤️

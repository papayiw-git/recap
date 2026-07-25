# Recap: จดงานเพื่อ Stand-up

[English](README.md) | [ภาษาไทย](README.th.md)

Recap คือ prototype เว็บแอปที่ทำงานได้จริงสำหรับจดงานสั้น ๆ ระหว่างวัน แล้วประกอบเป็นสรุป stand-up ให้พร้อมรายงาน โดยแยกเป็น Yesterday, Today และ Blockers

Repository: https://github.com/papayiw-git/recap  
Release: https://github.com/papayiw-git/recap/releases/tag/v0.1.0

> สถานะ: functional prototype ไฟล์ `Recap.dc.html` และ `Recap Direction B.dc.html` เป็นแอป single-flow ที่ทำงานได้จริงทั้งคู่ ส่วน `Recap Frames.dc.html` เป็นไฟล์ presentation สำหรับดู state หลักและส่งต่อทีม

## ภาพประกอบ

![Recap design overview](screenshots/recap-design-overview.png)

| แบบ A | แบบ B |
| --- | --- |
| ![Recap แบบ A](screenshots/recap-direction-a-th.png) | ![Recap แบบ B](screenshots/recap-direction-b-th.png) |

## ไฟล์ที่ส่งมอบ

| ไฟล์ | ใช้ทำอะไร | จำเป็นต่อการรัน |
| --- | --- | --- |
| `Recap.dc.html` | แบบ A แอปที่ทำงานได้จริง มี sidebar navigation, quick capture, summary, history, empty และ error state | ใช่ |
| `Recap Direction B.dc.html` | แบบ B แอปที่ทำงานได้จริง มี top-tab navigation, layout เน้นรายงาน, preview แบบ LINE และ logic หลักเดียวกัน | ไม่บังคับ |
| `Recap Frames.dc.html` | presentation overview ของ state หลัก สำหรับ design review และ handoff | ไม่บังคับ |
| `support.js` | runtime สำหรับเปิดไฟล์ `.dc.html` ต้องอยู่ในโฟลเดอร์เดียวกัน | ใช่ |
| `README.md` / `README.th.md` | เอกสารภาษาอังกฤษและภาษาไทย | ไม่ |

## ฟีเจอร์หลัก

- จด note สั้น ๆ พร้อมข้อความ สถานะ และ project ที่เกี่ยวข้อง
- เลือกสถานะ Done, In progress, Blocked และ Up next
- สร้างสรุป stand-up จาก note โดยอัตโนมัติ
- คัดลอกสรุป ดาวน์โหลดเป็น `.txt` หรือใช้ flow ส่งเข้า LINE แบบจำลอง
- ค้นหาและดูประวัติ note ที่จัดกลุ่มตามวัน
- สลับภาษาไทยและอังกฤษได้ โดยบันทึกค่าที่เลือกไว้ใน `localStorage`

## วิธีรัน

1. เก็บไฟล์ `.dc.html` และ `support.js` ไว้ในโฟลเดอร์เดียวกัน
2. เปิด `Recap.dc.html` หรือ `Recap Direction B.dc.html` ด้วยเบราว์เซอร์รุ่นใหม่
3. หากต้องการให้โหลด font และ runtime นิ่งที่สุด ให้ serve โฟลเดอร์ด้วย static server

## ข้อมูลและส่วนที่จำลอง

note เป็นแหล่งข้อมูลหลัก โดยมีโครงสร้างประมาณนี้:

```json
{ "id": "...", "ts": "ISO date", "tag": "done|doing|blocked|next", "project": "...", "text": "..." }
```

สรุป stand-up ถูกคำนวณจาก note ด้วยกฎวันที่และสถานะอย่างง่าย ข้อมูลเก็บใน localStorage ภายใต้ key `recap.notes.v3` และ `recap.lang.v1`

ส่วนต่อไปนี้เป็นการจำลอง:

- การส่งเข้า LINE เป็น mock state และ toast ไม่ใช่ Messaging API หรือ LIFF จริง
- ยังไม่มี auth, account, team sync หรือ backend
- ข้อมูลอยู่เฉพาะในเบราว์เซอร์เครื่องนี้

## License

MIT License ดูรายละเอียดใน [LICENSE](LICENSE)

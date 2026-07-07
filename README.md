# Practice-BookConcertTickets
ฝึกเขียนเว็บแอพสำหรับกดบัตรคอนเสิร์ต

**โครงสร้างโปรเจกต์ (Project Structure)** สำหรับระบบจำลองกดบัตรคอนเสิร์ตเพื่อการเรียนรู้ โดยใช้ Node.js (Backend) และ React (Frontend) ครับโครงสร้างนี้ถูกออกแบบมาเพื่อแยกส่วนหน้าที่อย่างชัดเจน (Separation of Concerns) และเน้นการจัดการระบบคิวและตั๋วจำลองเป็นหลักครับ

**โครงสร้างภาพรวม** (Mono-repo / Split Folders)แนะนำให้แยกโฟลเดอร์ backend และ frontend ออกจากกันในโปรเจกต์หลัก เพื่อให้ง่ายต่อการรันเซิร์ฟเวอร์แยกกันครับ

ticket-booking-app/

├── backend/                # ระบบหลังบ้าน (Node.js + Express)

└── frontend/               # ระบบหน้าบ้าน (React + Vite)

**1. โครงสร้างฝั่งหลังบ้าน (backend/)** 
  เน้นสถาปัตยกรรมแบบ MVC (Model-View-Controller) แต่ปรับให้เหมาะกับเว็บแอพพลิเคชันยุคใหม่ (API-based)
  
backend/

├── config/                # ไฟล์ตั้งค่าระบบ

   ├── database.js        # เชื่อมต่อ Database หลัก (เช่น MongoDB/MySQL)

   └── redis.js           # เชื่อมต่อ Redis (ใช้ล็อกตั๋ว/ทำคิว)

├── controllers/           # ส่วนควบคุมลอจิกของระบบ (รับ request -> สั่งงาน -> ตอบกลับ)

   ├── authController.js  # จัดการเข้าสู่ระบบ / สมัครสมาชิก

   ├── ticketController.js # ลอจิกกดจองตั๋ว, ล็อกที่นั่ง, เช็กสถานะตั๋ว

   └── queueController.js  # จัดการคิวของผู้ใช้งาน (ตรวจสอบลำดับคิว)

├── middlewares/           # ฟังก์ชันกรองข้อมูลก่อนเข้า Controller

   ├── authMiddleware.js  # ตรวจสอบ Token (JWT) ว่าล็อกอินหรือยัง

   └── errorMiddleware.js # จัดการเมื่อระบบเกิด Error

├── models/                # โครงสร้างตารางข้อมูล (Schema)

   ├── User.js            # ข้อมูลผู้ใช้งาน

   ├── Concert.js         # ข้อมูลคอนเสิร์ต รอบการแสดง และราคา

   └── Ticket.js          # ข้อมูลตั๋วและสถานะการจอง (Available, Locked, Sold)

├── routes/                # เส้นทางการเชื่อมต่อ API (Routing)

   ├── api.js             # รวบรวมเส้นทางทั้งหมด

   ├── authRoutes.js      # /api/auth

   └── ticketRoutes.js    # /api/tickets

├── workers/               # ส่วนทำงานเบื้องหลัง (สำคัญมากสำหรับระบบคิว)

   └── queueWorker.js     # คอยดึงคนจากคิวมาประมวลผลตัดยอดตั๋วทีละคน

├── .env                   # ไฟล์เก็บความลับ (Password, Port, DB URL)

├── package.json           # ไฟล์รวมไลบรารีของ Backend

└── server.js              # ไฟล์หลักสำหรับ Start เซิร์ฟเวอร์ Backend


**2. โครงสร้างฝั่งหน้าบ้าน (frontend/)** 
  ใช้โครงสร้างมาตรฐานของ React ที่เน้นการแบ่งส่วนประกอบหน้าจอ (Components) และหน้าเว็บ (Pages)
  
frontend/

├── public/                # ไฟล์ทั่วไป เช่น รูปภาพโลโก้, Favicon

├── src/

   ├── assets/            # ไฟล์มีเดีย (รูปแผนผังโซนที่นั่งคอนเสิร์ต)

   ├── components/        # ส่วนประกอบหน้าจอที่ใช้ซ้ำได้

      ├── Navbar.jsx     # แถบเมนูด้านบน

      ├── SeatMap.jsx    # แผนผังเลือกที่นั่ง

      └── Countdown.jsx  # ตัวนับเวลาถอยหลังตอนชำระเงิน

   ├── context/           # ตัวจัดการสถานะส่วนกลาง (Global State)

  │   └── AuthContext.jsx # เก็บสถานะว่าผู้ใช้ล็อกอินอยู่หรือไม่

   ├── pages/             # หน้าเว็บหลักต่างๆ

      ├── Home.jsx       # หน้าแรก รวมรายการคอนเสิร์ต

      ├── WaitingRoom.jsx # หน้ารอคิว ("คุณกำลังอยู่ในคิวลำดับที่...")

      ├── Booking.jsx    # หน้าเลือกโซนและที่นั่ง

      └── Checkout.jsx   # หน้าชำระเงินและสรุปผล

   ├── services/          # ฟังก์ชันสำหรับยิง API ไปหา Backend

      └── api.js         # ตั้งค่า Axios สำหรับดึงข้อมูล

   ├── App.jsx            # ไฟล์หลักสำหรับจัดการ Routing หน้าเว็บ

     └── main.jsx           # ไฟล์จุดเริ่มต้นของ React

├── .env                   # เก็บ URL ของ Backend API

├── package.json           # ไฟล์รวมไลบรารีของ Frontend

└── vite.config.js         # ไฟล์ตั้งค่าของ Vite


**ไลบรารี (Packages**) 
  แนะนำที่ควรติดตั้งเพื่อการเรียนรู้Backend: express (ทำเซิร์ฟเวอร์), mongoose หรือ mysql2 (จัดการฐานข้อมูล), redis หรือ ioredis (ทำระบบล็อกตั๋วความเร็วสูง), jsonwebtoken (ทำระบบล็อกอิน), bullmq (สำหรับฝึกทำคิว)Frontend: react-router-dom (เปลี่ยนหน้าเว็บ), axios (ยิงหลังบ้าน), socket.io-client (ถ้าอยากลองทำคิวแบบอัปเดตเลขสดๆ บนหน้าจอ)



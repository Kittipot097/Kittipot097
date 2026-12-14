# สวัสดีครับ ผม Kittipot 👋

Full-stack developer (TypeScript / Next.js) ที่ชอบทำระบบให้ธุรกิจเล็ก ๆ ใช้งานได้จริง
ตอนนี้กำลังทำ research เรื่อง **การใช้ AI อ่านใบเสร็จและเอกสารภาษาไทย** — เปรียบเทียบความแม่นยำของโมเดล OCR, VLM และ LLM หลายตัว แล้วนำตัวที่ดีที่สุดไปใช้ใน LINE bot
และรับงานฟรีแลนซ์ทำเว็บและระบบหลังร้าน

## 🛠️ สกิลที่ใช้ทำงานจริง

- **Frontend:** TypeScript, React, Next.js (App Router), Tailwind CSS
- **Backend / Data:** Node.js, Supabase (Postgres + Storage), Cloudflare Workers, REST API
- **AWS (serverless):** CDK, AppSync (GraphQL + JS resolvers), DynamoDB single-table, Lambda, S3, EventBridge, DynamoDB Streams, Bedrock + Guardrails, IAM แบบ least privilege
- **AI:** LLM structured outputs (Claude, Gemini, OpenAI), OCR (Tesseract, Typhoon OCR), VLM (Qwen2.5-VL, Donut, LayoutLMv3), RAG, Python สำหรับ benchmark โมเดล
- **Integrations:** LINE Messaging API, Stripe Checkout, PromptPay QR
- **Tools:** Git / GitHub Actions, pnpm + Turborepo, Vitest, Playwright + axe (WCAG), Vercel, Flutter (Dart)

## 🚀 โปรเจกต์เด่น

### JodMubMib Serverless — สร้าง JodMubMib ใหม่บน AWS แบบ serverless
ถ่ายรูปใบเสร็จซ่อมรถ ให้ AI อ่าน ตรวจแก้แล้วยืนยัน แล้วระบบสร้างการแจ้งเตือนรอบซ่อมถัดไปให้เอง
สร้างทีละขั้นเล็ก ๆ และทุกขั้น deploy แล้วทดสอบกับระบบจริงบน AWS ก่อนไปขั้นต่อไป
- DynamoDB แบบ single-table ที่ออกแบบ key จาก access pattern, AppSync GraphQL + JS resolvers, IAM แบบ least privilege ที่มีเทสต์คุม
- อ่านใบเสร็จด้วย Bedrock (Claude Haiku 4.5) แบบ event-driven ที่รับ event ซ้ำได้ ครอบด้วย Bedrock Guardrail และวัดผลด้วย eval (F1 0.900)
- DynamoDB Streams → EventBridge เป็น domain event, CI ตรวจ type, เทสต์, coverage และการเข้าถึงเว็บ (axe, WCAG 2.2 AA)
- ADR 7 ฉบับ รวมฉบับที่บันทึกว่า AI coding tools ช่วยและพลาดตรงไหนบ้าง

🔗 [GitHub repo](https://github.com/Kittipot097/jodmubmib-serverless)
`AWS CDK` `AppSync` `DynamoDB` `Lambda` `EventBridge` `Bedrock` `Next.js` `TypeScript`

### JodMubMib — ผู้ช่วยจัดการเอกสารด้วย AI ผ่าน LINE
ส่งรูปใบเสร็จ ใบแจ้งหนี้ หรือสลิปโอนเงินให้ LINE bot แล้ว AI จะจำแนกประเภท อ่านร้าน วันที่ รายการ ยอดรวม
ให้ยืนยันในแชท แล้วดูสรุปค่าใช้จ่ายบน Web Dashboard (ไทย/อังกฤษ)
เปรียบเทียบผู้ให้บริการ 5 ตัว (Claude, Gemini, GPT-4o, Tesseract, Typhoon OCR) ด้วย Precision/Recall/F1
🔗 [เว็บแนะนำ](https://jobmubmib-web.vercel.app) · [Dashboard](https://jodmubmim.vercel.app/login)
`Next.js` `Supabase` `LINE API` `Claude` `Gemini`

### ครัวดี POS — ระบบ POS ร้านอาหาร
ผังโต๊ะ รับออเดอร์พร้อมตัวเลือกเสริม จอครัวแบบ real-time จ่ายเงินสด/พร้อมเพย์ ใบเสร็จ และรายงานยอดขาย ใช้ได้หลายเครื่องพร้อมกัน ทดสอบด้วย Playwright
🔗 [ลองใช้ Demo](https://kruadee-pos-staging.kruadee-pos.workers.dev)
`JavaScript` `Cloudflare Workers` `Playwright`

### APLab Studio — เว็บไซต์สตูดิโอรับทำเว็บและระบบ
เว็บไซต์ 2 ภาษา (ไทย/อังกฤษ) ดีไซน์ Neo-Brutalism มีหน้าผลงานพร้อม case study, บริการ, ราคา, บล็อก และฟอร์มติดต่อที่ส่งอีเมลได้จริง
🔗 [www.aplabstudio.com](https://www.aplabstudio.com/)
`Next.js` `TypeScript` `Tailwind CSS` `Framer Motion`

### Mini Shop — ร้านค้าออนไลน์พร้อมระบบจ่ายเงิน
ตะกร้าสินค้า กันสต๊อก จ่ายผ่าน Stripe Checkout (บัตร/พร้อมเพย์) รับ webhook และคืนเงินจากหลังร้าน (โหมด sandbox)
🔗 [หน้าร้าน](https://mini-shop-staging.kruadee-pos.workers.dev) · [หลังร้าน](https://mini-shop-staging.kruadee-pos.workers.dev/admin)
`Stripe` `Cloudflare Workers`

## 📫 ติดต่อ

- Website: [aplabstudio.com](https://www.aplabstudio.com/)
- GitHub: [@Kittipot097](https://github.com/Kittipot097)

# สวัสดีครับ ผม Kittipot 👋

Full-stack developer (TypeScript / Next.js) ที่ชอบสร้างระบบให้ใช้งานได้จริง ตั้งแต่หน้าจอไปจนถึง backend และ cloud
ตอนนี้กำลังทำ research เรื่อง **การใช้ AI อ่านใบเสร็จและเอกสารภาษาไทย** — เปรียบเทียบความแม่นยำของโมเดล OCR, VLM และ LLM หลายตัว แล้วนำตัวที่ดีที่สุดไปใช้ใน LINE bot

## 🛠️ สกิลที่ใช้ทำงานจริง

- **Frontend:** TypeScript, React, Next.js (App Router), Tailwind CSS
- **Backend / Data:** Node.js, NestJS, PostgreSQL, RabbitMQ, Supabase (Postgres + Storage), Cloudflare Workers, REST API
- **AWS (serverless):** CDK, AppSync (GraphQL + JS resolvers), DynamoDB single-table, Lambda, S3, EventBridge, DynamoDB Streams, Bedrock + Guardrails, IAM แบบ least privilege
- **AI:** LLM structured outputs (Claude, Gemini, OpenAI), OCR (Tesseract, Typhoon OCR), VLM (Qwen2.5-VL, Donut, LayoutLMv3), RAG, Python สำหรับ benchmark โมเดล
- **Integrations:** LINE Messaging API, Stripe Checkout, PromptPay QR
- **Tools:** Git / GitHub Actions, pnpm + Turborepo, Vitest, Cucumber, Playwright + axe (WCAG), k6, Vercel, Flutter (Dart)

## 🚀 โปรเจกต์เด่น

### HoReCa Marketplace — ระบบสั่งซื้อ B2B แบบ microservices
ร้านอาหารใส่ของจากผู้ขายหลายรายในตะกร้าเดียว ระบบแยกออเดอร์ให้ผู้ขายแต่ละรายยืนยัน โดยไม่ขายสต็อกซ้ำแม้มี service ล่ม
- NestJS 2 services แยกฐานข้อมูล คุยกันผ่าน RabbitMQ ด้วย transactional outbox และรับ event ซ้ำได้ — สั่งพร้อมกัน 200 ออเดอร์แย่งของ 50 ชิ้น ขายได้ 50 พอดี
- กฎธุรกิจแยกจาก framework และเขียนเทสต์ก่อน มี unit, integration, acceptance (Gherkin), browser และ outage test
- merge แล้ว deploy เอง พร้อมลองสั่งซื้อจริงหนึ่งรายการเพื่อยืนยัน
- ทดสอบโหลดด้วย k6 แล้วลด CPU ของฐานข้อมูลต่อออเดอร์ 26% (วิธีวัดอยู่ใน ADR 0004)

🔗 [ลองใช้ Demo](https://horeca-marketplace-web.onrender.com) (ครั้งแรกอาจรอเซิร์ฟเวอร์ตื่นถึง 1 นาที) · [GitHub repo](https://github.com/Kittipot097/horeca-marketplace)
`NestJS` `React` `TypeScript` `PostgreSQL` `RabbitMQ` `Docker` `GitHub Actions`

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

### Mini Shop — ร้านค้าออนไลน์พร้อมระบบจ่ายเงิน
ตะกร้าสินค้า กันสต๊อก จ่ายผ่าน Stripe Checkout (บัตร/พร้อมเพย์) รับ webhook และคืนเงินจากหลังร้าน (โหมด sandbox)
🔗 [หน้าร้าน](https://mini-shop-staging.kruadee-pos.workers.dev) · [หลังร้าน](https://mini-shop-staging.kruadee-pos.workers.dev/admin)
`Stripe` `Cloudflare Workers`

## 📫 ติดต่อ

- LinkedIn: [kittipot-s-596926215](https://www.linkedin.com/in/kittipot-s-596926215/)
- GitHub: [@Kittipot097](https://github.com/Kittipot097)

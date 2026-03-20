<a id="top"></a>

# คู่มือ Nuxt.js Full Stack ภาษาไทย: Prisma, Auth, UI, Server API และระบบ Production แบบละเอียด

> เอกสารนี้อธิบายการสร้างระบบ Full Stack ด้วย Nuxt.js + Prisma แบบภาษาไทยละเอียดทีละขั้น โดยเน้นให้คุณเข้าใจทั้งเหตุผล, ขั้นตอน setup, โค้ดตัวอย่าง, วิธีทำงานของ logic, สิ่งที่จะเกิดขึ้นเมื่อรันคำสั่งหรือโค้ดแต่ละชุด, รวมถึง error ที่พบบ่อยและวิธีแก้

- Framework หลัก: Nuxt 3/4, Vue 3, TypeScript
- Database: PostgreSQL ผ่าน Prisma
- UI: Tailwind CSS, Nuxt UI
- State และ Utilities: Pinia, VueUse, Zod, vee-validate, ofetch, date-fns
- Feature เสริม: UploadThing, Resend, Stripe, Pino, Vitest, Playwright, Docker
- ระดับความลึก: ตั้งแต่สร้างโปรเจ็กต์จนพร้อม production

---

<a id="toc"></a>
## สารบัญ

[Go to top](#top)

- [1. เป้าหมายของเอกสารและภาพรวมระบบ](#s01)
- [2. สิ่งที่ต้องมีในเครื่องก่อนเริ่ม](#s02)
- [3. สร้างโปรเจ็กต์ Nuxt จากศูนย์](#s03)
- [4. ติดตั้ง library ที่ใช้ในระบบจริง](#s04)
- [5. เข้าใจโครงสร้างโปรเจ็กต์ Nuxt](#s05)
- [6. ตั้งค่า Tailwind CSS และ Nuxt UI](#s06)
- [7. ตั้งค่า environment variables และ runtime config](#s07)
- [8. รัน PostgreSQL ด้วย Docker](#s08)
- [9. เริ่มต้น Prisma ในโปรเจ็กต์ Nuxt](#s09)
- [10. ออกแบบ Prisma schema สำหรับระบบตัวอย่าง](#s10)
- [11. Migration, generate และ Prisma Studio](#s11)
- [12. สร้าง Prisma client สำหรับฝั่ง server](#s12)
- [13. Seed ข้อมูลตัวอย่าง](#s13)
- [14. ออกแบบ authentication strategy](#s14)
- [15. API สมัครสมาชิก](#s15)
- [16. API เข้าสู่ระบบ](#s16)
- [17. API ออกจากระบบและอ่าน session](#s17)
- [18. Route middleware สำหรับหน้า private](#s18)
- [19. Auth composable ฝั่ง client](#s19)
- [20. Pinia store สำหรับ auth state](#s20)
- [21. Layout หลักของ dashboard](#s21)
- [22. ฟอร์มด้วย Nuxt UI + vee-validate + Zod](#s22)
- [23. ฟอร์มสมัครสมาชิกแบบละเอียด](#s23)
- [24. หลักการออกแบบ server/api ใน Nuxt](#s24)
- [25. API สำหรับ Project](#s25)
- [26. API สำหรับ Task](#s26)
- [27. Pagination, filter, sort และ query params](#s27)
- [28. useFetch และ useAsyncData ใช้อย่างไร](#s28)
- [29. Dashboard page และ data flow](#s29)
- [30. Upload ไฟล์](#s30)
- [31. Email workflow ด้วย Resend](#s31)
- [32. Stripe billing และ webhook](#s32)
- [33. Authorization และ role-based access](#s33)
- [34. Logging ด้วย Pino](#s34)
- [35. Error handling และ API response design](#s35)
- [36. Testing ด้วย Vitest](#s36)
- [37. E2E testing ด้วย Playwright](#s37)
- [38. Security checklist](#s38)
- [39. Performance และ optimization](#s39)
- [40. Deployment และ production checklist](#s40)
- [41. Troubleshooting ที่พบบ่อย](#s41)
- [42. คำสั่งที่ใช้บ่อย](#s42)
- [43. Glossary และคำสำคัญ](#s43)
- [44. สรุปแนวคิดการทำงานของทั้งระบบ](#s44)

---

<a id="s01"></a>
## 1. เป้าหมายของเอกสารและภาพรวมระบบ

[Go to top](#top)

ระบบตัวอย่างในเอกสารนี้ชื่อ `NuxtBoard` เป็นแอปแนว dashboard / project management ที่มีความสามารถหลักดังนี้

- สมัครสมาชิกและเข้าสู่ระบบด้วย email/password
- มี role เช่น USER, EDITOR, ADMIN
- สร้าง workspace, project, task และ comment
- มี dashboard สำหรับสรุปข้อมูล
- มีฟอร์มที่ validate ทั้งฝั่ง client และ server
- รองรับ file upload, email notification, subscription billing
- มี test, logging, security และ deployment checklist

ทำไมต้องใช้ Nuxt ในงานลักษณะนี้

- Nuxt ให้ทั้ง routing, SSR, server API, middleware, plugin system และ composables ในโครงเดียว
- ถ้าคุณใช้ Vue อยู่แล้ว Nuxt จะเป็น full-stack layer ที่ต่อยอดง่ายมาก
- การมี `server/api` และ `server/utils` ใน repo เดียวกับหน้าเว็บช่วยให้การพัฒนาเร็วขึ้นและลด context switching
- Nuxt รองรับ hybrid rendering ได้ดี ถ้าบางหน้าต้อง SSR และบางหน้าต้องเป็น SPA-like interactivity ก็จัดการได้ในระบบเดียว

สิ่งที่จะเกิดขึ้นหลังอ่านเอกสารนี้จบ

- คุณจะตั้งโปรเจ็กต์ Nuxt + Prisma ได้เอง
- คุณจะเข้าใจว่าทำไมต้องวาง auth, validation, API และ UI แบบนี้
- คุณจะเห็นตัวอย่างโค้ดที่เอาไปต่อยอดเป็นระบบจริงได้
- คุณจะรู้ว่าถ้าทำผิดขั้นตอน อะไรมักพัง และควรเช็กตรงไหนก่อน

หลักคิดสำคัญของเอกสารนี้มี 4 ข้อ

- ทุก input ต้อง validate
- ทุก mutation ต้องเช็กสิทธิ์ฝั่ง server
- UI ที่ดีต้องมี loading, empty, error, success states ครบ
- ระบบ production ที่ดีต้องคิดเรื่อง logs, tests, performance และ deploy ตั้งแต่แรก

---

<a id="s02"></a>
## 2. สิ่งที่ต้องมีในเครื่องก่อนเริ่ม

[Go to top](#top)

- Node.js LTS เวอร์ชันใหม่ เช่น 20 หรือ 22
- pnpm
- Git
- Docker หรือ Docker Desktop
- VS Code พร้อม extension: ESLint, Prisma, Tailwind CSS IntelliSense, Vue Official

ตรวจเช็กเวอร์ชันที่เครื่อง

```bash
node -v
pnpm -v
git --version
docker --version
```

จะเกิดอะไรขึ้นเมื่อรันคำสั่งนี้

- `node -v` จะบอกเวอร์ชัน Node ที่เครื่องคุณใช้อยู่
- `pnpm -v` ใช้ยืนยันว่ามี package manager ที่จะใช้ในเอกสารนี้
- `docker --version` สำคัญเพราะเราจะใช้ Docker รัน PostgreSQL เพื่อให้ environment คงที่

error ที่เจอบ่อย

- `pnpm: command not found` หมายถึงยังไม่ได้ติดตั้ง pnpm
- `docker: command not found` หรือ daemon ไม่ทำงาน หมายถึง Docker ยังไม่ได้เปิด
- Node เวอร์ชันเก่าเกินไปอาจทำให้ dependency ใหม่บางตัวลงไม่ผ่านหรือ build พัง

ถ้ายังไม่มี pnpm

```bash
npm install -g pnpm
```

logic คือเราติดตั้ง package manager แบบ global เพื่อใช้สร้างและจัดการ dependency ของโปรเจ็กต์นี้

---

<a id="s03"></a>
## 3. สร้างโปรเจ็กต์ Nuxt จากศูนย์

[Go to top](#top)

สร้างโปรเจ็กต์ใหม่

```bash
pnpm dlx nuxi@latest init nuxt-board
cd nuxt-board
pnpm install
```

สิ่งที่จะเกิดขึ้น

- คำสั่ง `nuxi init` จะ scaffold โปรเจ็กต์ Nuxt ใหม่
- `pnpm install` จะติดตั้ง dependency พื้นฐานของ Nuxt
- หลังจบขั้นตอนนี้คุณจะได้โครงโปรเจ็กต์ที่พร้อมเปิด dev server

เปิดโปรเจ็กต์ครั้งแรก

```bash
pnpm dev
```

โดยปกติ Nuxt จะรันที่ `http://localhost:3000` ถ้าไม่มี service อื่นใช้งาน port นี้อยู่

error ที่อาจเจอ

- Port 3000 ถูกใช้งานแล้ว: เปลี่ยน port หรือปิด process เดิม
- Dependency ลงไม่ครบเพราะ network หรือ lockfile เสีย: ลบ `node_modules` แล้วติดตั้งใหม่
- สิทธิ์ไฟล์ไม่ถูกต้องในบางเครื่อง Linux/macOS: ตรวจ owner ของโฟลเดอร์

โครงสร้างเริ่มต้นที่ได้จาก Nuxt จะยังไม่พอสำหรับ full-stack dashboard จริง เราจะเพิ่ม server utilities, database, auth, forms และ UI system ต่อในบทถัดไป

---

<a id="s04"></a>
## 4. ติดตั้ง library ที่ใช้ในระบบจริง

[Go to top](#top)

ติดตั้ง dependency หลัก

```bash
pnpm add @prisma/client prisma zod vee-validate @vee-validate/zod @pinia/nuxt @vueuse/nuxt   bcryptjs cookie lucide-vue-next date-fns ofetch pino

pnpm add @nuxt/ui @nuxtjs/tailwindcss

pnpm add resend stripe uploadthing

pnpm add -D vitest @vitest/coverage-v8 jsdom @vue/test-utils   playwright @playwright/test eslint prettier
```

library เหล่านี้ใช้ทำอะไร

- `prisma` และ `@prisma/client`: ORM และ type-safe client สำหรับฐานข้อมูล
- `zod`: schema validation กลาง
- `vee-validate` และ `@vee-validate/zod`: ช่วยจัดการฟอร์มและเชื่อม validation schema
- `@pinia/nuxt`: state management สำหรับข้อมูลที่แชร์หลายจุด
- `@vueuse/nuxt`: composables สำเร็จรูปที่ลด boilerplate
- `bcryptjs`: hash และ compare password
- `cookie`: ช่วย parse/serialize cookie ในบางกรณี
- `pino`: structured logging
- `resend`, `stripe`, `uploadthing`: email, billing และ upload
- `vitest`, `playwright`: test ระดับ unit/integration และ e2e

ทำไมไม่ติดตั้งทุกอย่างตั้งแต่แรกแบบสุ่ม

- เพราะ library ทุกตัวเพิ่มทั้งขนาด dependency, complexity และ cost ในการดูแล
- เราควรรู้ก่อนว่าติดตั้งไปเพื่อแก้ปัญหาอะไร
- Nuxt มีของ built-in หลายอย่างอยู่แล้ว เช่น `useFetch`, `useAsyncData`, route middleware, plugins

error ที่พบบ่อย

- peer dependency warning: อ่านว่าเป็น warning หรือ error จริงก่อน
- ถ้า package บางตัวลงไม่ผ่านบน Node เก่า ให้เช็ก version requirement
- บางไลบรารีที่ใช้ native binary อาจมีปัญหาใน CI หรือ container ถ้า image ไม่ครบ dependency


---

<a id="s05"></a>
## 5. เข้าใจโครงสร้างโปรเจ็กต์ Nuxt

[Go to top](#top)

หลังจากเพิ่ม feature หลายอย่าง โปรเจ็กต์ควรมีโครงสร้างที่ชัด

```text
nuxt-board/
  app.vue
  nuxt.config.ts
  pages/
  layouts/
  components/
  composables/
  middleware/
  plugins/
  stores/
  server/
    api/
    middleware/
    utils/
    services/
  prisma/
    schema.prisma
  types/
  utils/
```

หน้าที่ของแต่ละโฟลเดอร์

- `pages/`: ไฟล์ route หลักของหน้าเว็บ
- `layouts/`: โครงหน้า เช่น auth layout หรือ dashboard layout
- `components/`: UI components แบบ reusable
- `composables/`: logic ที่ใช้ซ้ำได้ในรูป composable
- `stores/`: Pinia stores
- `server/api/`: API endpoints ฝั่ง server ของ Nuxt
- `server/utils/`: utility ฝั่ง server เช่น prisma, auth, env
- `server/services/`: business logic ที่ไม่ควรกระจายอยู่ใน route
- `prisma/`: schema, migrations, seed

logic ที่ดีคืออะไร

- หน้า Vue component ควรรับผิดชอบเรื่อง presentation และ interaction เป็นหลัก
- validation, permission check, business rule และ database query ไม่ควรกระจายมั่วอยู่ใน component
- เมื่อแยก `services` ชัด คุณจะ test logic ได้ง่ายขึ้นและ reuse ได้หลาย endpoint


---

<a id="s06"></a>
## 6. ตั้งค่า Tailwind CSS และ Nuxt UI

[Go to top](#top)

แก้ไฟล์ `nuxt.config.ts` ให้เปิด modules ที่ต้องใช้

```ts
export default defineNuxtConfig({
  modules: [
    '@nuxt/ui',
    '@nuxtjs/tailwindcss',
    '@pinia/nuxt',
    '@vueuse/nuxt',
  ],
  devtools: { enabled: true },
  css: ['~/assets/css/main.css'],
})
```

สร้างไฟล์ `assets/css/main.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

html {
  color-scheme: light;
}

body {
  @apply bg-slate-50 text-slate-900 antialiased;
}
```

สิ่งที่จะเกิดขึ้น

- Nuxt จะโหลด UI module และ Tailwind เข้ามาใน runtime
- คุณจะเริ่มใช้ component ของ Nuxt UI เช่น `UButton`, `UCard`, `UInput` ได้
- สไตล์พื้นฐานใน `main.css` จะถูกโหลดทั้งแอป

ทำไมใช้ Nuxt UI

- เพราะ integrate กับ ecosystem ของ Nuxt ได้ดี
- component API ค่อนข้างตรงไปตรงมา
- ช่วยให้คุณเริ่มระบบ dashboard ได้เร็วโดยไม่ต้องสร้างทุกอย่างจากศูนย์

error ที่อาจเจอ

- style ไม่ขึ้น: ตรวจว่า `css` ใน `nuxt.config.ts` ชี้ path ถูก
- component หาไม่เจอ: ตรวจว่า module `@nuxt/ui` อยู่ใน `modules` แล้ว
- Tailwind class ไม่ทำงาน: ตรวจว่าติดตั้ง `@nuxtjs/tailwindcss` แล้วและ restart dev server


---

<a id="s07"></a>
## 7. ตั้งค่า environment variables และ runtime config

[Go to top](#top)

สร้างไฟล์ `.env`

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/nuxtboard?schema=public"
SESSION_SECRET="replace-this-with-a-long-random-secret"
APP_URL="http://localhost:3000"
RESEND_API_KEY=""
STRIPE_SECRET_KEY=""
STRIPE_WEBHOOK_SECRET=""
UPLOADTHING_SECRET=""
UPLOADTHING_APP_ID=""
```

ตั้งค่าใน `nuxt.config.ts`

```ts
export default defineNuxtConfig({
  runtimeConfig: {
    databaseUrl: process.env.DATABASE_URL,
    sessionSecret: process.env.SESSION_SECRET,
    resendApiKey: process.env.RESEND_API_KEY,
    stripeSecretKey: process.env.STRIPE_SECRET_KEY,
    stripeWebhookSecret: process.env.STRIPE_WEBHOOK_SECRET,
    uploadthingSecret: process.env.UPLOADTHING_SECRET,
    uploadthingAppId: process.env.UPLOADTHING_APP_ID,
    public: {
      appUrl: process.env.APP_URL,
    },
  },
})
```

เหตุผลที่ใช้ `runtimeConfig`

- Nuxt แยก config ระหว่าง server-only กับ public ได้ชัด
- ค่าที่อยู่ใน `public` จะถูกส่งไปฝั่ง client ด้วย
- secret เช่น database URL หรือ API keys ไม่ควรอยู่ใน `public`

สิ่งที่จะเกิดขึ้นถ้าตั้งค่าผิด

- ถ้า `DATABASE_URL` ว่าง Prisma จะเชื่อมฐานข้อมูลไม่ได้
- ถ้า `SESSION_SECRET` ว่าง ระบบ session ที่พึ่ง secret อาจเสี่ยงหรือพัง
- ถ้าเอา secret ไปไว้ใน `public` จะเป็นช่องโหว่ด้านความปลอดภัยทันที

แนะนำให้สร้าง `.env.example` ที่ไม่มีค่าจริง เพื่อให้คนในทีมรู้ว่าต้องเตรียม key อะไรบ้าง

---

<a id="s08"></a>
## 8. รัน PostgreSQL ด้วย Docker

[Go to top](#top)

สร้าง `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: nuxtboard
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

รัน database

```bash
docker compose up -d
```

สิ่งที่จะเกิดขึ้น

- Docker จะดาวน์โหลด image ของ PostgreSQL ถ้ายังไม่มี
- container จะรัน service ชื่อ `postgres` ที่ port 5432
- volume `postgres_data` จะเก็บข้อมูลไว้แม้ container ถูก restart

ทำไมใช้ Docker

- ลดปัญหาเครื่องแต่ละคนติดตั้ง PostgreSQL คนละแบบ
- onboarding ทีมง่ายขึ้นมาก
- เหมาะกับ test และ local development ที่ต้องการ environment สม่ำเสมอ

error ที่พบบ่อย

- port 5432 ชนกับ PostgreSQL ที่ติดตั้งในเครื่องอยู่แล้ว
- Docker daemon ไม่ทำงาน
- เชื่อมต่อได้แต่ schema ไม่ถูกต้องเพราะ `DATABASE_URL` ชี้ db คนละตัว

เช็กว่า database พร้อมหรือยัง

```bash
docker compose ps
```


---

<a id="s09"></a>
## 9. เริ่มต้น Prisma ในโปรเจ็กต์ Nuxt

[Go to top](#top)

initialize Prisma

```bash
pnpm prisma init
```

Prisma จะสร้างไฟล์หลักดังนี้

- `prisma/schema.prisma`
- ไฟล์ `.env` ตัวอย่างถ้ายังไม่มี

แก้ `schema.prisma` ให้ใช้ PostgreSQL

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

logic ของ Prisma มี 3 ชิ้นหลัก

- `datasource`: บอกว่าใช้ฐานข้อมูลอะไรและ URL มาจากไหน
- `generator`: บอกว่าจะ generate client แบบไหน
- `model` และ `enum`: บอก schema ของข้อมูล

ถ้าคุณลืมเปลี่ยน provider เป็น PostgreSQL ขณะที่ `DATABASE_URL` เป็น PostgreSQL บางคำสั่งอาจพังหรือ schema ไม่ตรง

---

<a id="s10"></a>
## 10. ออกแบบ Prisma schema สำหรับระบบตัวอย่าง

[Go to top](#top)

ด้านล่างเป็น schema ตัวอย่างที่ครอบคลุม user, workspace, project, task, comment และ subscription

```prisma
enum Role {
  USER
  EDITOR
  ADMIN
}

enum TaskStatus {
  BACKLOG
  TODO
  IN_PROGRESS
  REVIEW
  DONE
}

model User {
  id           String            @id @default(cuid())
  name         String?
  email        String            @unique
  passwordHash String?
  role         Role              @default(USER)
  createdAt    DateTime          @default(now())
  updatedAt    DateTime          @updatedAt
  memberships  WorkspaceMember[]
  projects     Project[]         @relation("ProjectOwner")
  tasks        Task[]            @relation("TaskAssignee")
  comments     Comment[]
  sessions     Session[]
}

model Workspace {
  id            String            @id @default(cuid())
  name          String
  slug          String            @unique
  createdAt     DateTime          @default(now())
  updatedAt     DateTime          @updatedAt
  members       WorkspaceMember[]
  projects      Project[]
  subscriptions Subscription[]
}

model WorkspaceMember {
  id          String    @id @default(cuid())
  workspaceId String
  userId      String
  role        Role      @default(USER)
  createdAt   DateTime  @default(now())
  workspace   Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  user        User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([workspaceId, userId])
}

model Project {
  id          String    @id @default(cuid())
  workspaceId String
  ownerId     String
  name        String
  description String?
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  workspace   Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)
  owner       User      @relation("ProjectOwner", fields: [ownerId], references: [id], onDelete: Cascade)
  tasks       Task[]

  @@index([workspaceId])
  @@index([ownerId])
}

model Task {
  id         String      @id @default(cuid())
  projectId  String
  assigneeId String?
  title      String
  content    String?
  status     TaskStatus  @default(TODO)
  dueDate    DateTime?
  createdAt  DateTime    @default(now())
  updatedAt  DateTime    @updatedAt
  project    Project     @relation(fields: [projectId], references: [id], onDelete: Cascade)
  assignee   User?       @relation("TaskAssignee", fields: [assigneeId], references: [id], onDelete: SetNull)
  comments   Comment[]

  @@index([projectId])
  @@index([assigneeId])
  @@index([status])
}

model Comment {
  id        String   @id @default(cuid())
  taskId     String
  userId     String
  content    String
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
  task       Task     @relation(fields: [taskId], references: [id], onDelete: Cascade)
  user       User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([taskId])
  @@index([userId])
}

model Session {
  id         String   @id @default(cuid())
  token      String   @unique
  userId     String
  expiresAt  DateTime
  createdAt  DateTime @default(now())
  user       User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}

model Subscription {
  id                   String    @id @default(cuid())
  workspaceId          String
  stripeCustomerId     String?   @unique
  stripeSubscriptionId String?   @unique
  stripePriceId        String?
  status               String
  currentPeriodEnd     DateTime?
  createdAt            DateTime  @default(now())
  updatedAt            DateTime  @updatedAt
  workspace            Workspace @relation(fields: [workspaceId], references: [id], onDelete: Cascade)

  @@index([workspaceId])
}
```

เหตุผลของ schema นี้

- แยก `WorkspaceMember` ออกมาเพราะผู้ใช้หนึ่งคนอาจอยู่หลาย workspace และมี role ต่างกันในแต่ละ workspace
- `Session` ถูกเก็บใน database เพื่อควบคุม session ฝั่ง server ได้ง่าย
- มี index ในคอลัมน์ที่ถูก query บ่อย เช่น `workspaceId`, `projectId`, `status`
- ใช้ `onDelete: Cascade` หรือ `SetNull` ให้ตรงกับ business rule ของแต่ละ relation

จะเกิดอะไรขึ้นถ้าออกแบบ schema ไม่ดี

- query จะช้าเมื่อข้อมูลโต
- permission model จะซับซ้อนเกินจำเป็น
- migration จะแก้ยากในอนาคต
- ข้อมูลอาจเกิด duplicate หรือ orphan records ได้

error ที่พบบ่อย

- relation ชี้กันผิด field ทำให้ `prisma generate` หรือ `migrate` พัง
- ลืมใส่ `@unique` ใน field ที่ควร unique เช่น email, slug
- ใช้ `onDelete` ไม่ตรงกับ use case แล้วทำให้ลบข้อมูลลูกผิดชุด


---

<a id="s11"></a>
## 11. Migration, generate และ Prisma Studio

[Go to top](#top)

รัน migration ครั้งแรก

```bash
pnpm prisma migrate dev --name init
pnpm prisma generate
```

เปิด Prisma Studio

```bash
pnpm prisma studio
```

สิ่งที่จะเกิดขึ้น

- `migrate dev` จะสร้าง migration file และ apply กับฐานข้อมูล local
- `prisma generate` จะสร้าง type-safe Prisma client
- `prisma studio` จะเปิด UI สำหรับดู/แก้ข้อมูลในฐานข้อมูลผ่าน browser

ทำไมต้องใช้ migration แทนการแก้ db สด ๆ

- เพราะ migration เป็นประวัติการเปลี่ยน schema ที่ตรวจสอบย้อนหลังได้
- ทีมทำงานร่วมกันได้ง่ายขึ้น
- CI/CD และ production deploy จะคาดเดาได้มากกว่า

error ที่พบบ่อย

- `P1001`: Prisma ติดต่อ database ไม่ได้ มักเกิดจาก database ยังไม่รันหรือ URL ผิด
- `P3006`: migration conflict หรือ schema drift
- generate ผ่านแต่ runtime error เพราะลืม deploy migration ใน environment นั้น


---

<a id="s12"></a>
## 12. สร้าง Prisma client สำหรับฝั่ง server

[Go to top](#top)

สร้างไฟล์ `server/utils/prisma.ts`

```ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma?: PrismaClient
}

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: ['warn', 'error'],
  })

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}
```

logic ของโค้ดนี้

- ใน dev mode ของ Nuxt/HMR ถ้าสร้าง PrismaClient ใหม่ทุกครั้งจะเกิด connection เยอะเกินไปได้
- เราจึงเก็บ instance ไว้ใน `globalThis` เพื่อ reuse ระหว่าง reload
- ใน production แต่ละ process มักมี lifecycle ชัดกว่า จึงไม่ต้องพึ่ง global แบบ dev มากนัก

ถ้าไม่ทำแบบนี้จะเกิดอะไรขึ้น

- อาจเจอ warning เรื่อง PrismaClient initialized หลายครั้ง
- connection ไปฐานข้อมูลอาจเพิ่มโดยไม่จำเป็น
- ตอน dev จะงงว่าทำไมโปรเจ็กต์ดูช้าหรือ error แปลก ๆ หลัง HMR


---

<a id="s13"></a>
## 13. Seed ข้อมูลตัวอย่าง

[Go to top](#top)

สร้างไฟล์ `prisma/seed.ts`

```ts
import { PrismaClient, Role, TaskStatus } from '@prisma/client'
import bcrypt from 'bcryptjs'

const prisma = new PrismaClient()

async function main() {
  const passwordHash = await bcrypt.hash('password123', 10)

  const user = await prisma.user.upsert({
    where: { email: 'admin@example.com' },
    update: {},
    create: {
      email: 'admin@example.com',
      name: 'Admin User',
      role: Role.ADMIN,
      passwordHash,
    },
  })

  const workspace = await prisma.workspace.upsert({
    where: { slug: 'main-workspace' },
    update: {},
    create: {
      name: 'Main Workspace',
      slug: 'main-workspace',
    },
  })

  await prisma.workspaceMember.upsert({
    where: {
      workspaceId_userId: {
        workspaceId: workspace.id,
        userId: user.id,
      },
    },
    update: {},
    create: {
      workspaceId: workspace.id,
      userId: user.id,
      role: Role.ADMIN,
    },
  })

  const project = await prisma.project.create({
    data: {
      workspaceId: workspace.id,
      ownerId: user.id,
      name: 'Launch Project',
      description: 'Seeded project for local development',
    },
  })

  await prisma.task.create({
    data: {
      projectId: project.id,
      assigneeId: user.id,
      title: 'ออกแบบ dashboard หน้าแรก',
      content: 'สร้าง cards, stats และ recent activity',
      status: TaskStatus.IN_PROGRESS,
    },
  })
}

main()
  .then(async () => {
    await prisma.$disconnect()
  })
  .catch(async (error) => {
    console.error(error)
    await prisma.$disconnect()
    process.exit(1)
  })
```

เพิ่ม script ใน `package.json`

```json
{
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

รัน seed

```bash
pnpm prisma db seed
```

เหตุผลที่ใช้ `upsert` ในข้อมูลหลักบางชุด

- ช่วยให้รัน seed ซ้ำได้โดยไม่พังจาก duplicate key
- เหมาะกับข้อมูล bootstrap ที่ต้องมีแน่ ๆ เช่น admin user หรือ default workspace

error ที่พบบ่อย

- seed script รันไม่ได้เพราะยังไม่ได้ลง `tsx` หรือ runner ที่ใช้กับ TypeScript script
- seed พังเพราะ relation data ไม่ครบ เช่น สร้าง project ก่อนมี user/workspace


---

<a id="s14"></a>
## 14. ออกแบบ authentication strategy

[Go to top](#top)

ในเอกสารนี้เราจะใช้ session-based authentication แบบทำเองบน Nuxt server โดยเก็บ session token ใน database แล้ว set cookie ที่ browser

ทำไมเลือกแนวนี้

- เหมาะกับการอธิบาย logic เต็ม ๆ ว่าระบบ auth ทำงานอย่างไร
- ควบคุม session invalidate ได้ง่าย
- เข้าใจการแยกหน้าที่ระหว่าง browser cookie, server API และ database session ชัด

flow ของระบบ auth นี้มีดังนี้

- ผู้ใช้กรอก email/password
- server ตรวจข้อมูลและ compare password hash
- ถ้าถูกต้อง server สร้าง session token
- server บันทึก token ลงตาราง Session พร้อมวันหมดอายุ
- server set cookie `session` กลับไป browser
- request ต่อไป browser จะส่ง cookie นี้กลับมา และ server จะใช้ token นี้ค้นหาว่าเป็น user คนไหน

ข้อดี

- revoke session ได้
- เก็บข้อมูล session ฝั่ง server จึงตรวจสอบได้ง่าย
- ถ้าต้อง force logout ผู้ใช้บางคนทำได้ทันทีโดยลบ session row

ข้อเสีย

- ต้องมีตาราง session และ cleanup strategy
- ทุก request ที่ต้อง auth อาจต้องอ่าน session จาก database ถ้าไม่มี cache layer


---

<a id="s15"></a>
## 15. API สมัครสมาชิก

[Go to top](#top)

สร้าง schema สำหรับสมัครสมาชิกใน `server/utils/schemas/auth.ts`

```ts
import { z } from 'zod'

export const signUpSchema = z
  .object({
    name: z.string().min(2, 'ชื่อต้องยาวอย่างน้อย 2 ตัวอักษร'),
    email: z.string().email('อีเมลไม่ถูกต้อง'),
    password: z.string().min(8, 'รหัสผ่านต้องยาวอย่างน้อย 8 ตัวอักษร'),
    confirmPassword: z.string().min(8),
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: 'รหัสผ่านไม่ตรงกัน',
    path: ['confirmPassword'],
  })
```

สร้าง endpoint `server/api/auth/sign-up.post.ts`

```ts
import bcrypt from 'bcryptjs'
import { signUpSchema } from '~/server/utils/schemas/auth'
import { prisma } from '~/server/utils/prisma'

export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const parsed = signUpSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: 'ข้อมูลไม่ถูกต้อง',
      data: parsed.error.flatten(),
    })
  }

  const existingUser = await prisma.user.findUnique({
    where: { email: parsed.data.email },
  })

  if (existingUser) {
    throw createError({
      statusCode: 409,
      statusMessage: 'อีเมลนี้ถูกใช้งานแล้ว',
    })
  }

  const passwordHash = await bcrypt.hash(parsed.data.password, 10)

  const user = await prisma.user.create({
    data: {
      name: parsed.data.name,
      email: parsed.data.email,
      passwordHash,
    },
    select: {
      id: true,
      name: true,
      email: true,
      role: true,
      createdAt: true,
    },
  })

  return {
    message: 'สมัครสมาชิกสำเร็จ',
    user,
  }
})
```

logic ทำงานอย่างไร

- อ่าน body จาก request
- validate ด้วย Zod
- เช็ก email ซ้ำก่อน create
- hash password ด้วย bcrypt
- สร้าง user ใหม่ใน database
- คืน response ที่ไม่มี passwordHash กลับไป

ทำไมต้อง hash password

- เพราะไม่ควรเก็บรหัสผ่านจริงใน database
- ถ้าฐานข้อมูลรั่ว hash จะช่วยลดความเสียหายมากกว่าการเก็บ plain text หลายระดับ

error ที่อาจเจอ

- 400 ถ้าข้อมูลไม่ผ่าน schema
- 409 ถ้า email ซ้ำ
- 500 ถ้า database หรือ server ผิดพลาดภายใน


---

<a id="s16"></a>
## 16. API เข้าสู่ระบบ

[Go to top](#top)

สร้าง helper สำหรับ session token ใน `server/utils/auth.ts`

```ts
import crypto from 'node:crypto'
import { addDays } from 'date-fns'
import { prisma } from '~/server/utils/prisma'

const SESSION_COOKIE_NAME = 'session'

export function generateSessionToken() {
  return crypto.randomBytes(32).toString('hex')
}

export function getSessionCookieName() {
  return SESSION_COOKIE_NAME
}

export async function createSession(userId: string) {
  const token = generateSessionToken()
  const expiresAt = addDays(new Date(), 7)

  await prisma.session.create({
    data: {
      token,
      userId,
      expiresAt,
    },
  })

  return { token, expiresAt }
}
```

สร้าง endpoint `server/api/auth/sign-in.post.ts`

```ts
import bcrypt from 'bcryptjs'
import { z } from 'zod'
import { prisma } from '~/server/utils/prisma'
import { createSession, getSessionCookieName } from '~/server/utils/auth'

const signInSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
})

export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  const parsed = signInSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({ statusCode: 400, statusMessage: 'ข้อมูลไม่ถูกต้อง' })
  }

  const user = await prisma.user.findUnique({
    where: { email: parsed.data.email },
  })

  if (!user?.passwordHash) {
    throw createError({ statusCode: 401, statusMessage: 'อีเมลหรือรหัสผ่านไม่ถูกต้อง' })
  }

  const isValidPassword = await bcrypt.compare(parsed.data.password, user.passwordHash)

  if (!isValidPassword) {
    throw createError({ statusCode: 401, statusMessage: 'อีเมลหรือรหัสผ่านไม่ถูกต้อง' })
  }

  const session = await createSession(user.id)

  setCookie(event, getSessionCookieName(), session.token, {
    httpOnly: true,
    sameSite: 'lax',
    secure: process.env.NODE_ENV === 'production',
    expires: session.expiresAt,
    path: '/',
  })

  return {
    message: 'เข้าสู่ระบบสำเร็จ',
    user: {
      id: user.id,
      name: user.name,
      email: user.email,
      role: user.role,
    },
  }
})
```

สิ่งที่จะเกิดขึ้นเมื่อ login สำเร็จ

- session row ใหม่จะถูกสร้างใน database
- browser จะได้รับ cookie `session`
- request ถัดไปที่ browser ส่งมาจะมี cookie นี้แนบไปด้วย

logic สำคัญ

- อย่าบอกผู้ใช้ว่า error มาจาก email ไม่พบหรือ password ผิดแยกกัน เพราะให้ข้อมูลกับ attacker เกินจำเป็น
- ต้อง set cookie เป็น `httpOnly` เพื่อให้ JavaScript ฝั่ง browser อ่านค่าโดยตรงไม่ได้ ลดความเสี่ยง XSS บางส่วน

error ที่พบบ่อย

- cookie ไม่ถูก set เพราะเรียกจาก origin/port ที่ไม่ตรง
- secure cookie ไม่ถูก browser รับใน local เพราะไม่ได้ใช้ HTTPS และตั้ง `secure: true` ตลอด
- compare password ผิดเพราะ seed ใช้ password คนละชุด


---

<a id="s17"></a>
## 17. API ออกจากระบบและอ่าน session

[Go to top](#top)

สร้าง helper อ่าน current user

```ts
import { prisma } from '~/server/utils/prisma'
import { getSessionCookieName } from '~/server/utils/auth'

export async function getCurrentUser(event: H3Event) {
  const token = getCookie(event, getSessionCookieName())

  if (!token) return null

  const session = await prisma.session.findUnique({
    where: { token },
    include: { user: true },
  })

  if (!session) return null

  if (session.expiresAt < new Date()) {
    await prisma.session.delete({ where: { token } }).catch(() => null)
    deleteCookie(event, getSessionCookieName())
    return null
  }

  return session.user
}
```

สร้าง endpoint `server/api/auth/me.get.ts`

```ts
import { getCurrentUser } from '~/server/utils/current-user'

export default defineEventHandler(async (event) => {
  const user = await getCurrentUser(event)
  return { user }
})
```

สร้าง endpoint `server/api/auth/sign-out.post.ts`

```ts
import { prisma } from '~/server/utils/prisma'
import { getSessionCookieName } from '~/server/utils/auth'

export default defineEventHandler(async (event) => {
  const token = getCookie(event, getSessionCookieName())

  if (token) {
    await prisma.session.deleteMany({ where: { token } })
  }

  deleteCookie(event, getSessionCookieName(), { path: '/' })

  return { message: 'ออกจากระบบสำเร็จ' }
})
```

ทำไมต้องมี `/auth/me`

- ฝั่ง client ต้องรู้ว่า user ปัจจุบันคือใครโดยไม่ต้องเดาเองจาก cookie
- ใช้ตอน refresh หน้าแล้วต้อง restore auth state


---

<a id="s18"></a>
## 18. Route middleware สำหรับหน้า private

[Go to top](#top)

สร้าง middleware `middleware/auth.ts`

```ts
export default defineNuxtRouteMiddleware(async () => {
  const { user, fetchMe } = useAuth()

  if (!user.value) {
    await fetchMe().catch(() => null)
  }

  if (!user.value) {
    return navigateTo('/sign-in')
  }
})
```

ใช้ middleware ในหน้า dashboard

```vue
<script setup lang="ts">
definePageMeta({
  middleware: ['auth'],
})
</script>
```

logic

- เมื่อผู้ใช้เข้า route นี้ Nuxt จะรัน middleware ก่อน render หน้า
- ถ้ายังไม่รู้ว่าผู้ใช้คือใคร จะเรียก `fetchMe()` ไปถาม server
- ถ้าไม่มี user จริง จะ redirect ไปหน้า sign-in

ข้อควรระวัง

- middleware ฝั่ง client ช่วย UX แต่ไม่ใช่ security boundary หลัก
- server API ทุกตัวที่ต้อง auth ยังต้องเช็ก session เองเสมอ


---

<a id="s19"></a>
## 19. Auth composable ฝั่ง client

[Go to top](#top)

สร้าง `composables/useAuth.ts`

```ts
export function useAuth() {
  const user = useState<any | null>('auth-user', () => null)
  const pending = useState<boolean>('auth-pending', () => false)

  async function fetchMe() {
    pending.value = true
    try {
      const response = await $fetch('/api/auth/me')
      user.value = response.user
      return response.user
    } finally {
      pending.value = false
    }
  }

  async function signIn(payload: { email: string; password: string }) {
    const response = await $fetch('/api/auth/sign-in', {
      method: 'POST',
      body: payload,
    })
    user.value = response.user
    return response
  }

  async function signOut() {
    await $fetch('/api/auth/sign-out', { method: 'POST' })
    user.value = null
    await navigateTo('/sign-in')
  }

  return {
    user,
    pending,
    fetchMe,
    signIn,
    signOut,
  }
}
```

เหตุผลที่มี composable นี้

- ซ่อนรายละเอียดการเรียก API ไว้ที่เดียว
- component ต่าง ๆ เรียก `useAuth()` แล้วได้ behavior เหมือนกัน
- ลดการเขียน fetch ซ้ำทั่วแอป

ถ้าคุณไม่รวม logic แบบนี้ โค้ด auth จะกระจายตามหน้า sign-in, layout, navbar และ dashboard จนดูแลยาก

---

<a id="s20"></a>
## 20. Pinia store สำหรับ auth state

[Go to top](#top)

แม้ composable จะพอในหลายกรณี แต่บางทีมชอบเก็บ state ผ่าน Pinia เพราะ debug ง่ายขึ้นและรวม business state บางส่วนได้

```ts
import { defineStore } from 'pinia'

export const useAuthStore = defineStore('auth', {
  state: () => ({
    user: null as null | { id: string; email: string; name?: string | null; role: string },
    initialized: false,
  }),
  actions: {
    setUser(user: any) {
      this.user = user
      this.initialized = true
    },
    clearUser() {
      this.user = null
      this.initialized = true
    },
  },
})
```

ควรใช้ store เมื่อไร

- มีข้อมูล auth ที่หลาย component ต้อง react พร้อมกัน
- ต้อง debug state เปลี่ยนไปมา
- ต้องแชร์ derived state ระหว่าง sidebar, navbar, guards และ user menu

ไม่ควรใช้ store เมื่อไร

- ถ้า state เล็กมากและใช้แค่ 1-2 จุด composable ธรรมดาอาจพอแล้ว
- ถ้าเอาทุกอย่างไปยัด store เดียวจะกลายเป็น global state ที่ดูแลยาก


---

<a id="s21"></a>
## 21. Layout หลักของ dashboard

[Go to top](#top)

สร้าง layout `layouts/dashboard.vue`

```vue
<script setup lang="ts">
const { user, signOut } = useAuth()
</script>

<template>
  <div class="min-h-screen bg-slate-50">
    <header class="border-b bg-white">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-6 py-4">
        <div>
          <NuxtLink to="/dashboard" class="text-lg font-semibold text-slate-900">
            NuxtBoard
          </NuxtLink>
        </div>

        <div class="flex items-center gap-4">
          <span class="text-sm text-slate-600">
            {{ user?.email }}
          </span>
          <UButton color="neutral" variant="soft" @click="signOut">
            ออกจากระบบ
          </UButton>
        </div>
      </div>
    </header>

    <div class="mx-auto grid max-w-7xl gap-6 px-6 py-6 lg:grid-cols-[240px_minmax(0,1fr)]">
      <aside class="rounded-2xl border bg-white p-4">
        <nav class="space-y-2">
          <NuxtLink to="/dashboard" class="block rounded-lg px-3 py-2 hover:bg-slate-100">Dashboard</NuxtLink>
          <NuxtLink to="/projects" class="block rounded-lg px-3 py-2 hover:bg-slate-100">Projects</NuxtLink>
          <NuxtLink to="/settings" class="block rounded-lg px-3 py-2 hover:bg-slate-100">Settings</NuxtLink>
        </nav>
      </aside>

      <main>
        <slot />
      </main>
    </div>
  </div>
</template>
```

สิ่งที่จะเกิดขึ้น

- ทุกหน้าที่ใช้ layout นี้จะมี header และ sidebar แบบเดียวกัน
- layout ที่ดีช่วยให้ UI สม่ำเสมอและลดการเขียนซ้ำ

กำหนดในแต่ละหน้า

```vue
<script setup lang="ts">
definePageMeta({
  layout: 'dashboard',
  middleware: ['auth'],
})
</script>
```


---

<a id="s22"></a>
## 22. ฟอร์มด้วย Nuxt UI + vee-validate + Zod

[Go to top](#top)

แนวคิดคือให้ Zod เป็น schema กลาง และให้ vee-validate ช่วยจัดการ state ของฟอร์ม

```bash
pnpm add vee-validate @vee-validate/zod zod
```

ตัวอย่าง schema

```ts
import { z } from 'zod'

export const projectSchema = z.object({
  name: z.string().min(2, 'ชื่อโปรเจ็กต์สั้นเกินไป').max(100),
  description: z.string().max(1000).optional(),
})
```

logic

- Zod ใช้ validate และ infer type ได้ในที่เดียว
- vee-validate ช่วยเรื่อง touched state, submit state, field errors
- เมื่อใช้คู่กัน คุณจะลดความไม่ตรงกันระหว่าง type กับ validation rule ได้มาก

จะเกิดอะไรขึ้นถ้า validate แค่ฝั่ง client

- ผู้ใช้สามารถ bypass client validation ได้
- API จะรับข้อมูลไม่สะอาดและ business rule จะพังตามมา


---

<a id="s23"></a>
## 23. ฟอร์มสมัครสมาชิกแบบละเอียด

[Go to top](#top)

สร้างหน้า `pages/sign-up.vue`

```vue
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { signUpSchema } from '~/server/utils/schemas/auth'

const schema = toTypedSchema(signUpSchema)
const { handleSubmit, defineField, errors, isSubmitting } = useForm({
  validationSchema: schema,
})

const [name] = defineField('name')
const [email] = defineField('email')
const [password] = defineField('password')
const [confirmPassword] = defineField('confirmPassword')

const onSubmit = handleSubmit(async (values) => {
  await $fetch('/api/auth/sign-up', {
    method: 'POST',
    body: values,
  })

  await navigateTo('/sign-in')
})
</script>

<template>
  <div class="mx-auto max-w-md py-16">
    <UCard>
      <template #header>
        <h1 class="text-xl font-semibold">สมัครสมาชิก</h1>
      </template>

      <form class="space-y-4" @submit.prevent="onSubmit">
        <div>
          <label class="mb-1 block text-sm">ชื่อ</label>
          <UInput v-model="name" />
          <p class="mt-1 text-sm text-red-500">{{ errors.name }}</p>
        </div>

        <div>
          <label class="mb-1 block text-sm">อีเมล</label>
          <UInput v-model="email" type="email" />
          <p class="mt-1 text-sm text-red-500">{{ errors.email }}</p>
        </div>

        <div>
          <label class="mb-1 block text-sm">รหัสผ่าน</label>
          <UInput v-model="password" type="password" />
          <p class="mt-1 text-sm text-red-500">{{ errors.password }}</p>
        </div>

        <div>
          <label class="mb-1 block text-sm">ยืนยันรหัสผ่าน</label>
          <UInput v-model="confirmPassword" type="password" />
          <p class="mt-1 text-sm text-red-500">{{ errors.confirmPassword }}</p>
        </div>

        <UButton block type="submit" :loading="isSubmitting">
          สมัครสมาชิก
        </UButton>
      </form>
    </UCard>
  </div>
</template>
```

วิธีทำงานของโค้ด

- `useForm` รับ validation schema
- `defineField` สร้าง binding ให้ field แต่ละตัว
- `handleSubmit` จะ validate ก่อนแล้วค่อยเรียก callback
- ถ้าผ่านจึงยิง request ไปยัง `/api/auth/sign-up`

สิ่งที่จะเกิดขึ้นถ้าผู้ใช้กรอกผิด

- error จะถูก map ลง `errors.<field>` แล้วแสดงใต้ input
- request จะไม่ถูกส่งจนกว่าจะผ่าน validation

แต่ต่อให้ผ่านฝั่ง client ฝั่ง server ก็ยัง validate อีกรอบอยู่ดี

---

<a id="s24"></a>
## 24. หลักการออกแบบ server/api ใน Nuxt

[Go to top](#top)

Nuxt ใช้ `server/api` เพื่อสร้าง endpoint ฝั่ง server โดยใช้ H3 event handler

หลักการที่ควรยึด

- route file ควรบางที่สุดเท่าที่ทำได้
- validation ควรทำตั้งแต่ขอบของระบบ
- business logic ที่ซับซ้อนควรย้ายไป `server/services`
- response format ควรคงเส้นคงวา
- permission check ต้องทำก่อน mutation เสมอ

ตัวอย่างโครงสร้าง

```text
server/
  api/
    projects/
      index.get.ts
      index.post.ts
      [projectId].patch.ts
      [projectId].delete.ts
  services/
    projects/
      create-project.ts
      update-project.ts
      delete-project.ts
  utils/
    prisma.ts
    auth.ts
    current-user.ts
```

ข้อดีของการแยกแบบนี้

- test service ได้ง่ายกว่า test route file ตรง ๆ
- route file อ่านง่ายเพราะมีหน้าที่ parse, auth, call service, return response
- logic ถูก reuse ระหว่าง route หลายตัวหรือ job/background task ได้ง่าย


---

<a id="s25"></a>
## 25. API สำหรับ Project

[Go to top](#top)

สร้าง schema `server/utils/schemas/project.ts`

```ts
import { z } from 'zod'

export const createProjectSchema = z.object({
  workspaceId: z.string().min(1),
  name: z.string().min(2).max(100),
  description: z.string().max(1000).optional(),
})
```

สร้าง service `server/services/projects/create-project.ts`

```ts
import { prisma } from '~/server/utils/prisma'

export async function createProject(input: {
  workspaceId: string
  ownerId: string
  name: string
  description?: string
}) {
  return prisma.project.create({
    data: input,
    select: {
      id: true,
      workspaceId: true,
      name: true,
      description: true,
      createdAt: true,
    },
  })
}
```

สร้าง route `server/api/projects/index.post.ts`

```ts
import { createProjectSchema } from '~/server/utils/schemas/project'
import { createProject } from '~/server/services/projects/create-project'
import { getCurrentUser } from '~/server/utils/current-user'

export default defineEventHandler(async (event) => {
  const user = await getCurrentUser(event)

  if (!user) {
    throw createError({ statusCode: 401, statusMessage: 'Unauthorized' })
  }

  const body = await readBody(event)
  const parsed = createProjectSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      statusMessage: 'ข้อมูลไม่ถูกต้อง',
      data: parsed.error.flatten(),
    })
  }

  const project = await createProject({
    workspaceId: parsed.data.workspaceId,
    ownerId: user.id,
    name: parsed.data.name,
    description: parsed.data.description,
  })

  return { project }
})
```

logic ของ route นี้

- ตรวจ user ก่อน
- อ่าน body แล้ว parse ด้วย schema
- เรียก service สร้าง project
- คืน project ที่ select เฉพาะ field ที่ UI ต้องใช้

ทำไมไม่คืนทุก field

- ลด payload
- ลดความเสี่ยงเผลอส่งข้อมูลที่ไม่ควรออกไป
- ทำให้ API contract ชัด


---

<a id="s26"></a>
## 26. API สำหรับ Task

[Go to top](#top)

Task มักมี filter และ state เยอะกว่า Project จึงควรออกแบบ schema ชัดตั้งแต่ต้น

```ts
import { z } from 'zod'

export const createTaskSchema = z.object({
  projectId: z.string().min(1),
  title: z.string().min(2).max(200),
  content: z.string().max(5000).optional(),
  assigneeId: z.string().optional(),
  dueDate: z.string().datetime().optional(),
})
```

ตัวอย่าง route `server/api/tasks/index.post.ts`

```ts
import { prisma } from '~/server/utils/prisma'
import { getCurrentUser } from '~/server/utils/current-user'
import { createTaskSchema } from '~/server/utils/schemas/task'

export default defineEventHandler(async (event) => {
  const user = await getCurrentUser(event)
  if (!user) {
    throw createError({ statusCode: 401, statusMessage: 'Unauthorized' })
  }

  const body = await readBody(event)
  const parsed = createTaskSchema.safeParse(body)

  if (!parsed.success) {
    throw createError({ statusCode: 400, statusMessage: 'Invalid input', data: parsed.error.flatten() })
  }

  const task = await prisma.task.create({
    data: {
      projectId: parsed.data.projectId,
      title: parsed.data.title,
      content: parsed.data.content,
      assigneeId: parsed.data.assigneeId,
      dueDate: parsed.data.dueDate ? new Date(parsed.data.dueDate) : undefined,
    },
  })

  return { task }
})
```

สิ่งที่ต้องคิดเพิ่มสำหรับ task

- ใครสร้างได้
- ใครแก้ status ได้
- ใคร assign งานให้คนอื่นได้
- task ของ workspace หนึ่งต้องมองไม่เห็นจากอีก workspace หนึ่ง

นี่คือเหตุผลว่าทำไม authorization ต้องอยู่ฝั่ง server ไม่ใช่แค่ซ่อนปุ่มใน UI

---

<a id="s27"></a>
## 27. Pagination, filter, sort และ query params

[Go to top](#top)

เมื่อข้อมูลเริ่มมากขึ้น ห้ามโหลดทุกอย่างทีเดียวแล้วค่อย filter ฝั่ง client เพราะช้าและเปลืองทั้ง query และ bandwidth

```ts
import { z } from 'zod'

export const taskQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(10),
  status: z.enum(['BACKLOG', 'TODO', 'IN_PROGRESS', 'REVIEW', 'DONE']).optional(),
  keyword: z.string().trim().optional(),
})
```

ตัวอย่าง route list tasks

```ts
import { prisma } from '~/server/utils/prisma'
import { taskQuerySchema } from '~/server/utils/schemas/task-query'

export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  const parsed = taskQuerySchema.parse(query)

  const where = {
    ...(parsed.status ? { status: parsed.status } : {}),
    ...(parsed.keyword
      ? {
          OR: [
            { title: { contains: parsed.keyword, mode: 'insensitive' } },
            { content: { contains: parsed.keyword, mode: 'insensitive' } },
          ],
        }
      : {}),
  }

  const [items, total] = await Promise.all([
    prisma.task.findMany({
      where,
      skip: (parsed.page - 1) * parsed.pageSize,
      take: parsed.pageSize,
      orderBy: { updatedAt: 'desc' },
    }),
    prisma.task.count({ where }),
  ])

  return {
    items,
    total,
    page: parsed.page,
    pageSize: parsed.pageSize,
  }
})
```

logic

- parse query params ด้วย Zod
- สร้าง `where` object แบบ dynamic ตามค่าที่ส่งมา
- ใช้ `skip` และ `take` สำหรับ pagination
- query `findMany` และ `count` แบบขนานด้วย `Promise.all`

ถ้าทำ pagination ฝั่ง client อย่างเดียวกับข้อมูลหลักของระบบ เมื่อข้อมูลโตขึ้นคุณจะเจอทั้ง performance issue และ UX ที่แย่

---

<a id="s28"></a>
## 28. useFetch และ useAsyncData ใช้อย่างไร

[Go to top](#top)

Nuxt มี built-in data fetching ที่ดีอยู่แล้ว คุณไม่จำเป็นต้องรีบติดตั้งไลบรารีเพิ่มทันที

ตัวอย่าง `useAsyncData` ในหน้า SSR

```vue
<script setup lang="ts">
const { data, pending, error, refresh } = await useAsyncData('dashboard-stats', () =>
  $fetch('/api/dashboard/stats')
)
</script>
```

ตัวอย่าง `useFetch`

```vue
<script setup lang="ts">
const route = useRoute()

const { data, pending, error } = await useFetch('/api/tasks', {
  query: {
    page: route.query.page ?? 1,
    status: route.query.status,
  },
  watch: [() => route.query.page, () => route.query.status],
})
</script>
```

ใช้ต่างกันอย่างไร

- `useAsyncData` ยืดหยุ่นมากเมื่อคุณอยาก define fetcher เอง
- `useFetch` สะดวกเมื่อเรียก HTTP endpoint ตรง ๆ
- ทั้งคู่ผสานกับ SSR ของ Nuxt ได้ดี

error ที่เจอบ่อย

- refetch ไม่ทำงานเพราะไม่ได้ใส่ `watch` ในตัวแปรที่เปลี่ยน
- pending ค้างเพราะ endpoint ไม่คืน response หรือมี unhandled error
- hydration mismatch ถ้าค่า default ฝั่ง server/client ไม่เหมือนกัน


---

<a id="s29"></a>
## 29. Dashboard page และ data flow

[Go to top](#top)

ตัวอย่างหน้า `pages/dashboard.vue`

```vue
<script setup lang="ts">
definePageMeta({
  layout: 'dashboard',
  middleware: ['auth'],
})

const { data, pending, error } = await useAsyncData('dashboard-data', () =>
  $fetch('/api/dashboard/summary')
)
</script>

<template>
  <div class="space-y-6">
    <div>
      <h1 class="text-2xl font-semibold">Dashboard</h1>
      <p class="text-sm text-slate-500">สรุปข้อมูลสำคัญของระบบ</p>
    </div>

    <div v-if="pending" class="grid gap-4 md:grid-cols-3">
      <USkeleton class="h-28 rounded-2xl" />
      <USkeleton class="h-28 rounded-2xl" />
      <USkeleton class="h-28 rounded-2xl" />
    </div>

    <UAlert
      v-else-if="error"
      color="error"
      title="โหลดข้อมูลไม่สำเร็จ"
      description="ลองรีเฟรชหน้าอีกครั้ง"
    />

    <div v-else class="grid gap-4 md:grid-cols-3">
      <UCard>
        <template #header>Projects</template>
        <div class="text-3xl font-semibold">{{ data?.projects }}</div>
      </UCard>
      <UCard>
        <template #header>Tasks</template>
        <div class="text-3xl font-semibold">{{ data?.tasks }}</div>
      </UCard>
      <UCard>
        <template #header>Members</template>
        <div class="text-3xl font-semibold">{{ data?.members }}</div>
      </UCard>
    </div>
  </div>
</template>
```

จุดสำคัญของ dashboard ที่ดี

- มี loading state ที่ชัด
- มี error state
- แสดงสรุปเฉพาะข้อมูลที่ช่วยผู้ใช้ตัดสินใจได้เร็ว
- ไม่ยัดทุกอย่างลงหน้าแรกจนรกเกินไป

logic ของ page นี้คือให้ server สรุปข้อมูล แล้วหน้า dashboard render สิ่งที่สำคัญจริงแทนการดึงข้อมูลดิบจำนวนมากแล้วมาประมวลผลฝั่ง client

---

<a id="s30"></a>
## 30. Upload ไฟล์

[Go to top](#top)

การอัปโหลดไฟล์ที่ดีต้องคิดทั้งเรื่องชนิดไฟล์ ขนาดไฟล์ auth และ metadata

แนวทางที่แนะนำ

- ใช้ provider สำหรับ upload เช่น UploadThing หรือ S3-compatible storage
- หลัง upload สำเร็จ ให้บันทึก metadata ลง database
- เช็ก permission ว่าผู้ใช้มีสิทธิ์แนบไฟล์กับ resource นี้หรือไม่

ตัวอย่างโครง flow

- client ขอ signed/upload config จาก server
- client อัปโหลดไฟล์ไป storage
- server หรือ callback รับผลแล้วสร้าง attachment row ใน database

ตัวอย่าง schema ของ attachment ที่อาจเพิ่มใน Prisma

```prisma
model Attachment {
  id         String   @id @default(cuid())
  taskId      String
  fileName    String
  fileUrl     String
  mimeType    String?
  size        Int?
  createdAt   DateTime @default(now())
  task        Task     @relation(fields: [taskId], references: [id], onDelete: Cascade)

  @@index([taskId])
}
```

error ที่อาจเจอ

- อัปโหลดได้แต่ไม่บันทึก metadata เพราะ callback ไม่เรียก API create attachment
- ผู้ใช้ upload ไฟล์เกินขนาดเพราะไม่ได้ตั้ง limit ฝั่ง provider หรือ server
- ไฟล์ orphan เพราะลบ task แล้วไม่ลบไฟล์ใน storage ตาม policy ที่ตกลงกัน


---

<a id="s31"></a>
## 31. Email workflow ด้วย Resend

[Go to top](#top)

email ที่มักต้องใช้ในระบบจริง

- reset password
- invite สมาชิกเข้า workspace
- แจ้งเตือนว่ามี task ใหม่หรือ mention
- billing receipt หรือ plan change notification

สร้าง client `server/utils/resend.ts`

```ts
import { Resend } from 'resend'

export const resend = new Resend(useRuntimeConfig().resendApiKey)
```

สร้าง service ส่งอีเมลเชิญสมาชิก

```ts
import { resend } from '~/server/utils/resend'

export async function sendInviteEmail(email: string, inviteUrl: string) {
  return resend.emails.send({
    from: 'NuxtBoard <noreply@example.com>',
    to: email,
    subject: 'คำเชิญเข้าร่วม workspace',
    html: `
      <div>
        <h1>คำเชิญเข้าร่วม workspace</h1>
        <p>คลิกปุ่มด้านล่างเพื่อเข้าร่วมระบบ</p>
        <p><a href="${inviteUrl}">เข้าร่วมเลย</a></p>
      </div>
    `,
  })
}
```

logic ที่ควรจำ

- อีเมลเป็น side effect ที่มีโอกาส fail ได้เสมอ
- ถ้าอีเมลสำคัญต่อ business flow มาก อาจต้อง retry หรือใช้ queue
- ห้ามส่งข้อมูลลับลงใน URL แบบไม่มีการป้องกัน

error ที่พบบ่อย

- domain ยังไม่ verify กับ provider
- API key ผิด environment
- ส่ง HTML ไม่ครบจน email client render แปลก


---

<a id="s32"></a>
## 32. Stripe billing และ webhook

[Go to top](#top)

ถ้าระบบมี plan หรือ subscription ควรให้ Stripe เป็น source of truth ด้าน payment status และ sync ข้อมูลกลับมาที่ database ของเรา

สร้าง Stripe client

```ts
import Stripe from 'stripe'

export const stripe = new Stripe(useRuntimeConfig().stripeSecretKey, {
  apiVersion: '2025-02-24.acacia',
})
```

ตัวอย่างสร้าง checkout session

```ts
export default defineEventHandler(async (event) => {
  const body = await readBody(event)

  const session = await stripe.checkout.sessions.create({
    mode: 'subscription',
    line_items: [
      {
        price: body.priceId,
        quantity: 1,
      },
    ],
    success_url: `${useRuntimeConfig().public.appUrl}/billing/success`,
    cancel_url: `${useRuntimeConfig().public.appUrl}/billing`,
  })

  return { url: session.url }
})
```

webhook สำคัญเพราะอะไร

- เพราะคุณไม่ควรเชื่อแค่ redirect success URL จาก browser
- สถานะ subscription อาจเปลี่ยนภายหลัง เช่น canceled, past_due, incomplete
- webhook คือช่องทางที่ Stripe แจ้งเหตุการณ์จริงที่เกิดขึ้น

เหตุการณ์ที่ควรรองรับอย่างน้อย

- `checkout.session.completed`
- `customer.subscription.updated`
- `customer.subscription.deleted`

error ที่พบบ่อย

- verify signature ไม่ผ่านเพราะใช้ secret คนละ environment
- parse body ผิดจนตรวจ webhook signature ไม่ผ่าน
- ฐานข้อมูลไม่ sync เพราะ webhook endpoint ไม่ publicly reachable


---

<a id="s33"></a>
## 33. Authorization และ role-based access

[Go to top](#top)

Authentication บอกว่าใครเป็นใคร แต่ Authorization บอกว่าเขาทำอะไรได้

แนวคิดระดับสิทธิ์

- USER: ใช้งานพื้นฐาน
- EDITOR: แก้ไขข้อมูลบางประเภทได้
- ADMIN: จัดการสมาชิก การตั้งค่า และข้อมูลสำคัญได้

ตัวอย่าง helper

```ts
export function canManageWorkspace(role: string) {
  return role === 'ADMIN' || role === 'EDITOR'
}

export function canAccessAdmin(role: string) {
  return role === 'ADMIN'
}
```

แต่ระบบจริงมักต้องเช็ก ownership เพิ่มด้วย เช่น user เป็นเจ้าของ project หรือเป็น member ของ workspace นี้จริงหรือไม่

ตัวอย่าง server check

```ts
const membership = await prisma.workspaceMember.findFirst({
  where: {
    workspaceId,
    userId: currentUser.id,
  },
})

if (!membership) {
  throw createError({ statusCode: 403, statusMessage: 'Forbidden' })
}
```

ถ้าคุณเช็ก role แต่อย่าลืมเช็ก ownership หรือ membership จะเกิด bug ด้านข้อมูลรั่วข้าม tenant ได้

---

<a id="s34"></a>
## 34. Logging ด้วย Pino

[Go to top](#top)

สร้าง logger กลางใน `server/utils/logger.ts`

```ts
import pino from 'pino'

export const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
})
```

ใช้ logger ใน route

```ts
import { logger } from '~/server/utils/logger'

logger.info({ userId: user.id, projectId }, 'Creating project')
logger.error({ err: error }, 'Failed to create project')
```

ควร log อะไร

- auth failure ที่น่าสงสัย
- unexpected server error
- webhook event ที่สำคัญ
- งานที่ใช้เวลานานผิดปกติ

ไม่ควร log อะไร

- password
- session token เต็ม ๆ
- ข้อมูลบัตรหรือ secret key
- PII เกินจำเป็น

logic ของ logging ที่ดีคือทำให้ทีม trace ปัญหาได้ โดยไม่สร้างข้อมูลรั่วไหลใหม่จาก log เอง

---

<a id="s35"></a>
## 35. Error handling และ API response design

[Go to top](#top)

API ที่ดีไม่ควรคืน error แบบสุ่มไปเรื่อย ๆ

สถานะที่พบบ่อย

- 400: input ไม่ถูกต้อง
- 401: ยังไม่ auth
- 403: auth แล้วแต่ไม่มีสิทธิ์
- 404: ไม่พบ resource
- 409: ชนกับ uniqueness หรือ business conflict
- 500: internal server error

ตัวอย่าง helper

```ts
export function badRequest(message: string, data?: unknown) {
  throw createError({ statusCode: 400, statusMessage: message, data })
}

export function unauthorized(message = 'Unauthorized') {
  throw createError({ statusCode: 401, statusMessage: message })
}

export function forbidden(message = 'Forbidden') {
  throw createError({ statusCode: 403, statusMessage: message })
}
```

ทำไมต้องแยก helper แบบนี้

- ลดการพิมพ์ซ้ำ
- ทำให้ semantics ของ error ชัดขึ้น
- เวลารีวิวโค้ดเห็น intent ได้เร็ว

ข้อควรระวัง

- อย่าคืน stack trace เต็มไปให้ client ใน production
- อย่าซ่อนทุกอย่างไว้ใต้ status 500 เพราะ debug ยากมาก


---

<a id="s36"></a>
## 36. Testing ด้วย Vitest

[Go to top](#top)

ติดตั้งและตั้งค่าเบื้องต้น

```ts
/// <reference types="vitest" />
import { defineNuxtConfig } from 'nuxt/config'

export default defineNuxtConfig({
  test: {
    globals: true,
    environment: 'jsdom',
  },
})
```

ตัวอย่าง unit test ของ schema

```ts
import { describe, expect, it } from 'vitest'
import { signUpSchema } from '~/server/utils/schemas/auth'

describe('signUpSchema', () => {
  it('rejects mismatched passwords', () => {
    const result = signUpSchema.safeParse({
      name: 'Test User',
      email: 'test@example.com',
      password: 'password123',
      confirmPassword: 'password999',
    })

    expect(result.success).toBe(false)
  })
})
```

ควร test อะไรบ้าง

- schema validation
- helper functions
- business rules ใน service layer
- mapping logic หรือ formatter ที่แตกหักง่าย

ถ้าคุณไม่ test อย่างน้อยจุดพวกนี้ เวลา refactor จะกลัวจนไม่กล้าเปลี่ยนอะไร

---

<a id="s37"></a>
## 37. E2E testing ด้วย Playwright

[Go to top](#top)

ตัวอย่าง flow ที่ควรมี e2e

- สมัครสมาชิก
- เข้าสู่ระบบ
- สร้าง project
- สร้าง task
- logout

ตัวอย่าง test

```ts
import { test, expect } from '@playwright/test'

test('user can sign in', async ({ page }) => {
  await page.goto('/sign-in')
  await page.getByLabel('อีเมล').fill('admin@example.com')
  await page.getByLabel('รหัสผ่าน').fill('password123')
  await page.getByRole('button', { name: 'เข้าสู่ระบบ' }).click()

  await expect(page).toHaveURL(/dashboard/)
  await expect(page.getByText('Dashboard')).toBeVisible()
})
```

เหตุผลที่ต้องมี e2e

- เพราะหลาย bug เกิดจาก integration ของหลายชั้นรวมกัน ไม่ใช่ที่ function เดียว
- ช่วยยืนยันว่า flow จริงจากมุมผู้ใช้ยังใช้ได้หลัง refactor หรือ deploy

error ที่พบบ่อย

- selector เปราะเกินไป
- test data ไม่ deterministic
- รันพร้อมกันแล้วชน state กัน


---

<a id="s38"></a>
## 38. Security checklist

[Go to top](#top)

- hash password ทุกครั้ง
- validate input ทุก endpoint
- เช็ก auth และ authorization ฝั่ง server
- ใช้ `httpOnly` cookie สำหรับ session
- ใช้ HTTPS ใน production
- อย่า expose secret ผ่าน `runtimeConfig.public`
- ตั้ง rate limit ใน route เสี่ยง เช่น sign-in, reset password, webhook ตามเหมาะสม
- จัดการ CORS เฉพาะเมื่อจำเป็นและเปิดเท่าที่ต้องใช้

สิ่งที่มักถูกมองข้าม

- ซ่อนปุ่มใน UI ไม่ใช่ security
- error message ที่ละเอียดเกินไปช่วย attacker ได้
- file upload คือช่องโจมตีที่ใหญ่มากถ้าไม่จำกัด mime type และ size


---

<a id="s39"></a>
## 39. Performance และ optimization

[Go to top](#top)

จุดที่ควรระวังใน Nuxt + Prisma

- query relation ลึกเกินจำเป็น
- โหลดทุกอย่างในหน้าเดียว
- ใช้ client-side data flow กับข้อมูลที่ควร SSR
- ไม่มี index ใน field ที่ query บ่อย
- global state ใหญ่เกินจำเป็น

แนวทางปรับปรุง

- ใช้ `select` หรือ `include` เท่าที่จำเป็นใน Prisma
- ทำ pagination ฝั่ง server
- แยก component ใหญ่และโหลดเฉพาะเมื่อจำเป็น
- วิเคราะห์ query ที่ช้าและสร้าง index
- ให้หน้า dashboard ใช้ summary query ไม่ดึงข้อมูลดิบทั้งหมด

จะเกิดอะไรขึ้นถ้าไม่ optimize เลย

- เวลา response จะช้าขึ้นตามข้อมูล
- ค่าใช้จ่าย database และ infra สูงขึ้น
- UX แย่ลงจนทีมแก้ bug ปลายเหตุไม่จบ


---

<a id="s40"></a>
## 40. Deployment และ production checklist

[Go to top](#top)

ก่อน deploy ควรเตรียมสิ่งเหล่านี้

- env variables ครบทุกตัว
- database production พร้อมและ backup ได้
- รัน `prisma migrate deploy` ได้
- ทดสอบ auth, upload, email, stripe webhook บน environment จริง
- มี logging และ monitoring ขั้นต้น

ตัวอย่าง Dockerfile แบบย่อ

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable && pnpm build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.output ./.output
CMD ["node", ".output/server/index.mjs"]
```

ทำไม deployment ต้องคิดเรื่อง migrate ด้วย

- เพราะ code ใหม่อาจคาดหวัง schema ใหม่
- ถ้า deploy code ก่อนแต่ migration ยังไม่ถึง API จะพังทันทีในบาง route

error ที่พบบ่อย

- runtime config ไม่ครบใน production
- webhook ชี้ URL เก่า
- database production ไม่มี migration ล่าสุด


---

<a id="s41"></a>
## 41. Troubleshooting ที่พบบ่อย

[Go to top](#top)

<a id="s41-1"></a>
### 41.1 Prisma ต่อฐานข้อมูลไม่ได้

[Go to top](#top)

- อาการ: Prisma ต่อฐานข้อมูลไม่ได้
- วิธีเช็ก: ตรวจว่า PostgreSQL รันอยู่, `DATABASE_URL` ถูก, port ไม่ชน และ container พร้อมแล้ว
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง

<a id="s41-2"></a>
### 41.2 cookie ไม่ติดหลัง login

[Go to top](#top)

- อาการ: cookie ไม่ติดหลัง login
- วิธีเช็ก: ตรวจ `secure`, `sameSite`, origin/port และ browser devtools ที่ tab Application
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง

<a id="s41-3"></a>
### 41.3 redirect loop ระหว่าง sign-in กับ dashboard

[Go to top](#top)

- อาการ: redirect loop ระหว่าง sign-in กับ dashboard
- วิธีเช็ก: เช็ก middleware ว่ารอ `fetchMe()` แล้วจริง และ API `/auth/me` คืน user ถูกต้อง
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง

<a id="s41-4"></a>
### 41.4 hydration mismatch

[Go to top](#top)

- อาการ: hydration mismatch
- วิธีเช็ก: เช็กว่าค่า default ฝั่ง server กับ client ต่างกันหรือไม่ และมี code ที่อิง browser-only API เร็วเกินไปหรือไม่
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง

<a id="s41-5"></a>
### 41.5 Tailwind หรือ Nuxt UI ไม่ขึ้น

[Go to top](#top)

- อาการ: Tailwind หรือ Nuxt UI ไม่ขึ้น
- วิธีเช็ก: ตรวจ `nuxt.config.ts`, restart dev server และเช็กว่าไฟล์ CSS ถูกโหลดจริง
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง

<a id="s41-6"></a>
### 41.6 Stripe webhook ไม่เข้า

[Go to top](#top)

- อาการ: Stripe webhook ไม่เข้า
- วิธีเช็ก: ตรวจ public URL, secret, raw body handling และ event configuration
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง

<a id="s41-7"></a>
### 41.7 seed พัง

[Go to top](#top)

- อาการ: seed พัง
- วิธีเช็ก: ดูว่ามี relation dependency ที่สร้างไม่ครบหรือไม่ และมี unique constraint ชนหรือเปล่า
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง

<a id="s41-8"></a>
### 41.8 query ช้า

[Go to top](#top)

- อาการ: query ช้า
- วิธีเช็ก: ดู Prisma query, index, count query และโหลด relation เกินจำเป็นหรือไม่
- แนวทางแก้: เริ่มจาก reproduction ที่เล็กที่สุดก่อน แล้วไล่จาก config, logs, request payload, database state และ code path ที่เกี่ยวข้อง


---

<a id="s42"></a>
## 42. คำสั่งที่ใช้บ่อย

[Go to top](#top)

```bash
pnpm dev
```

```bash
pnpm build
```

```bash
pnpm preview
```

```bash
pnpm prisma migrate dev --name init
```

```bash
pnpm prisma migrate deploy
```

```bash
pnpm prisma generate
```

```bash
pnpm prisma studio
```

```bash
pnpm prisma db seed
```

```bash
docker compose up -d
```

```bash
docker compose down
```

```bash
pnpm vitest
```

```bash
pnpm playwright test
```


---

<a id="s43"></a>
## 43. Glossary และคำสำคัญ

[Go to top](#top)

- `SSR`: Server-Side Rendering คือการ render HTML ที่ฝั่ง server ก่อนส่งไป browser
- `Hydration`: ขั้นตอนที่ Vue รับ HTML ที่ server render มาแล้วผูก event และ state ให้กลายเป็นแอปที่ interactive
- `Prisma Client`: ตัว client ที่ generate จาก schema เพื่อ query database แบบ type-safe
- `Migration`: ชุดการเปลี่ยน schema ของฐานข้อมูลที่เก็บเป็นประวัติ
- `Session`: ข้อมูลที่ใช้ระบุตัวผู้ใช้ข้าม request หลายครั้ง
- `Cookie`: ข้อมูลขนาดเล็กที่ browser เก็บและส่งกลับไปกับ request
- `RBAC`: Role-Based Access Control การกำหนดสิทธิ์จาก role
- `Composable`: ฟังก์ชัน reusable ใน Vue/Nuxt ที่รวม logic stateful ไว้ใช้ซ้ำ
- `Store`: ศูนย์กลาง state ที่แชร์หลายส่วนของแอป
- `Webhook`: HTTP callback ที่ third-party ส่ง event กลับมาหาเรา

---

<a id="s44"></a>
## 44. สรุปแนวคิดการทำงานของทั้งระบบ

[Go to top](#top)

ถ้าสรุป flow ของระบบนี้แบบสั้นแต่ครบ จะเป็นดังนี้

- Nuxt รับหน้าที่ทั้ง frontend และ server API
- Prisma เป็น data layer สำหรับ PostgreSQL
- ผู้ใช้สมัครสมาชิกผ่าน form ที่ validate ด้วย Zod + vee-validate
- server hash password และเก็บ user ลง database
- ตอน login server สร้าง session token และ set cookie
- ทุก API ที่ต้อง auth จะอ่าน current user จาก session cookie แล้วเช็กสิทธิ์
- Pinia และ composables ช่วยจัด state และ logic ฝั่ง client
- Nuxt UI และ Tailwind ช่วยให้ UI เป็นระบบและขยายต่อได้
- UploadThing, Resend, Stripe เป็น side systems ที่ผูกเข้ากับ flow หลักผ่าน server routes และ services
- Vitest, Playwright, logging, security และ deployment checklist ทำให้ระบบพร้อมใช้งานจริงมากขึ้น

สิ่งสำคัญที่สุดไม่ใช่แค่ให้โค้ดรันได้ แต่ต้องเข้าใจว่าทำไมมันต้องออกแบบแบบนี้

- validation เพื่อกันข้อมูลเสียตั้งแต่ขอบระบบ
- session เพื่อระบุตัวผู้ใช้ข้าม request
- authorization เพื่อกันข้อมูลรั่วหรือ mutation ที่ไม่ควรเกิด
- services เพื่อรวม business logic และทำให้ test ง่าย
- UI states เพื่อให้ผู้ใช้เข้าใจว่าระบบกำลังทำอะไร
- migration และ deployment discipline เพื่อให้ production ปลอดภัยกว่าเดิม

ถ้าคุณใช้เอกสารนี้เป็นฐานแล้วต่อยอดทีละ feature โดยยังรักษาหลักการเหล่านี้ไว้ ระบบจะโตได้โดยไม่พังง่าย

<a id="appendix-1"></a>
## A. Setup Checklist แบบทีละขั้น

[Go to top](#top)

- สร้างโปรเจ็กต์ Nuxt
- ติดตั้ง dependency หลัก
- เปิด modules ใน `nuxt.config.ts`
- สร้าง `docker-compose.yml`
- ตั้ง `.env` และ `runtimeConfig`
- initialize Prisma
- เขียน schema
- รัน migration
- สร้าง prisma client util
- seed ข้อมูล
- เขียน auth APIs
- สร้าง auth composable
- ผูก route middleware
- สร้าง dashboard layout
- สร้าง forms และ APIs สำหรับ project/task
- เพิ่ม upload/email/billing ตามจำเป็น
- เขียน tests
- เตรียม deploy

<a id="appendix-2"></a>
## B. Architecture Decision Notes

[Go to top](#top)

- ใช้ session ใน database แทน JWT ล้วนเพื่อให้ revoke session ได้ง่าย
- ใช้ Prisma เพราะ schema ชัดและ type-safe
- ใช้ Nuxt UI เพื่อเริ่ม dashboard ได้เร็วแต่ยังปรับต่อได้
- ใช้ Zod เป็น validation source of truth
- ใช้ composables สำหรับ shared logic และใช้ Pinia เฉพาะ state ที่แชร์จริง
- แยก services ออกจาก route files เพื่อให้ business logic test และ reuse ได้

<a id="appendix-3"></a>
## C. Common Error Matrix

[Go to top](#top)

- 401 จาก API ส่วนใหญ่เกิดจากไม่มี cookie session หรือ session หมดอายุ
- 403 เกิดจาก auth แล้วแต่ role/membership ไม่พอ
- 409 มักเกิดจาก unique constraint เช่น email หรือ slug ซ้ำ
- Prisma P1001 มักเกิดจาก database ติดต่อไม่ได้
- Hydration mismatch มักเกิดจากค่าฝั่ง server/client ไม่ตรง
- Stripe webhook verify ไม่ผ่านมักเกิดจาก secret ผิดหรือ body ถูก parse ไปก่อน

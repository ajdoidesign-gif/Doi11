# PRD: เว็บไซต์กิจกรรมเปิดบ้านราชมงคล  
## คณะศิลปกรรมและสถาปัตยกรรมศาสตร์ มทร.ล้านนา

**เวอร์ชัน:** 1.0  
**วันที่:** กุมภาพันธ์ 2026  
**Tech Stack:** Next.js 14 (App Router) + Supabase + Vercel  

---

## 1. ภาพรวมโปรเจค (Project Overview)

### วัตถุประสงค์
พัฒนาเว็บไซต์สำหรับกิจกรรม **"เปิดบ้านราชมงคล"** ของคณะศิลปกรรมและสถาปัตยกรรมศาสตร์ มทร.ล้านนา เพื่อให้นักเรียนลงทะเบียนเข้าร่วมกิจกรรมของแต่ละหลักสูตร รวมถึงระบบแอดมินสำหรับจัดการและดูข้อมูล

### กลุ่มผู้ใช้งาน
- **นักเรียน** (Public): ดูข้อมูลกิจกรรมและลงทะเบียน
- **เจ้าหน้าที่/แอดมิน** (Admin): ดูแดชบอร์ด จัดการกิจกรรม คณะ และข้อมูลผู้ลงทะเบียน

---

## 2. Features & Requirements

### 2.1 หน้าสาธารณะ (Public Pages)

#### หน้าแรก (Landing Page)
- Hero section พร้อมชื่องาน วันที่ จัดงาน และ CTA ปุ่ม "ลงทะเบียนเข้าร่วม"
- แสดงรายการกิจกรรมของแต่ละหลักสูตร พร้อมรูปภาพ คำอธิบาย และจำนวนที่นั่ง
- Section "เกี่ยวกับคณะ" พร้อมลิงก์ไปยังเว็บคณะ
- ส่วน FAQ และ Map / วิธีเดินทาง
- Footer พร้อม contact info

#### หน้าลงทะเบียน (Registration Form)
- ฟอร์มเก็บข้อมูลนักเรียน:
  - ชื่อ-นามสกุล (required)
  - เบอร์โทรศัพท์ (required, validation)
  - โรงเรียน (required)
  - หลักสูตรที่สนใจ อันดับ 1–3 (dropdown, optional สำหรับ 2 และ 3)
  - กิจกรรมที่ต้องการเข้าร่วม (checkbox หลายตัวเลือก, อย่างน้อย 1)
  - ทราบข่าวสารจากที่ใด (radio/checkbox)
- ระบบ validation ฝั่ง client และ server
- แสดง loading state ขณะส่งข้อมูล
- หน้า success confirmation หลังลงทะเบียนสำเร็จ พร้อมสรุปกิจกรรมที่เลือก
- ป้องกัน duplicate (เบอร์โทร + event)

#### หน้ากิจกรรม (Activities Page)
- แสดงรายละเอียดกิจกรรมทุกหลักสูตร
- Filter ตามหลักสูตร / วันที่

### 2.2 ระบบแอดมิน (Admin Dashboard)

#### Authentication
- Login ด้วย Email + Password ผ่าน Supabase Auth
- Route protection (middleware)
- Role-based: `admin` / `super_admin`

#### Dashboard Overview
- จำนวนผู้ลงทะเบียนทั้งหมด (real-time)
- Breakdown ตามหลักสูตร / กิจกรรม
- กราฟแนวโน้มการลงทะเบียนรายวัน
- ที่มาของข่าวสาร (pie chart)
- ตารางผู้ลงทะเบียนล่าสุด

#### จัดการกิจกรรม (Activity Management)
- CRUD: เพิ่ม / แก้ไข / ลบ กิจกรรม
- ข้อมูลกิจกรรม: ชื่อ, หลักสูตร, คำอธิบาย, วันเวลา, สถานที่, จำนวนที่นั่งสูงสุด, รูปภาพ
- Toggle เปิด/ปิดรับลงทะเบียน

#### จัดการหลักสูตร (Program Management)
- CRUD: เพิ่ม / แก้ไข / ลบ หลักสูตร
- ข้อมูล: ชื่อหลักสูตร, คำย่อ, สี (color code), icon

#### จัดการผู้ลงทะเบียน (Registrant Management)
- ตารางข้อมูลผู้ลงทะเบียนพร้อม search, filter, sort, pagination
- ดูรายละเอียดผู้ลงทะเบียนแต่ละคน
- Export ข้อมูลเป็น CSV / Excel
- ลบ / แก้ไขรายการ

---

## 3. การออกแบบ UI/UX

### แนวทาง Design
- **สไตล์:** Modern Creative — ผสมผสานความเป็น Art & Design กับ Clean UI
- **Color Palette:**
  - Primary: `#1A1A2E` (Deep Navy)
  - Accent: `#E94560` (Crimson Red — สื่อถึงความสร้างสรรค์)
  - Secondary: `#F5A623` (Golden Amber)
  - Background: `#F8F4EF` (Warm Cream)
  - Text: `#2D2D2D`
- **Typography:** 
  - Display: `Playfair Display` (ความเป็นศิลปะ)
  - Body: `Noto Sans Thai` + `DM Sans` (อ่านง่าย)
- **UI Elements:** Glassmorphism cards, smooth transitions, hover effects
- **Mobile First:** Responsive ทุกขนาดหน้าจอ

---

## 4. Database Design (Supabase / PostgreSQL)

### ERD Overview

```
programs (1) ──────< (N) activities
programs (1) ──────< (N) registrant_programs (top choices)
students (1) ──────< (N) registrations
registrations (1) ──< (N) registration_activities
activities (1) ──────< (N) registration_activities
```

---

### Tables

#### `programs` — หลักสูตร
```sql
CREATE TABLE programs (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT NOT NULL,                    -- ชื่อหลักสูตรเต็ม
  short_name  TEXT NOT NULL,                    -- ชื่อย่อ เช่น "สถาปัตย์", "ทัศนศิลป์"
  slug        TEXT UNIQUE NOT NULL,             -- URL slug
  color       TEXT DEFAULT '#E94560',           -- Hex color สำหรับ UI
  icon        TEXT,                             -- emoji หรือ icon name
  description TEXT,
  is_active   BOOLEAN DEFAULT true,
  sort_order  INT DEFAULT 0,
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);
```

**ข้อมูลตัวอย่าง (seed):**

| slug | name | short_name |
|------|------|------------|
| `architecture` | สถาปัตยกรรม | สถาปัตย์ |
| `interior` | สถาปัตยกรรมภายใน | อินทีเรีย |
| `fine-arts` | ทัศนศิลป์ | ทัศนศิลป์ |
| `industrial-design` | ออกแบบอุตสาหกรรม | อุตสาหกรรม |
| `communication-design` | ออกแบบสื่อสาร | สื่อสาร |
| `fashion-design` | ออกแบบแฟชั่น สิ่งทอ และเครื่องประดับ | แฟชั่น |
| `ceramic-technology` | เทคโนโลยีเซรามิกส์ | เซรามิกส์ |
| `packaging-design` | ออกแบบบรรจุภัณฑ์ | บรรจุภัณฑ์ |
| `digital-printing` | สื่อสิ่งพิมพ์ดิจิทัล | สื่อพิมพ์ |

---

#### `activities` — กิจกรรม
```sql
CREATE TABLE activities (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  program_id      UUID REFERENCES programs(id) ON DELETE CASCADE,
  name            TEXT NOT NULL,                -- ชื่อกิจกรรม เช่น "Arch RMUTL เปิดบ้านสถาปัตย์"
  display_name    TEXT,                         -- ชื่อแสดงผล (ถ้าต่างจาก name)
  description     TEXT,
  location        TEXT,                         -- สถานที่จัดกิจกรรม
  event_date      DATE,
  start_time      TIME,
  end_time        TIME,
  max_capacity    INT,                          -- จำนวนที่รับสูงสุด (NULL = ไม่จำกัด)
  image_url       TEXT,
  is_active       BOOLEAN DEFAULT true,         -- เปิด/ปิดรับลงทะเบียน
  sort_order      INT DEFAULT 0,
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now()
);
```

**ข้อมูลตัวอย่าง (seed) — จากข้อมูล CSV:**

| name (display) | program |
|---|---|
| Arch RMUTL เปิดบ้านสถาปัตย์ติดดาว : ขีด วัด ปั๊ดโม | สถาปัตยกรรม |
| "Int Home" เลือกสไตล์ที่คุณอยากเป็น | สถาปัตยกรรมภายใน |
| วาดเส้นทัศนศิลป์ | ทัศนศิลป์ |
| I-Design 2025 | ออกแบบอุตสาหกรรม |
| บ้านออกแบบสื่อสาร | ออกแบบสื่อสาร |
| fashion DIY (สิ่งทอ และเครื่องประดับ) | ออกแบบแฟชั่น |
| Crafted by Clay, Inspired by Art | เทคโนโลยีเซรามิกส์ |
| Workshop เผาท์ พับ แพค | ออกแบบบรรจุภัณฑ์ |
| Paper Art | สื่อสิ่งพิมพ์ดิจิทัล |

---

#### `students` — ข้อมูลนักเรียน (deduplicated by phone)
```sql
CREATE TABLE students (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  first_name  TEXT NOT NULL,
  last_name   TEXT NOT NULL,
  phone       TEXT NOT NULL,                    -- ใช้เป็น unique identifier
  school_name TEXT NOT NULL,
  source      TEXT,                             -- ทราบข่าวสารจากที่ใด
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now(),
  CONSTRAINT uq_students_phone UNIQUE (phone)
);
```

---

#### `registrations` — การลงทะเบียนแต่ละครั้ง
```sql
CREATE TABLE registrations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id      UUID REFERENCES students(id) ON DELETE CASCADE,
  event_edition   TEXT DEFAULT '2026',          -- ปีการศึกษา/รุ่นของงาน
  program_choice_1  UUID REFERENCES programs(id),  -- หลักสูตรที่สนใจ อันดับ 1
  program_choice_2  UUID REFERENCES programs(id),  -- หลักสูตรที่สนใจ อันดับ 2
  program_choice_3  UUID REFERENCES programs(id),  -- หลักสูตรที่สนใจ อันดับ 3
  notes           TEXT,                         -- หมายเหตุเพิ่มเติม
  submitted_at    TIMESTAMPTZ DEFAULT now(),
  ip_address      TEXT,                         -- สำหรับ rate limiting / fraud detection
  CONSTRAINT uq_registration_student_edition UNIQUE (student_id, event_edition)
);
```

---

#### `registration_activities` — กิจกรรมที่เลือก (many-to-many)
```sql
CREATE TABLE registration_activities (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  registration_id  UUID REFERENCES registrations(id) ON DELETE CASCADE,
  activity_id      UUID REFERENCES activities(id) ON DELETE CASCADE,
  created_at       TIMESTAMPTZ DEFAULT now(),
  CONSTRAINT uq_reg_activity UNIQUE (registration_id, activity_id)
);
```

---

#### `admin_users` — แอดมิน (จัดการผ่าน Supabase Auth)
```sql
-- ใช้ Supabase Auth สำหรับ authentication
-- เพิ่ม metadata ใน profiles table
CREATE TABLE admin_profiles (
  id          UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  full_name   TEXT,
  role        TEXT DEFAULT 'admin' CHECK (role IN ('admin', 'super_admin')),
  created_at  TIMESTAMPTZ DEFAULT now()
);
```

---

### Views ที่แนะนำ

```sql
-- สรุปยอดลงทะเบียนตามกิจกรรม
CREATE VIEW v_activity_registration_count AS
SELECT 
  a.id,
  a.name,
  p.short_name AS program,
  COUNT(ra.id) AS total_registrations,
  a.max_capacity,
  CASE 
    WHEN a.max_capacity IS NOT NULL 
    THEN ROUND(COUNT(ra.id)::NUMERIC / a.max_capacity * 100, 1)
    ELSE NULL
  END AS fill_percentage
FROM activities a
LEFT JOIN programs p ON a.program_id = p.id
LEFT JOIN registration_activities ra ON a.id = ra.activity_id
GROUP BY a.id, a.name, p.short_name, a.max_capacity;

-- ข้อมูลผู้ลงทะเบียนแบบเต็ม
CREATE VIEW v_registrations_full AS
SELECT 
  r.id AS registration_id,
  s.first_name,
  s.last_name,
  s.phone,
  s.school_name,
  s.source,
  p1.short_name AS choice_1,
  p2.short_name AS choice_2,
  p3.short_name AS choice_3,
  ARRAY_AGG(a.name ORDER BY a.name) AS selected_activities,
  r.submitted_at
FROM registrations r
JOIN students s ON r.student_id = s.id
LEFT JOIN programs p1 ON r.program_choice_1 = p1.id
LEFT JOIN programs p2 ON r.program_choice_2 = p2.id
LEFT JOIN programs p3 ON r.program_choice_3 = p3.id
LEFT JOIN registration_activities ra ON r.id = ra.registration_id
LEFT JOIN activities a ON ra.activity_id = a.id
GROUP BY r.id, s.first_name, s.last_name, s.phone, s.school_name, s.source,
         p1.short_name, p2.short_name, p3.short_name, r.submitted_at;
```

---

### Row Level Security (RLS)

```sql
-- students: อ่านได้เฉพาะ admin, insert ได้จาก anon (ผ่าน function)
ALTER TABLE students ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Admin can read all students"
  ON students FOR SELECT
  TO authenticated
  USING (EXISTS (SELECT 1 FROM admin_profiles WHERE id = auth.uid()));

-- ใช้ Supabase Edge Function / RPC สำหรับ public registration เพื่อ bypass RLS อย่างปลอดภัย

-- activities: อ่านได้ทุกคน (is_active = true), แก้ไขได้เฉพาะ admin
ALTER TABLE activities ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Public can view active activities"
  ON activities FOR SELECT
  TO anon, authenticated
  USING (is_active = true);

CREATE POLICY "Admin can manage activities"
  ON activities FOR ALL
  TO authenticated
  USING (EXISTS (SELECT 1 FROM admin_profiles WHERE id = auth.uid()));
```

---

## 5. Supabase RPC Function (Safe Registration)

```sql
-- ฟังก์ชันสำหรับลงทะเบียน ทำงาน atomically
CREATE OR REPLACE FUNCTION submit_registration(
  p_first_name      TEXT,
  p_last_name       TEXT,
  p_phone           TEXT,
  p_school_name     TEXT,
  p_source          TEXT,
  p_program_choice_1 UUID,
  p_program_choice_2 UUID DEFAULT NULL,
  p_program_choice_3 UUID DEFAULT NULL,
  p_activity_ids    UUID[]
)
RETURNS JSON
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  v_student_id    UUID;
  v_registration_id UUID;
  v_activity_id   UUID;
BEGIN
  -- Upsert student
  INSERT INTO students (first_name, last_name, phone, school_name, source)
  VALUES (p_first_name, p_last_name, p_phone, p_school_name, p_source)
  ON CONFLICT (phone) DO UPDATE
    SET first_name = EXCLUDED.first_name,
        last_name = EXCLUDED.last_name,
        school_name = EXCLUDED.school_name,
        updated_at = now()
  RETURNING id INTO v_student_id;

  -- Insert registration
  INSERT INTO registrations (student_id, program_choice_1, program_choice_2, program_choice_3)
  VALUES (v_student_id, p_program_choice_1, p_program_choice_2, p_program_choice_3)
  RETURNING id INTO v_registration_id;

  -- Insert activity selections
  FOREACH v_activity_id IN ARRAY p_activity_ids LOOP
    INSERT INTO registration_activities (registration_id, activity_id)
    VALUES (v_registration_id, v_activity_id)
    ON CONFLICT DO NOTHING;
  END LOOP;

  RETURN json_build_object('success', true, 'registration_id', v_registration_id);
EXCEPTION WHEN unique_violation THEN
  RETURN json_build_object('success', false, 'error', 'already_registered');
END;
$$;
```

---

## 6. โครงสร้างโปรเจค Next.js

```
rmutl-openhouse/
├── app/
│   ├── (public)/
│   │   ├── page.tsx                  # Landing page
│   │   ├── register/
│   │   │   ├── page.tsx              # Registration form
│   │   │   └── success/page.tsx      # Confirmation page
│   │   └── activities/page.tsx       # Activity listing
│   ├── admin/
│   │   ├── login/page.tsx
│   │   ├── dashboard/page.tsx        # Overview + charts
│   │   ├── registrants/
│   │   │   ├── page.tsx              # Table + search
│   │   │   └── [id]/page.tsx         # Detail view
│   │   ├── activities/
│   │   │   ├── page.tsx
│   │   │   └── [id]/page.tsx
│   │   └── programs/page.tsx
│   ├── api/
│   │   ├── register/route.ts         # POST registration
│   │   └── export/route.ts           # CSV export
│   └── layout.tsx
├── components/
│   ├── public/
│   │   ├── HeroSection.tsx
│   │   ├── ActivityCard.tsx
│   │   ├── RegistrationForm.tsx
│   │   └── SuccessModal.tsx
│   └── admin/
│       ├── DashboardStats.tsx
│       ├── RegistrantsTable.tsx
│       ├── ActivityForm.tsx
│       └── Charts/
├── lib/
│   ├── supabase/
│   │   ├── client.ts                 # Browser client
│   │   └── server.ts                 # Server client (cookies)
│   ├── validations/
│   │   └── registration.ts           # Zod schemas
│   └── utils.ts
├── middleware.ts                      # Auth protection for /admin
├── .env.local
└── supabase/
    ├── migrations/
    │   ├── 001_create_tables.sql
    │   ├── 002_rls_policies.sql
    │   ├── 003_functions.sql
    │   └── 004_seed_data.sql
    └── seed.sql
```

---

## 7. Environment Variables

```env
# .env.local
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...    # ใช้เฉพาะ server-side

NEXT_PUBLIC_SITE_URL=https://openhouse.rmutl-faa.ac.th
NEXT_PUBLIC_EVENT_YEAR=2026
```

---

## 8. Deployment (Vercel)

### Checklist
- [ ] Connect GitHub repo กับ Vercel
- [ ] ตั้งค่า Environment Variables ใน Vercel Dashboard
- [ ] เปิด Analytics ใน Vercel
- [ ] ตั้งค่า Custom Domain
- [ ] เปิด Edge Runtime สำหรับ middleware
- [ ] ตั้งค่า Supabase Auth → Redirect URLs ให้ตรงกับ domain จริง

### Supabase Settings
- [ ] เปิด Email Auth สำหรับ admin
- [ ] ตั้งค่า RLS บนทุก table
- [ ] สร้าง Indexes บน `phone`, `submitted_at`, `program_id`
- [ ] เปิด Realtime สำหรับ `registrations` table (dashboard live update)

---

## 9. Non-Functional Requirements

| ด้าน | เป้าหมาย |
|------|----------|
| Performance | Lighthouse Score ≥ 90, FCP < 2s |
| Availability | 99.9% uptime ผ่าน Vercel Edge |
| Security | HTTPS only, RLS on all tables, rate limiting on /api/register |
| Accessibility | WCAG 2.1 AA, keyboard navigation, proper ARIA labels |
| SEO | OG tags, sitemap, Thai language meta |
| Mobile | Fully responsive, touch-friendly form |

---

## 10. Milestones

| Phase | งาน | ระยะเวลาโดยประมาณ |
|-------|-----|------------------|
| **Phase 1** | Setup Next.js + Supabase + Schema + Seed data | 2 วัน |
| **Phase 2** | Landing page + Registration form + Success page | 3 วัน |
| **Phase 3** | Admin auth + Dashboard + Registrant table | 3 วัน |
| **Phase 4** | Admin CRUD activities + programs | 2 วัน |
| **Phase 5** | Export CSV + Charts + Fine-tuning UI | 2 วัน |
| **Phase 6** | Testing + Bug fixes + Deploy | 1 วัน |
| **รวม** | | **~2 สัปดาห์** |

---

## 11. Future Enhancements (v2)

- ระบบ QR Code สำหรับ check-in วันงาน
- Email / SMS confirmation อัตโนมัติ
- ระบบ waitlist เมื่อกิจกรรมเต็ม
- หน้า portfolio showcase ของนักศึกษา
- Multi-language support (TH/EN)
- LINE Notify แจ้งเตือนแอดมินเมื่อมีผู้ลงทะเบียนใหม่

---

*PRD นี้จัดทำสำหรับโปรเจค เว็บไซต์กิจกรรมเปิดบ้านราชมงคล คณะศิลปกรรมและสถาปัตยกรรมศาสตร์ มทร.ล้านนา*

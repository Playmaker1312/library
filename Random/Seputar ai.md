# Apa Itu AI Agent Skill?

**AI Agent Skill adalah kemampuan khusus yang diberikan kepada AI Agent agar bisa menjalankan tugas tertentu secara otomatis, terarah, dan konsisten.**

Supaya mudah dipahami, kita mulai dari konsep dasarnya terlebih dahulu.

## 1. Memahami AI, AI Agent, dan AI Agent Skill

Ketiganya memiliki peran yang berbeda.

### A. AI (Artificial Intelligence)

AI adalah teknologi yang dapat memahami informasi, menjawab pertanyaan, menghasilkan teks, menganalisis data, dan membantu menyelesaikan masalah.

Contohnya adalah ChatGPT.

Kamu bertanya:

> "Bagaimana cara membuat website?"

AI akan menjelaskan langkah-langkah membuat website.

Namun, AI dalam bentuk chatbot biasa umumnya hanya memberikan jawaban, bukan secara otomatis menjalankan seluruh proses pembuatan website.

### B. AI Agent

**AI Agent adalah sistem AI yang dapat mengambil tindakan untuk mencapai tujuan tertentu dengan memanfaatkan tools, data, dan instruksi.**

Misalnya kamu memberikan perintah:

> "Buatkan website portofolio, jalankan di localhost, periksa apakah ada error, lalu perbaiki jika ditemukan masalah."

AI Agent yang memiliki akses ke tools yang sesuai dapat:

1. Memahami kebutuhan website.
2. Membuat struktur folder.
3. Menulis kode HTML, CSS, dan JavaScript.
4. Menjalankan perintah terminal.
5. Menjalankan website.
6. Memeriksa error.
7. Memperbaiki kode.
8. Memberikan laporan hasil pekerjaan.

Jadi, perbedaannya:

**AI biasa → Menjawab pertanyaan.**

**AI Agent → Dapat menjalankan tindakan untuk menyelesaikan tugas.**

Tentu saja, kemampuan AI Agent bergantung pada tools dan izin akses yang diberikan.

### C. AI Agent Skill

Sekarang kita masuk ke pembahasan utama.

**AI Agent Skill adalah paket instruksi, pengetahuan, atau prosedur yang membantu AI Agent mengerjakan tugas tertentu.**

Dalam ekosistem coding agent seperti Claude Code dan beberapa platform agent lainnya, skill sering dibuat dalam bentuk file Markdown bernama `SKILL.md`.

Contohnya:

Kamu mempunyai AI Agent untuk membantu pekerjaan programming.

Kamu bisa membuat beberapa skill:

|Skill|Fungsi|
|---|---|
|frontend-skill|Membantu membuat tampilan website|
|backend-skill|Membantu membuat API dan backend|
|database-skill|Membantu merancang database|
|testing-skill|Membantu melakukan pengujian|
|security-skill|Membantu memeriksa keamanan kode|
|documentation-skill|Membantu membuat dokumentasi|

Dengan adanya skill, AI Agent memiliki panduan khusus tentang bagaimana suatu pekerjaan seharusnya dilakukan.

**Analogi sederhananya:**

Bayangkan AI Agent adalah seorang karyawan.

Sedangkan skill adalah SOP (Standard Operating Procedure) atau panduan kerja karyawan tersebut.

Misalnya:

- AI Agent = Programmer.
- Skill frontend = SOP membuat tampilan website.
- Skill backend = SOP membuat API.
- Skill database = SOP mengelola database.

Dengan SOP tersebut, programmer mempunyai pedoman kerja yang lebih jelas.

---

# 2. Apa Fungsi AI Agent Skill?

Ada beberapa fungsi utama AI Agent Skill.

### A. Memberikan keahlian khusus kepada AI Agent

Misalnya kamu ingin AI Agent yang ahli membuat website menggunakan:

- Next.js
- TypeScript
- Tailwind CSS
- Shadcn UI

Kamu dapat membuat skill berisi aturan:

Markdown

```
# Frontend Development Skill

Ketika membuat aplikasi frontend:

1. Gunakan Next.js App Router.
2. Gunakan TypeScript.
3. Gunakan Tailwind CSS.
4. Gunakan Shadcn UI untuk komponen.
5. Gunakan struktur folder yang modular.
6. Pastikan responsive.
7. Terapkan clean code.
```

Ketika skill digunakan, AI Agent mempunyai panduan untuk mengikuti teknologi dan standar tersebut.

### B. Membuat hasil pekerjaan lebih konsisten

Tanpa skill, AI Agent mungkin menghasilkan kode dengan pendekatan berbeda setiap kali diminta.

Misalnya:

Permintaan pertama:

> Buatkan halaman login.

AI menggunakan CSS biasa.

Permintaan kedua:

> Buatkan halaman dashboard.

AI menggunakan Tailwind CSS.

Permintaan ketiga:

> Buatkan halaman profile.

AI menggunakan Bootstrap.

Hasilnya tidak konsisten.

Dengan skill, kamu bisa menetapkan:

Markdown

```
# UI Development Rules

Semua halaman wajib:

- Menggunakan Tailwind CSS.
- Menggunakan komponen Shadcn UI.
- Mendukung dark mode.
- Responsive untuk mobile dan desktop.
- Menggunakan desain minimalis.
```

Dengan begitu, AI Agent memiliki standar yang sama untuk setiap tugas.

### C. Mengurangi instruksi yang berulang

Tanpa skill, kamu mungkin harus selalu menulis:

> Buatkan website menggunakan Next.js, TypeScript, Tailwind CSS, Shadcn UI, gunakan clean architecture, responsive, dan perhatikan performa.

Dengan skill, kamu cukup memberikan instruksi:

> Buatkan halaman dashboard menggunakan frontend skill.

Agent yang mendukung mekanisme skill dapat membaca instruksi dari skill tersebut.

### D. Mengotomatiskan workflow

Skill juga bisa berisi tahapan kerja.

Misalnya skill untuk code review:

Markdown

```
# Code Review Skill

Ketika melakukan code review:

1. Baca kode yang akan diperiksa.
2. Identifikasi bug.
3. Periksa potensi masalah keamanan.
4. Evaluasi performa.
5. Periksa kualitas kode.
6. Berikan rekomendasi.
7. Buat laporan hasil review.
```

Dengan demikian, AI Agent mempunyai prosedur pemeriksaan yang sistematis.

Perlu dipahami bahwa skill sendiri tidak otomatis memberikan kemampuan menjalankan terminal atau mengakses file. Untuk melakukan tindakan tersebut, AI Agent tetap memerlukan tools dan izin yang sesuai.

---

# 3. Bagaimana Cara Kerja AI Agent Skill?

Sekarang kita bahas mekanismenya.

Secara sederhana, alurnya seperti ini:

text

```
             USER
               |
               v
        Memberikan Perintah
               |
               v
           AI AGENT
               |
               v
       Memahami Permintaan
               |
               v
       Mencari Skill Relevan
               |
               v
         Membaca SKILL
               |
               v
       Menentukan Langkah
               |
               v
        Menjalankan Tools
               |
               v
        Mengevaluasi Hasil
               |
               v
       Memberikan Output
```

Contoh penggunaan nyata:

Kamu memberikan perintah:

> "Buatkan REST API untuk sistem manajemen produk."

AI Agent memproses permintaan tersebut.

**Tahap 1: Memahami tujuan**

AI memahami bahwa kamu membutuhkan REST API.

**Tahap 2: Memilih skill**

AI Agent mencari skill yang relevan, misalnya:

text

```
backend-development
```

**Tahap 3: Membaca instruksi skill**

Misalnya isi skill:

Markdown

```
# Backend Development Skill

Gunakan:

- Node.js
- Express.js
- PostgreSQL
- Prisma ORM

Standar pengembangan:

1. Gunakan REST API.
2. Gunakan struktur modular.
3. Tambahkan validasi input.
4. Implementasikan error handling.
5. Gunakan environment variables.
6. Buat dokumentasi endpoint.
```

**Tahap 4: Menjalankan pekerjaan**

Jika memiliki tools yang diperlukan, AI Agent dapat membuat:

text

```
project/
│
├── src/
│   ├── controllers/
│   │   └── product.controller.ts
│   │
│   ├── routes/
│   │   └── product.routes.ts
│   │
│   ├── services/
│   │   └── product.service.ts
│   │
│   └── app.ts
│
├── prisma/
│   └── schema.prisma
│
├── package.json
│
└── .env
```

**Tahap 5: Evaluasi**

AI Agent dapat menjalankan testing jika tersedia tool untuk melakukannya.

**Tahap 6: Memberikan hasil**

AI Agent melaporkan file yang dibuat, hasil testing, dan masalah yang belum terselesaikan.

Inilah gambaran bagaimana skill membantu AI Agent bekerja.

---

# 4. Bagaimana Struktur AI Agent Skill?

Pada platform yang mendukung format Agent Skills, struktur sederhana biasanya seperti ini:

text

```
my-agent-skills/
│
├── frontend-development/
│   └── SKILL.md
│
├── backend-development/
│   └── SKILL.md
│
├── database-design/
│   └── SKILL.md
│
└── code-review/
    └── SKILL.md
```

Setiap folder mewakili satu skill.

File `SKILL.md` adalah file utama yang berisi instruksi skill tersebut.

Contoh:

text

```
frontend-development/
│
├── SKILL.md
│
├── references/
│   ├── coding-standards.md
│   └── design-guidelines.md
│
└── scripts/
    └── check-project.sh
```

Penjelasannya:

**SKILL.md**

Berisi identitas, tujuan, dan prosedur utama skill.

**references/**

Berisi dokumentasi tambahan yang dapat dibaca AI Agent saat diperlukan.

**scripts/**

Berisi script yang bisa dijalankan melalui tools yang tersedia.

Folder tambahan tersebut bersifat opsional. Dukungan terhadapnya dapat berbeda antarplatform.

---

# 5. Bagaimana Cara Membuat AI Agent Skill?

Sekarang kita praktik membuat skill sederhana.

Kita akan membuat:

**Frontend Developer Skill**

Tujuannya agar AI Agent mempunyai panduan ketika membuat aplikasi frontend.

## Langkah 1: Membuat folder skill

Buat folder:

Bash

```
mkdir frontend-development
```

Masuk ke folder:

Bash

```
cd frontend-development
```

Kemudian buat file:

Bash

```
touch SKILL.md
```

Strukturnya:

text

```
frontend-development/
└── SKILL.md
```

## Langkah 2: Menulis SKILL.md

Isi file tersebut:

Markdown

```
---
name: frontend-development
description: Membantu membangun aplikasi frontend modern menggunakan Next.js, TypeScript, Tailwind CSS, dan Shadcn UI.
---

# Frontend Development Skill

## Role

You are an expert frontend developer.

## Goal

Build modern, scalable, responsive,
and maintainable web applications.

## Technology Stack

- Next.js
- TypeScript
- Tailwind CSS
- Shadcn UI

## Development Rules

1. Use TypeScript for all components.
2. Use functional React components.
3. Follow Next.js App Router conventions.
4. Use Tailwind CSS for styling.
5. Prefer reusable UI components.
6. Ensure responsive design.
7. Follow accessibility best practices.
8. Avoid unnecessary dependencies.

## Workflow

When receiving a frontend task:

1. Analyze user requirements.
2. Inspect the existing project structure.
3. Identify reusable components.
4. Plan the implementation.
5. Write clean and modular code.
6. Check TypeScript errors.
7. Test responsive behavior.
8. Report the implementation results.

## Output Requirements

Provide:

- Files created or modified.
- Features implemented.
- Testing results.
- Known limitations.
```

Skill ini sudah memiliki komponen penting:

- Nama skill.
- Deskripsi skill.
- Tujuan.
- Teknologi yang digunakan.
- Aturan pengembangan.
- Workflow.
- Standar output.

Format metadata di bagian atas disebut YAML frontmatter.

Beberapa platform menggunakan metadata ini untuk mengenali skill dan menentukan kapan skill relevan.

---

# 6. Bagaimana Cara Mengimplementasikan Skill?

Ada beberapa cara implementasi, tergantung AI Agent yang kamu gunakan.

Kita bahas dua pendekatan yang umum.

## A. Menggunakan AI Coding Agent

Misalnya kamu menggunakan coding agent yang mendukung Agent Skills.

Struktur project bisa seperti ini:

text

```
my-project/
│
├── .agents/
│   └── skills/
│       └── frontend-development/
│           └── SKILL.md
│
├── src/
│
├── package.json
│
└── README.md
```

Folder `.agents/skills/` merupakan salah satu konvensi yang digunakan dalam ekosistem Agent Skills. Namun, tidak semua coding agent menggunakan lokasi folder tersebut.

Ada platform yang memakai lokasi lain atau membutuhkan konfigurasi tambahan.

Setelah skill terpasang dan dikenali, kamu dapat memberikan perintah:

> Buatkan dashboard admin menggunakan frontend-development skill.

AI Agent kemudian dapat menggunakan instruksi dalam `SKILL.md` sebagai pedoman.

**Hal penting:** Menaruh file `SKILL.md` dalam folder tidak otomatis membuat semua AI Agent mengenalinya. AI Agent harus mendukung pemuatan skill tersebut.

---

## B. Mengimplementasikan Skill pada AI Agent Buatan Sendiri

Misalnya kamu ingin membangun AI Agent menggunakan Python dan API model AI.

Kamu bisa membuat sistem sederhana yang membaca file skill, lalu memasukkan isinya ke konteks model.

Strukturnya:

text

```
my-ai-agent/
│
├── agent.py
│
├── skills/
│   └── frontend-development/
│       └── SKILL.md
│
└── requirements.txt
```

Install library:

Bash

```
pip install openai
```

Kemudian buat file:

Python

```
# agent.py

from pathlib import Path
from openai import OpenAI

client = OpenAI()

def load_skill(skill_name):
    path = Path("skills") / skill_name / "SKILL.md"

    if not path.is_file():
        raise FileNotFoundError(
            f"Skill tidak ditemukan: {skill_name}"
        )

    return path.read_text(encoding="utf-8")


def run_agent(user_request, skill_name):

    skill = load_skill(skill_name)

    response = client.responses.create(
        model="gpt-4.1",
        instructions=(
            "You are an AI assistant. "
            "Follow the applicable skill instructions below:\n\n"
            f"{skill}"
        ),
        input=user_request
    )

    return response.output_text


result = run_agent(
    "Buatkan komponen login menggunakan React",
    "frontend-development"
)

print(result)
```

Pastikan API key tersedia sebagai environment variable:

Bash

```
export OPENAI_API_KEY="YOUR_API_KEY"
```

Jalankan:

Bash

```
python agent.py
```

### Apa yang terjadi di balik layar?

Saat program berjalan:

text

```
Python Application
        |
        v
Membaca SKILL.md
        |
        v
Mengambil Instruksi Skill
        |
        v
Mengirim Instruksi + Permintaan
        |
        v
      AI Model
        |
        v
 Menghasilkan Jawaban
        |
        v
    Python Output
```

Dengan pendekatan tersebut, AI menggunakan skill sebagai instruksi tambahan.

Namun, contoh ini **belum merupakan AI Agent yang bisa menjalankan pekerjaan secara mandiri**.

Program tersebut baru dapat membaca skill dan menghasilkan respons.

Agar benar-benar menjadi agent yang dapat bertindak, kamu perlu menambahkan kemampuan seperti:

- Membaca dan menulis file.
- Menjalankan command terminal.
- Mengakses API.
- Menggunakan database.
- Memanggil tools sesuai kebutuhan.
- Memeriksa hasil pekerjaan.

Semua tindakan tersebut perlu dibatasi oleh izin akses dan mekanisme keamanan yang sesuai.

---

# 7. Perbedaan AI Agent Skill, Tools, dan MCP

Bagian ini penting karena ketiganya sering dianggap sama.

Padahal fungsinya berbeda.

|Komponen|Fungsi|
|---|---|
|AI Agent|Mengambil keputusan dan mengoordinasikan pekerjaan|
|Skill|Memberikan panduan atau prosedur khusus|
|Tool|Menjalankan tindakan tertentu|
|MCP|Standar untuk menghubungkan aplikasi AI dengan tools dan sumber data|

Mari kita gunakan contoh.

Kamu mempunyai AI Agent yang bertugas mengelola database.

**Skill:**

text

```
database-management
```

Berisi panduan:

Markdown

```
# Database Management

1. Analyze database requirements.
2. Design database schema.
3. Apply normalization.
4. Create migrations.
5. Validate database queries.
```

**Tool:**

text

```
execute_sql()
```

Tool tersebut digunakan untuk menjalankan query SQL.

**MCP:**

Sebuah MCP server dapat menyediakan akses ke database melalui tools yang bisa dipanggil AI Agent.

Alurnya:

text

```
             USER
               |
               v
           AI AGENT
               |
               v
      DATABASE SKILL
               |
               v
       Menentukan Query
               |
               v
          MCP CLIENT
               |
               v
          MCP SERVER
               |
               v
        DATABASE TOOL
               |
               v
          PostgreSQL
               |
               v
            RESULT
```

Penjelasan sederhananya:

**Skill memberi tahu AI bagaimana pekerjaan sebaiknya dilakukan.**

**Tool memungkinkan AI menjalankan tindakan.**

**MCP menyediakan standar komunikasi untuk menghubungkan AI dengan tools dan data.**

Skill tidak harus menggunakan MCP, dan MCP juga tidak mengharuskan penggunaan skill.

---

# 8. Contoh Implementasi AI Agent Skill dalam Project Nyata

Misalnya kamu ingin membangun sistem AI Agent yang membantu mengembangkan aplikasi SaaS.

Kamu dapat membuat kumpulan skill:

text

```
ai-skills/
│
├── project-planning/
│   └── SKILL.md
│
├── frontend-development/
│   └── SKILL.md
│
├── backend-development/
│   └── SKILL.md
│
├── database-design/
│   └── SKILL.md
│
├── api-integration/
│   └── SKILL.md
│
├── testing/
│   └── SKILL.md
│
├── security-review/
│   └── SKILL.md
│
└── deployment/
    └── SKILL.md
```

Kemudian kamu memberikan perintah:

> Buatkan aplikasi SaaS untuk manajemen keuangan menggunakan Next.js, PostgreSQL, dan Prisma.

AI Agent yang dirancang untuk menggunakan kumpulan skill ini bisa menjalankan workflow berikut:

text

```
                    USER
                     |
                     v
                  AI AGENT
                     |
                     v
              PROJECT PLANNING
                     |
                     v
               DATABASE DESIGN
                     |
                     v
             BACKEND DEVELOPMENT
                     |
                     v
             FRONTEND DEVELOPMENT
                     |
                     v
               API INTEGRATION
                     |
                     v
                   TESTING
                     |
                     v
               SECURITY REVIEW
                     |
                     v
                  DEPLOYMENT
                     |
                     v
                FINAL RESULT
```

Setiap skill memiliki tanggung jawab berbeda.

### Project Planning Skill

Membantu AI:

- Menganalisis kebutuhan.
- Menentukan fitur.
- Merancang arsitektur.
- Menyusun rencana implementasi.

### Database Design Skill

Membantu AI:

- Membuat struktur tabel.
- Menentukan relasi.
- Membuat Prisma schema.
- Merancang migrasi database.

### Backend Development Skill

Membantu AI:

- Membuat API.
- Membuat business logic.
- Menambahkan autentikasi.
- Mengimplementasikan validasi.

### Frontend Development Skill

Membantu AI:

- Membuat halaman.
- Membuat komponen.
- Mengintegrasikan API.
- Membuat responsive layout.

### Testing Skill

Membantu AI:

- Membuat unit test.
- Membuat integration test.
- Menjalankan pengujian.
- Melaporkan bug.

### Deployment Skill

Membantu AI:

- Menyiapkan konfigurasi deployment.
- Membuat Dockerfile.
- Mengatur environment variables.
- Memeriksa kesiapan aplikasi.

Dengan desain seperti ini, AI Agent memiliki panduan kerja yang lebih terstruktur.

Tetapi perlu diingat, **banyaknya skill tidak otomatis membuat AI Agent mampu menyelesaikan seluruh pekerjaan**. Agent tetap membutuhkan tools, izin, konteks yang cukup, dan evaluasi hasil.

---

# 9. Apakah AI Agent Skill Sama dengan Melatih AI?

**Tidak. AI Agent Skill berbeda dengan melatih model AI.**

Perbandingannya:

|Aspek|AI Agent Skill|Fine-Tuning|
|---|---|---|
|Cara kerja|Memberikan instruksi dan referensi|Melatih model menggunakan data|
|Mengubah bobot model|Tidak|Ya|
|Membutuhkan dataset training|Tidak harus|Ya|
|Mudah diperbarui|Ya|Perlu proses tambahan|
|Cocok untuk|Workflow dan prosedur kerja|Adaptasi perilaku atau pola keluaran model|

Misalnya kamu membuat skill:

Markdown

```
# Laravel Expert

When developing Laravel applications:

1. Follow Laravel conventions.
2. Use Eloquent ORM.
3. Use Form Request validation.
4. Use Service classes when appropriate.
5. Write PHPUnit or Pest tests.
```

Kamu tidak sedang melatih ulang AI.

Kamu hanya memberikan instruksi tambahan agar AI mengikuti standar tertentu.

Skill bisa dianggap sebagai **pengetahuan dan prosedur yang diberikan saat AI menjalankan tugas**, bukan pengetahuan baru yang ditanamkan secara permanen ke dalam bobot model.

---

# 10. Kapan Sebaiknya Menggunakan AI Agent Skill?

AI Agent Skill sangat berguna ketika kamu:

**1. Sering melakukan pekerjaan yang sama**

Contohnya membuat REST API dengan struktur yang konsisten.

**2. Mempunyai standar development sendiri**

Misalnya semua project wajib menggunakan clean architecture.

**3. Ingin membuat workflow AI lebih terstruktur**

Misalnya setiap perubahan kode harus melewati testing.

**4. Mengelola project yang kompleks**

Misalnya aplikasi dengan frontend, backend, database, dan deployment.

**5. Ingin menggunakan kembali instruksi di banyak project**

Satu skill dapat digunakan oleh beberapa project selama kompatibel dengan agent yang menjalankannya.

---

# 11. Tips Membuat AI Agent Skill yang Bagus

Kesalahan yang sering terjadi adalah membuat skill yang terlalu umum.

Contoh kurang efektif:

Markdown

```
# Programming Skill

You are an expert programmer.

Write high quality code.

Always follow best practices.
```

Instruksi seperti ini terlalu abstrak.

Bandingkan dengan:

Markdown

```
---
name: nextjs-development
description: Develop and maintain Next.js applications using App Router, TypeScript, and Tailwind CSS.
---

# Next.js Development

## When to Use

Use this skill when:

- Creating Next.js applications.
- Developing React components.
- Implementing frontend features.
- Refactoring Next.js code.

## Rules

1. Use App Router conventions.
2. Use TypeScript.
3. Prefer Server Components when appropriate.
4. Use Client Components only when needed.
5. Validate external data.
6. Use reusable components.
7. Handle loading and error states.
8. Follow accessibility standards.

## Workflow

1. Inspect the existing codebase.
2. Understand the requested feature.
3. Identify affected files.
4. Implement the smallest reasonable change.
5. Run linting and type checking.
6. Run relevant tests.
7. Report results.

## Restrictions

- Do not modify unrelated files.
- Do not install dependencies unnecessarily.
- Do not expose secrets.
- Do not claim tests passed unless executed.
```

Skill kedua lebih efektif karena memiliki:

- Kondisi kapan digunakan.
- Aturan yang spesifik.
- Tahapan pekerjaan.
- Batasan yang jelas.
- Standar verifikasi.

Semakin jelas prosedurnya, semakin mudah AI Agent mengikuti instruksi tersebut.

---

# 12. Kesimpulan

Sekarang kita rangkum dengan analogi sederhana.

Bayangkan kamu ingin membangun **perusahaan software yang dijalankan dengan bantuan AI**.

Dalam perusahaan tersebut:

|Komponen|Analogi|
|---|---|
|LLM|Otak yang memahami dan menghasilkan informasi|
|AI Agent|Pekerja yang mengoordinasikan dan menjalankan tugas|
|AI Agent Skill|SOP atau panduan keahlian pekerja|
|Tools|Peralatan kerja|
|MCP|Standar penghubung ke peralatan dan sumber data|
|Memory|Penyimpanan informasi yang dapat digunakan kembali|
|Workflow|Urutan proses pekerjaan|

Contoh:

text

```
USER
 |
 | "Buatkan aplikasi e-commerce"
 |
 v
AI AGENT
 |
 ├── Skill: Project Planning
 |
 ├── Skill: Database Design
 |
 ├── Skill: Backend Development
 |
 ├── Skill: Frontend Development
 |
 ├── Skill: Testing
 |
 └── Skill: Deployment
 |
 v
TOOLS
 |
 ├── File System
 ├── Terminal
 ├── Git
 ├── Database
 └── Browser
 |
 v
HASIL APLIKASI
```

**Poin terpenting yang perlu kamu pahami:**

AI Agent Skill bukan model AI baru, bukan pula program yang otomatis berjalan sendiri.

AI Agent Skill adalah cara untuk memberikan **instruksi, prosedur, dan pengetahuan khusus kepada AI Agent**, sehingga agent dapat mengerjakan tugas dengan standar yang lebih jelas dan konsisten.

Untuk membuatnya, kamu bisa mulai dari sebuah file `SKILL.md`, lalu menghubungkannya dengan AI Agent yang mendukung mekanisme tersebut.

Untuk mengimplementasikannya secara lebih canggih, kamu bisa menggabungkan:

**LLM + AI Agent + Skills + Tools + MCP + Memory**

Kombinasi tersebut memungkinkan kamu membangun sistem AI Agent yang tidak hanya menjawab pertanyaan, tetapi juga membantu menjalankan pekerjaan nyata secara bertahap, menggunakan tools, dan mengevaluasi hasilnya.
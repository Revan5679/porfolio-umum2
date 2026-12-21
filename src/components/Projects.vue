<template>
  <section id="projects" class="py-24 px-6 bg-[#0d1526] relative overflow-hidden">
    <div class="max-w-6xl mx-auto">
      <div class="text-center mb-16">
        <h2
          class="reveal-element initial-reveal-state text-3xl md:text-4xl font-bold text-white mb-4"
        >
          Featured Projects
        </h2>
        <div class="w-16 h-1 bg-accent mx-auto rounded reveal-element initial-reveal-state"></div>
        <p
          class="reveal-element initial-reveal-state delay-100 text-slate-400 mt-6 max-w-2xl mx-auto"
        >
          Selected work — screenshots, case studies, and what I shipped.
        </p>
      </div>

      <!-- shortcut: only first 3 projects mount at once; add a "load more" button when >3 titles need rendering -->
      <article
        v-for="(project, index) in projects.slice(0, 3)"
        :key="project.title"
        class="reveal-element initial-reveal-state mb-16 last:mb-0"
        :style="{ animationDelay: `${index * 150}ms` }"
      >
        <h3 class="text-xl font-bold text-white mb-4">{{ project.title }}</h3>

        <!-- Horizontal scroll strip: fixed-size boxes so landscape/portrait all match -->
        <div class="flex gap-4 overflow-x-auto pb-4 -mx-6 px-6 snap-x scroll-smooth">
          <figure
            v-for="(img, i) in project.images"
            :key="img.src"
            class="snap-start shrink-0 w-72"
          >
            <div
              class="w-72 h-44 rounded-2xl bg-white/5 border border-white/10 overflow-hidden relative"
            >
              <!-- Placeholder shown until the real image loads (or if src is missing) -->
              <span
                class="absolute inset-0 flex items-center justify-center text-slate-600 text-sm select-none"
                >Project screenshot</span
              >
              <img
                :src="img.src"
                :alt="img.alt"
                loading="lazy"
                decoding="async"
                class="relative w-full h-full object-cover"
                @error="($event.target as HTMLImageElement).style.display = 'none'"
              />
            </div>
            <figcaption class="text-xs text-slate-500 leading-relaxed mt-2 w-72">
              {{ img.caption }}
            </figcaption>
          </figure>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup lang="ts">
// shortcut: images live in study_kasus/ (outside public/), so they are imported — Vite hashes them into dist/assets
import sk1Diagram from "../../study_kasus/1/Screenshot_2026-12-17_07-08-40.webp";
import sk1Checklist from "../../study_kasus/1/Screenshot_2026-12-17_07-10-18.webp";
import sk1Sop from "../../study_kasus/1/Screenshot_2026-12-17_07-11-30.webp";
import sk2Inventaris from "../../study_kasus/2/Screenshot_2026-12-18_07-37-06.webp";
import sk2Ringkasan from "../../study_kasus/2/Screenshot_2026-12-18_07-38-03.webp";

const projects = [
  {
    title: "SOP Pendaftaran Ulang — Bimbel Cendekia Nusantara",
    images: [
      {
        src: sk1Diagram,
        alt: "Diagram alur pendaftaran ulang siswa Bimbel Cendekia Nusantara",
        caption:
          "Diagram alur 11 langkah — tiap tahap punya penanggung jawab (MO/SA/KC) dan batas waktu, plus jalur berkas tidak lengkap.",
      },
      {
        src: sk1Checklist,
        alt: "Checklist berkas pendaftaran ulang per siswa",
        caption:
          "Checklist berkas per siswa — status kelengkapan 6 jenis dokumen berwarna, kolom kekurangan, dan batas penyelesaian maksimal 2 hari kerja.",
      },
      {
        src: sk1Sop,
        alt: "Halaman pertama dokumen SOP pendaftaran ulang",
        caption:
          "Dokumen SOP resmi — identitas dokumen, lembar pengesahan, tujuan, dan ruang lingkup sesuai format standar lembaga.",
      },
    ],
  },
  {
    title: "Spreadsheet Inventaris Bengkel — Maju Motor Sejahtera",
    images: [
      {
        src: sk2Inventaris,
        alt: "Spreadsheet data inventaris spare part Maju Motor Sejahtera",
        caption:
          "Data inventaris spare part — stok akhir dihitung rumus, status AMAN/WASPADA/CRITIS otomatis, lokasi rak, dan catatan verifikasi data.",
      },
      {
        src: sk2Ringkasan,
        alt: "Ringkasan inventaris per kategori dengan grafik",
        caption:
          "Ringkasan per kategori — total stok, jumlah item kritis/waspada/cek data, grafik per kategori, dan daftar restock otomatis.",
      },
    ],
  },
];
</script>

<template>
  <section
    id="process"
    class="bg-[#F8FAFC] pt-16 pb-20 lg:pt-28 lg:pb-36 xl:pb-44 px-6 lg:px-12 xl:px-24 relative overflow-x-clip -mb-1"
  >
    <img
      src="/images/accents/accent_3.webp"
      alt=""
      aria-hidden="true"
      width="720"
      height="240"
      loading="lazy"
      decoding="async"
      class="absolute top-0 right-0 w-24 md:w-40 lg:w-56 xl:w-180 pointer-events-none z-0"
    />
    <img
      src="/images/accents/accent_3.webp"
      alt=""
      aria-hidden="true"
      width="800"
      height="240"
      loading="lazy"
      decoding="async"
      class="absolute -bottom-1 left-0 w-32 md:w-52 lg:w-72 xl:w-200 pointer-events-none transform rotate-180 z-0"
    />

    <div class="container mx-auto relative z-10 max-w-6xl">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
        <!-- Sticky Left Editorial Column -->
        <div class="lg:col-span-5 lg:sticky lg:top-28 text-left">
          <h2
            v-motion
            :initial="{ opacity: 0, y: 24 }"
            :visible-once="{ opacity: 1, y: 0, transition: { duration: 650 } }"
            class="text-4xl lg:text-5xl font-bold font-['Poppins'] text-[#0f172a] leading-[1.12] tracking-tight mb-5"
          >
            <template v-if="lang === 'ID'">Alur Kerja &amp;<br />Proses Pengembangan</template>
            <template v-else>Engineering &amp;<br />Design Workflow</template>
          </h2>

          <p
            v-motion
            :initial="{ opacity: 0, y: 20 }"
            :visible-once="{ opacity: 1, y: 0, transition: { duration: 650, delay: 120 } }"
            class="text-slate-600 font-['Roboto'] text-sm lg:text-base leading-relaxed max-w-md mb-8 lg:mb-10"
          >
            {{
              lang === 'ID'
                ? 'Cara saya mengubah kebutuhan sistem menjadi produk yang teruji, mulai dari perancangan arsitektur, prototipe di Figma, implementasi kode, hingga pengujian sebelum rilis.'
                : 'How I turn system requirements into shipped software, moving from architecture and Figma prototypes through modular builds to pre-release testing.'
            }}
          </p>

          <!-- Interactive Phase Index (Desktop / Tablet) -->
          <nav
            :aria-label="lang === 'ID' ? 'Tahapan alur kerja' : 'Workflow stages'"
            class="hidden lg:flex flex-col gap-1 border-l border-slate-300/90 pl-5"
          >
            <button
              v-for="(stage, idx) in stages"
              :key="'nav-' + stage.id"
              type="button"
              @click="focusStage(idx)"
              class="group text-left py-2 -ml-5 pl-5 border-l-2 transition-all duration-200 flex items-baseline gap-3"
              :class="
                activeStage === idx
                  ? 'border-violet-600 text-[#0f172a]'
                  : 'border-transparent text-slate-600 hover:text-[#0f172a] hover:border-slate-400'
              "
            >
              <span
                class="font-mono text-xs transition-colors"
                :class="activeStage === idx ? 'text-violet-600 font-bold' : 'text-slate-500'"
              >
                0{{ idx + 1 }}
              </span>
              <span
                class="font-['Poppins'] text-sm transition-colors"
                :class="activeStage === idx ? 'font-semibold text-[#0f172a]' : 'font-normal'"
              >
                {{ lang === 'ID' ? stage.titleID : stage.titleEN }}
              </span>
            </button>
          </nav>
        </div>

        <!-- Right Open Editorial Sequence (No Boxed Cards) -->
        <ol class="lg:col-span-7 list-none p-0 m-0 divide-y divide-slate-200/90 border-y border-slate-200/90">
          <li
            v-for="(stage, idx) in stages"
            :key="stage.id"
            :id="'stage-' + stage.id"
            v-motion
            :initial="{ opacity: 0, y: 24 }"
            :visible-once="{
              opacity: 1,
              y: 0,
              transition: { duration: 550, delay: idx * 70 },
            }"
            @mouseenter="activeStage = idx"
            @focusin="activeStage = idx"
            class="group py-8 lg:py-10 transition-colors duration-200 text-left"
          >
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-6 items-start">
              <!-- Editorial Phase Number -->
              <div class="sm:col-span-2 flex sm:flex-col items-baseline gap-3">
                <span
                  class="font-['Poppins'] text-3xl lg:text-4xl font-light tracking-tight leading-none transition-colors duration-200"
                  :class="
                    activeStage === idx
                      ? 'text-violet-600'
                      : 'text-slate-500 group-hover:text-violet-600'
                  "
                >
                  0{{ idx + 1 }}
                </span>
                <span
                  class="sm:hidden text-xs font-mono text-slate-600"
                >
                  / {{ lang === 'ID' ? stage.domainID : stage.domainEN }}
                </span>
              </div>

              <!-- Stage Narrative & Deliverables -->
              <div class="sm:col-span-10">
                <p class="hidden sm:block text-xs font-mono text-slate-600 mb-1.5">
                  {{ lang === 'ID' ? stage.domainID : stage.domainEN }}
                </p>

                <h3
                  class="text-xl lg:text-2xl font-semibold font-['Poppins'] text-[#0f172a] leading-snug mb-3 transition-colors duration-200 group-hover:text-violet-700"
                >
                  {{ lang === 'ID' ? stage.titleID : stage.titleEN }}
                </h3>

                <p class="text-sm lg:text-[15px] text-slate-600 font-['Roboto'] leading-relaxed mb-4">
                  {{ lang === 'ID' ? stage.descID : stage.descEN }}
                </p>

                <!-- Inline Output Metadata (No Repetitive Bullet Boxes) -->
                <p class="text-xs lg:text-[13px] text-slate-700 font-['Roboto'] leading-relaxed">
                  <template
                    v-for="(item, iIdx) in lang === 'ID' ? stage.outputsID : stage.outputsEN"
                    :key="iIdx"
                  >
                    <span>{{ item }}</span>
                    <span
                      v-if="iIdx < (lang === 'ID' ? stage.outputsID.length : stage.outputsEN.length) - 1"
                      class="mx-2 text-violet-600 select-none"
                      aria-hidden="true"
                      >&middot;</span
                    >
                  </template>
                </p>
              </div>
            </div>
          </li>
        </ol>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import { useLanguage } from '@/composables/useLanguage'

const { lang } = useLanguage()
const activeStage = ref(0)

const focusStage = (idx) => {
  activeStage.value = idx
  const target = document.getElementById(`stage-${stages[idx].id}`)
  if (target) {
    target.scrollIntoView({ behavior: 'smooth', block: 'center' })
  }
}

const stages = [
  {
    id: 'discovery-planning',
    domainEN: 'Architecture & Scope',
    domainID: 'Arsitektur & Cakupan',
    titleEN: 'Discovery & System Design',
    titleID: 'Analisis & Perancangan Sistem',
    descEN:
      'Defining functional requirements, mapping user flows, and structuring relational or NoSQL database schemas (PostgreSQL, Firestore) before writing code.',
    descID:
      'Merumuskan spesifikasi kebutuhan fungsional, memetakan alur interaksi pengguna, serta merancang struktur skema basis data (PostgreSQL, Firestore) sebelum masuk ke tahap produksi.',
    outputsEN: [
      'Requirement specification',
      'User flow & architecture diagram',
      'Database schema & sprint backlog',
    ],
    outputsID: [
      'Spesifikasi kebutuhan & ruang lingkup',
      'Pemetaan alur & arsitektur sistem',
      'Skema basis data & rencana sprint',
    ],
  },
  {
    id: 'design-prototyping',
    domainEN: 'UI/UX & Visual Assets',
    domainID: 'UI/UX & Aset Visual',
    titleEN: 'Design & Interactive Prototyping',
    titleID: 'Desain & Prototipe Interaktif',
    descEN:
      'Translating system flows into responsive layouts, reusable interface tokens, custom 2D/3D visual assets, and interactive high-fidelity Figma prototypes.',
    descID:
      'Menerjemahkan alur sistem ke tata letak responsif, komponen antarmuka yang konsisten, aset visual 2D/3D kustom, serta prototipe interaktif high-fidelity di Figma.',
    outputsEN: [
      'Wireframes & UI tokens',
      'Interactive Figma prototypes',
      '2D/3D & interface assets',
    ],
    outputsID: [
      'Wireframe & komponen antarmuka',
      'Prototipe interaktif Figma',
      'Aset visual 2D/3D siap pakai',
    ],
  },
  {
    id: 'agile-development',
    domainEN: 'Full-Stack & 3D/AR',
    domainID: 'Pengembangan Sistem',
    titleEN: 'Modular Engineering & Integration',
    titleID: 'Implementasi & Integrasi Modular',
    descEN:
      'Developing maintainable applications across Vue.js, Vite, Flutter, and Unity (C#), integrated with cloud backends (Supabase, Firebase) or IoT hardware.',
    descID:
      'Membangun aplikasi secara modular menggunakan Vue.js, Vite, Flutter, dan Unity (C#), lengkap dengan integrasi layanan backend cloud (Supabase, Firebase) maupun sensor IoT.',
    outputsEN: [
      'Web, mobile & 3D/AR builds',
      'Cloud auth, API & RLS integration',
      'Iterative milestone reviews',
    ],
    outputsID: [
      'Kode web, mobile & 3D/AR',
      'Integrasi auth, API & RLS cloud',
      'Evaluasi build per milestone',
    ],
  },
  {
    id: 'testing-delivery',
    domainEN: 'QA & Release',
    domainID: 'Pengujian & Rilis',
    titleEN: 'Validation & Production Release',
    titleID: 'Pengujian Kualitas & Rilis',
    descEN:
      'Validating functional reliability through scenario-based Black-Box testing, measuring user experience via System Usability Scale (SUS), and optimizing builds for release.',
    descID:
      'Memvalidasi keandalan fungsi melalui pengujian Black-Box berbasis skenario, mengukur kenyamanan pengguna dengan System Usability Scale (SUS), serta mengoptimasi performa sebelum rilis.',
    outputsEN: [
      'Scenario-based Black-Box testing',
      'Usability evaluation (SUS)',
      'Cross-device optimization & deployment',
    ],
    outputsID: [
      'Pengujian fungsional Black-Box',
      'Evaluasi usability (SUS)',
      'Optimasi lintas perangkat & rilis',
    ],
  },
]
</script>

<template>
  <footer
    id="contact"
    class="py-20 bg-[#0d1117] text-[#f0f6fc] font-mono border-t-4 border-black relative"
  >
    <div class="max-w-6xl mx-auto px-4">
      <!-- Section Header -->
      <div
        v-motion
        :initial="{ opacity: 0, y: -20 }"
        :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, ease: 'easeOut' } }"
        class="mb-12 border-b-4 border-black pb-6 flex flex-col md:flex-row items-start md:items-center justify-between gap-4"
      >
        <div>
          <span
            class="text-xs font-bold text-[#ff0055] uppercase tracking-widest bg-[#161b22] px-3 py-1 border border-[#ff0055] shadow-[2px_2px_0px_#000] font-silkscreen"
          >
            ✦ HIGH SCORE ENTRY
          </span>
          <h2 class="text-2xl sm:text-4xl font-extrabold uppercase mt-2 font-pixel leading-tight">
            SEND <span class="text-[#ff0055]">TRANSMISSION</span>
          </h2>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <!-- Transmission Form -->
        <div
          v-motion
          :initial="{ opacity: 0, x: -40 }"
          :visible-once="{
            opacity: 1,
            x: 0,
            transition: { duration: 600, delay: 150, ease: 'easeOut' },
          }"
          class="lg:col-span-7 bg-[#161b22] border-4 border-black p-6 sm:p-8 shadow-[8px_8px_0px_#000000]"
        >
          <form @submit.prevent="handleSubmit" class="space-y-4">
            <!-- Player Name & Email Grid (Opsi 2 Layout) -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <!-- Player Name -->
              <div>
                <label
                  for="pixel-contact-name"
                  class="block text-xs font-bold text-[#00ff66] uppercase mb-1 font-silkscreen"
                >
                  PLAYER NAME [ID]:
                </label>
                <input
                  id="pixel-contact-name"
                  name="name"
                  autocomplete="name"
                  v-model="form.name"
                  type="text"
                  required
                  placeholder="ENTER YOUR NAME..."
                  class="w-full bg-[#0d1117] border-2 border-black p-3 text-xs font-mono text-[#f0f6fc] focus:border-[#00ff66] focus-visible:ring-2 focus-visible:ring-[#00ff66] focus-visible:outline-none transition-colors"
                />
              </div>

              <div>
                <label
                  for="pixel-contact-email"
                  class="block text-xs font-bold text-[#00f0ff] uppercase mb-1 font-silkscreen"
                >
                  PLAYER EMAIL:
                </label>
                <input
                  id="pixel-contact-email"
                  name="email"
                  autocomplete="email"
                  v-model="form.email"
                  type="email"
                  required
                  placeholder="PLAYER@DOMAIN.COM..."
                  class="w-full bg-[#0d1117] border-2 border-black p-3 text-xs font-mono text-[#f0f6fc] focus:border-[#00f0ff] focus-visible:ring-2 focus-visible:ring-[#00f0ff] focus-visible:outline-none transition-colors"
                />
              </div>
            </div>

            <div>
              <label
                for="pixel-contact-subject"
                class="block text-xs font-bold text-[#ffd700] uppercase mb-1 font-silkscreen"
              >
                TRANSMISSION SUBJECT [OPTIONAL]:
              </label>
              <input
                id="pixel-contact-subject"
                name="subject"
                v-model="form.subject"
                type="text"
                placeholder="MESSAGE SUBJECT OR TOPIC..."
                class="w-full bg-[#0d1117] border-2 border-black p-3 text-xs font-mono text-[#f0f6fc] focus:border-[#ffd700] focus-visible:ring-2 focus-visible:ring-[#ffd700] focus-visible:outline-none transition-colors"
              />
            </div>

            <div>
              <label
                for="pixel-contact-message"
                class="block text-xs font-bold text-[#ff0055] uppercase mb-1 font-silkscreen"
              >
                TRANSMISSION MESSAGE:
              </label>
              <textarea
                id="pixel-contact-message"
                name="message"
                v-model="form.message"
                required
                rows="4"
                placeholder="ENTER YOUR TRANSMISSION IN DETAIL..."
                class="w-full bg-[#0d1117] border-2 border-black p-3 text-xs font-mono text-[#f0f6fc] focus:border-[#ff0055] focus-visible:ring-2 focus-visible:ring-[#ff0055] focus-visible:outline-none transition-colors"
              ></textarea>
            </div>

            <!-- Submit Button -->
            <button
              type="submit"
              :disabled="isSubmitting || cooldownTimer > 0"
              class="w-full py-4 bg-[#ff0055] text-white font-extrabold text-xs uppercase border-2 border-black shadow-[4px_4px_0px_#000000] hover:translate-x-[1px] hover:translate-y-[1px] active:translate-x-[3px] active:translate-y-[3px] transition-all flex items-center justify-center gap-2 font-silkscreen disabled:opacity-50 disabled:cursor-not-allowed disabled:pointer-events-none"
            >
              <i class="bi bi-trophy-fill text-yellow-300 text-sm"></i>
              <span v-if="isSubmitting">TRANSMITTING...</span>
              <span v-else-if="cooldownTimer > 0"
                >TRANSMISSION COOLDOWN ({{ cooldownTimer }}s)</span
              >
              <span v-else>SUBMIT HIGH SCORE MESSAGE</span>
            </button>

            <!-- Success Alert -->
            <div
              v-if="submitted"
              class="p-3 bg-[#00ff66]/20 border-2 border-[#00ff66] text-[#00ff66] text-xs font-bold text-center font-silkscreen"
            >
              ✦ TRANSMISSION SENT DIRECTLY TO MUHAMADSIDIK.WORK.ID@GMAIL.COM!
            </div>
            <div
              v-if="submitError"
              class="p-3 bg-[#ffd700]/20 border-2 border-[#ffd700] text-[#ffd700] text-xs font-bold text-center font-silkscreen"
            >
              ✦ OPENING EMAIL CLIENT TRANSMISSION FALLBACK...
            </div>

            <!-- Arcade System Status & Console Terminal Log (Opsi 1) -->
            <div
              class="mt-5 p-3.5 bg-[#0d1117] border-2 border-black font-mono text-[11px] space-y-1.5 shadow-[3px_3px_0px_#000000]"
            >
              <div
                class="text-[#8b949e] font-silkscreen text-[10px] flex items-center justify-between border-b border-black pb-1.5 mb-2"
              >
                <span>// TERMINAL STATUS: READY</span>
                <span class="text-[#00ff66] flex items-center gap-1.5">
                  <span class="w-2 h-2 rounded-full bg-[#00ff66] animate-ping"></span> ONLINE
                </span>
              </div>
              <div class="text-[#00f0ff] flex items-center justify-between">
                <span class="flex items-center gap-1.5">
                  <span class="text-[#8b949e]">&gt;</span> ENCRYPTION:
                </span>
                <span class="text-white font-bold font-silkscreen text-[10px]"
                  >256-BIT SSL ACTIVE</span
                >
              </div>
              <div class="text-[#ffd700] flex items-center justify-between">
                <span class="flex items-center gap-1.5">
                  <span class="text-[#8b949e]">&gt;</span> EST. RESPONSE:
                </span>
                <span class="text-white font-bold font-silkscreen text-[10px]">&lt; 24 HOURS</span>
              </div>
              <div class="text-[#00ff66] flex items-center justify-between">
                <span class="flex items-center gap-1.5">
                  <span class="text-[#8b949e]">&gt;</span> LOCAL TIME:
                </span>
                <span class="text-white font-bold font-mono text-[11px]">{{
                  currentTime || '23:23 WIB'
                }}</span>
              </div>
            </div>
          </form>
        </div>

        <!-- Social Badges & Direct Links -->
        <div
          v-motion
          :initial="{ opacity: 0, x: 40 }"
          :visible-once="{
            opacity: 1,
            x: 0,
            transition: { duration: 600, delay: 300, ease: 'easeOut' },
          }"
          class="lg:col-span-5 bg-[#161b22] border-4 border-black p-6 sm:p-8 shadow-[8px_8px_0px_#000000] flex flex-col justify-between space-y-6"
        >
          <div>
            <h3
              class="text-sm font-bold text-[#ffd700] uppercase tracking-wider border-b-2 border-black pb-3 mb-4 font-silkscreen"
            >
              CONNECT & NETWORK
            </h3>

            <div class="space-y-3">
              <a
                v-for="link in socialLinks"
                :key="link.name"
                :href="link.url"
                target="_blank"
                rel="noopener noreferrer"
                class="p-3 bg-[#0d1117] border-2 border-black flex items-center justify-between hover:border-[#00ff66] hover:bg-[#1f242c] transition-all group"
              >
                <div class="flex items-center gap-3">
                  <span
                    class="text-xl flex items-center justify-center w-7 h-7 group-hover:scale-110 transition-transform"
                  >
                    <i :class="link.icon"></i>
                  </span>
                  <div>
                    <div
                      class="text-xs font-bold text-[#f0f6fc] group-hover:text-[#00ff66] transition-colors font-silkscreen"
                    >
                      {{ link.name }}
                    </div>
                    <div class="text-[10px] text-[#8b949e] font-mono">{{ link.handle }}</div>
                  </div>
                </div>
                <span
                  class="text-xs font-bold text-[#00ff66] font-silkscreen flex items-center gap-1"
                >
                  <span>CONNECT</span>
                  <i
                    class="bi bi-play-fill text-sm group-hover:translate-x-1 transition-transform"
                  ></i>
                </span>
              </a>
            </div>
          </div>

          <!-- Download CV Section (Pixel-Themed) -->
          <div class="border-t-2 border-black pt-4">
            <div class="text-xs font-bold text-[#00f0ff] uppercase mb-2 font-silkscreen">
              DOWNLOAD LOOT / RESUME:
            </div>
            <div class="grid grid-cols-1 gap-2">
              <!-- Disabled Designer CV option (kept for reference):
              <a
                href="/doc/CV_Muhamad Sidik_Graphic Designer_Intern_2025.pdf"
                download
                class="p-2.5 bg-[#0d1117] border-2 border-black text-[#f0f6fc] hover:text-[#00ff66] hover:border-[#00ff66] text-[10px] font-bold font-silkscreen text-center flex items-center justify-center gap-1.5 transition-all shadow-[2px_2px_0px_#000]"
              >
                <i class="bi bi-palette text-xs text-[#ff0055]"></i>
                <span>DESIGN CV</span>
              </a>
              -->
              <a
                href="https://drive.google.com/drive/folders/1_heMFxBQC71JR5eUXhLy5rFaSFh6Izyj?usp=drive_link"
                target="_blank"
                rel="noopener noreferrer"
                class="p-2.5 bg-[#0d1117] border-2 border-black text-[#f0f6fc] hover:text-[#00f0ff] hover:border-[#00f0ff] text-[10px] font-bold font-silkscreen text-center flex items-center justify-center gap-1.5 transition-all shadow-[2px_2px_0px_#000]"
              >
                <i class="bi bi-file-earmark-arrow-down text-xs text-[#00f0ff]"></i>
                <span>DOWNLOAD CV</span>
              </a>
            </div>
          </div>

          <div
            class="pt-4 border-t-2 border-black text-center text-[10px] text-[#8b949e] font-silkscreen"
          >
            © 2026 MUHAMAD SIDIK • PIXEL ARCADE SYSTEM
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const form = ref({
  name: '',
  email: '',
  subject: '',
  message: '',
})

const isSubmitting = ref(false)
const submitted = ref(false)
const submitError = ref(false)
const cooldownTimer = ref(0)
let cooldownInterval = null

const currentTime = ref('')
let timeInterval = null

const updateLocalTime = () => {
  const options = {
    timeZone: 'Asia/Jakarta',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    hour12: false,
  }
  currentTime.value = new Intl.DateTimeFormat('en-US', options).format(new Date()) + ' WIB'
}

onMounted(() => {
  updateLocalTime()
  timeInterval = setInterval(updateLocalTime, 1000)
})

onUnmounted(() => {
  if (timeInterval) clearInterval(timeInterval)
  if (cooldownInterval) clearInterval(cooldownInterval)
})

const startCooldown = (seconds = 15) => {
  cooldownTimer.value = seconds
  if (cooldownInterval) clearInterval(cooldownInterval)
  cooldownInterval = setInterval(() => {
    if (cooldownTimer.value > 0) {
      cooldownTimer.value--
    } else {
      clearInterval(cooldownInterval)
    }
  }, 1000)
}

const sendMailtoFallback = () => {
  const subject = encodeURIComponent(
    form.value.subject || `[PIXEL TRANSMISSION] Message from ${form.value.name}`,
  )
  const body = encodeURIComponent(
    `Player Name: ${form.value.name}\nPlayer Email: ${form.value.email}\nSubject: ${form.value.subject}\n\nTransmission Message:\n${form.value.message}`,
  )
  window.location.href = `mailto:muhamadsidik.work.id@gmail.com?subject=${subject}&body=${body}`
}

const handleSubmit = async () => {
  if (isSubmitting.value || cooldownTimer.value > 0) return
  isSubmitting.value = true
  submitError.value = false

  try {
    const formData = new FormData()
    formData.append('access_key', '90abbda5-bc7f-4e0a-a900-a42dfe212115')
    formData.append('name', form.value.name)
    formData.append('email', form.value.email)
    formData.append(
      'subject',
      form.value.subject || `[PIXEL ARCADE] Transmission from ${form.value.name}`,
    )
    formData.append('message', form.value.message)

    const response = await fetch('https://api.web3forms.com/submit', {
      method: 'POST',
      body: formData,
    })

    const data = await response.json()
    if (response.ok && data.success) {
      submitted.value = true
      form.value = { name: '', email: '', subject: '', message: '' }
      startCooldown(15)
    } else {
      submitError.value = true
      sendMailtoFallback()
      startCooldown(10)
    }
  } catch (err) {
    console.error('Submission failed, using mailto fallback', err)
    submitError.value = true
    sendMailtoFallback()
    startCooldown(10)
  } finally {
    isSubmitting.value = false
    setTimeout(() => {
      submitted.value = false
      submitError.value = false
    }, 6000)
  }
}

const socialLinks = [
  {
    name: 'GITHUB',
    handle: '@MyusiZ3',
    icon: 'bi bi-github text-[#00ff66]',
    url: 'https://github.com/MyusiZ3',
  },
  {
    name: 'LINKEDIN',
    handle: 'Muhamad Sidik',
    icon: 'bi bi-linkedin text-[#00f0ff]',
    url: 'https://www.linkedin.com/in/muhamad-sidik-imy/',
  },
  {
    name: 'INSTAGRAM',
    handle: '@imyusi_',
    icon: 'bi bi-instagram text-[#ff0055]',
    url: 'https://www.instagram.com/imyusi_',
  },
  {
    name: 'WHATSAPP',
    handle: '(+62) 896 4634 7327',
    icon: 'bi bi-whatsapp text-[#00ff66]',
    url: 'https://wa.me/6289646347327',
  },
]
</script>

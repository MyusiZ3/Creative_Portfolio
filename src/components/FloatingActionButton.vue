<template>
  <!-- Backdrop overlay -->
  <transition name="backdrop">
    <div
      v-if="isOpen"
      class="fixed inset-0 z-9998 bg-black/40 backdrop-blur-[3px]"
      @click="close"
    ></div>
  </transition>

  <!-- FAB Container -->
  <div class="fixed bottom-6 right-6 z-9999 flex flex-col items-end gap-0 pointer-events-none">
    <!-- Action Items -->
    <div class="flex flex-col items-end mb-4" ref="menuRef">
      <transition-group name="fab-list">
        <div
          v-for="(item, index) in actions"
          :key="item.id"
          class="flex items-center gap-3 mb-3"
          :style="{
            opacity: isOpen ? 1 : 0,
            transform: isOpen
              ? 'translateY(0) scale(1)'
              : `translateY(${(actions.length - index) * 12}px) scale(0.6)`,
            transition: isOpen
              ? `all 0.45s cubic-bezier(0.34, 1.56, 0.64, 1) ${index * 60}ms`
              : `all 0.25s cubic-bezier(0.55, 0, 1, 0.45) ${(actions.length - 1 - index) * 40}ms`,
            pointerEvents: isOpen ? 'auto' : 'none',
          }"
        >
          <!-- Tooltip Label -->
          <span
            class="px-3.5 py-1.5 whitespace-nowrap shadow-lg transition-all"
            :class="
              currentTheme === 'pixel'
                ? item.pixelLabelClass ||
                  'bg-[#050b07] text-[#00ff66] font-mono text-xs border-2 border-[#00ff66] shadow-[2px_2px_0px_#000] rounded-none'
                : item.labelClass ||
                  'bg-[#1e1e2e]/90 text-white/80 text-[13px] font-[\'Roboto\'] font-medium rounded-lg border border-white/10 backdrop-blur-sm'
            "
          >
            {{ item.label }}
          </span>

          <!-- Action Circle -->
          <a
            :href="item.href"
            :target="item.external ? '_blank' : undefined"
            :rel="item.external ? 'noopener noreferrer' : undefined"
            @click="item.action ? item.action($event) : handleItemClick()"
            :aria-label="item.label"
            class="fab-circle w-12 h-12 flex items-center justify-center transition-all duration-200 hover:scale-110 active:scale-95"
            :class="
              currentTheme === 'pixel'
                ? item.pixelBg ||
                  'bg-[#0a120d] text-[#00ff66] border-2 border-[#00ff66] hover:bg-[#00ff66] hover:text-black rounded-none shadow-[2px_2px_0px_#000]'
                : item.bg
                  ? ['rounded-full text-white backdrop-blur-sm', item.bg, item.border, item.shadow]
                      .filter(Boolean)
                      .join(' ')
                  : 'rounded-full text-white bg-[#1e1e2e]/60 backdrop-blur-sm border border-white/20'
            "
          >
            <i :class="item.icon" class="text-lg" aria-hidden="true"></i>
          </a>
        </div>
      </transition-group>
    </div>

    <!-- Main FAB Button Wrapper -->
    <div class="relative w-14 h-14 z-50">
      <!-- Particles -->
      <div
        v-for="p in particles"
        :key="p.id"
        class="absolute left-1/2 top-1/2 pointer-events-none"
        :class="currentTheme === 'pixel' ? 'bg-[#00ff66]' : 'bg-violet-400 rounded-full'"
        :style="p.style"
      ></div>

      <!-- Main Button -->
      <button
        @click="handleToggle"
        :aria-label="isOpen ? 'Close action menu' : 'Open quick action menu'"
        class="fab-main group absolute inset-0 flex items-center justify-center transition-all duration-300 active:scale-90 shadow-lg pointer-events-auto"
        :class="[
          { 'fab-is-open': isOpen },
          currentTheme === 'pixel' ? 'rounded-none' : 'rounded-full',
        ]"
      >
        <!-- Background element -->
        <span
          class="fab-bg absolute inset-0 transition-colors duration-300"
          :class="
            currentTheme === 'pixel'
              ? 'bg-[#00ff66] text-black border-2 border-black shadow-[3px_3px_0px_#000] hover:bg-[#33ff88] rounded-none'
              : 'bg-violet-500 rounded-full group-hover:bg-violet-400 border border-violet-400/30'
          "
        ></span>

        <!-- Plus/Close icon with morph -->
        <svg
          width="24"
          height="24"
          viewBox="0 0 24 24"
          fill="none"
          aria-hidden="true"
          class="relative z-10 transition-transform duration-300"
          :class="[
            isOpen ? 'rotate-135' : 'rotate-0',
            currentTheme === 'pixel' ? 'text-black' : 'text-white',
          ]"
        >
          <line
            x1="12"
            y1="5"
            x2="12"
            y2="19"
            stroke="currentColor"
            stroke-width="2.5"
            stroke-linecap="round"
          />
          <line
            x1="5"
            y1="12"
            x2="19"
            y2="12"
            stroke="currentColor"
            stroke-width="2.5"
            stroke-linecap="round"
          />
        </svg>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useLanguage } from '@/composables/useLanguage'
import { useTheme } from '@/composables/useTheme'

const { t, lang } = useLanguage()
const { currentTheme } = useTheme()

const isOpen = ref(false)
const menuRef = ref(null)
const particles = ref([])
let pid = 0

const spawnParticles = () => {
  const newGroup = []
  const numParticles = 6 + Math.floor(Math.random() * 4) // 6 to 9 particles

  for (let i = 0; i < numParticles; i++) {
    const angle = (Math.PI * 2 * i) / numParticles + Math.random() * 0.5
    const dist = 35 + Math.random() * 25 // How far they shoot out
    const size = 6 + Math.random() * 8 // Particle size

    newGroup.push({
      id: pid++,
      style: {
        width: `${size}px`,
        height: `${size}px`,
        transform: `translate(-50%, -50%) translate(0px, 0px) scale(0)`,
        opacity: 1,
        transition: 'none',
      },
      targetTransform: `translate(-50%, -50%) translate(${Math.cos(angle) * dist}px, ${Math.sin(angle) * dist}px) scale(0.5)`,
    })
  }

  particles.value.push(...newGroup)

  // Trigger animation next frame
  setTimeout(() => {
    newGroup.forEach((p) => {
      p.style.transition = 'all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275)'
      p.style.transform = p.targetTransform
      p.style.opacity = 0
    })
  }, 20)

  // Clean up
  setTimeout(() => {
    particles.value = particles.value.filter((p) => !newGroup.includes(p))
  }, 700)
}

const handleToggle = () => {
  isOpen.value = !isOpen.value
  spawnParticles()
}

const close = () => {
  isOpen.value = false
  showCVSub.value = false
}

const handleItemClick = () => {
  isOpen.value = false
  showCVSub.value = false
}

const scrollToTop = (e) => {
  e.preventDefault()
  isOpen.value = false
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const showCVSub = ref(false)

const actions = computed(() => {
  const isId = lang.value === 'ID'
  const allActions = [
    {
      id: 'top',
      label: t('fab_top'),
      icon: 'bi bi-arrow-up',
      href: '#',
      external: false,
      action: scrollToTop,
    },
  ]

  // Direct Download CV Button (points to Developer CV on Google Drive)
  allActions.push({
    id: 'resume_direct',
    label: t('fab_cv'),
    icon: 'bi bi-file-earmark-arrow-down',
    href: 'https://drive.google.com/drive/folders/1_heMFxBQC71JR5eUXhLy5rFaSFh6Izyj?usp=drive_link',
    external: true,
    action: handleItemClick,
  })

  /* Disabled 2-capsule CV toggle & sub-items (kept for reference):
  // CV Toggle Button
  allActions.push({
    id: 'resume_toggle',
    label: t('fab_cv'),
    icon: showCVSub.value ? 'bi bi-chevron-down' : 'bi bi-file-earmark-arrow-down',
    href: 'javascript:void(0)',
    external: false,
    bg: showCVSub.value ? 'bg-yellow-500 shadow-[0_0_15px_rgba(255,215,0,0.4)]' : undefined,
    border: showCVSub.value ? 'border-yellow-400' : 'border-white/20',
    action: (e) => {
      e.preventDefault()
      showCVSub.value = !showCVSub.value
    },
  })

  // Conditionally add sub-items if toggle is active
  if (showCVSub.value) {
    // Insert sub-items AFTER the toggle so they appear "inside" or "near" it in the stack
    // Actually, in the vertical stack, to be "above" the toggle, they should be BEFORE it in the array
    // Since Top is index 0 (top-most), adding Designer/Dev between Top and Toggle
    allActions.splice(
      1,
      0,
      {
        id: 'resume_designer',
        label: 'CV Designer',
        icon: 'bi bi-palette',
        href: '/doc/CV_Muhamad Sidik_Graphic Designer_Intern_2025.pdf',
        external: true,
        bg: 'bg-purple-600 hover:bg-purple-500',
        border: 'border-purple-400/60',
        shadow: 'shadow-[0_0_16px_rgba(147,51,234,0.45)]',
        labelClass:
          "bg-purple-950/90 text-purple-200 text-[13px] font-['Roboto'] font-medium rounded-lg border border-purple-500/40 backdrop-blur-sm",
        pixelBg:
          'bg-[#a754ff] text-black border-2 border-black hover:bg-[#b86eff] rounded-none shadow-[2px_2px_0px_#000] font-mono font-bold',
        pixelLabelClass:
          'bg-[#a754ff] text-black font-mono text-xs font-bold border-2 border-black shadow-[2px_2px_0px_#000] rounded-none',
        action: handleItemClick,
      },
      {
        id: 'resume_developer',
        label: 'CV Developer',
        icon: 'bi bi-code-slash',
        href: 'https://drive.google.com/drive/folders/1_heMFxBQC71JR5eUXhLy5rFaSFh6Izyj?usp=drive_link',
        external: true,
        bg: 'bg-blue-600 hover:bg-blue-500',
        border: 'border-blue-400/60',
        shadow: 'shadow-[0_0_16px_rgba(37,99,235,0.45)]',
        labelClass:
          "bg-blue-950/90 text-blue-200 text-[13px] font-['Roboto'] font-medium rounded-lg border border-blue-500/40 backdrop-blur-sm",
        pixelBg:
          'bg-[#00f0ff] text-black border-2 border-black hover:bg-[#33f3ff] rounded-none shadow-[2px_2px_0px_#000] font-mono font-bold',
        pixelLabelClass:
          'bg-[#00f0ff] text-black font-mono text-xs font-bold border-2 border-black shadow-[2px_2px_0px_#000] rounded-none',
        action: handleItemClick,
      },
    )
  }
  */

  return [
    ...allActions,
    {
      id: 'email',
      label: 'Email',
      icon: 'bi bi-envelope',
      href: 'mailto:muhamadsidik.work.id@gmail.com',
      external: false,
    },
    {
      id: 'linkedin',
      label: 'LinkedIn',
      icon: 'bi bi-linkedin',
      href: 'https://www.linkedin.com/in/muhamad-sidik-imy/',
      external: true,
    },
    {
      id: 'github',
      label: 'GitHub',
      icon: 'bi bi-github',
      href: 'https://github.com/MyusiZ3',
      external: true,
    },
  ]
})
</script>

<style scoped>
/* === Main FAB glow === */
.fab-main {
  box-shadow:
    0 4px 24px rgba(124, 58, 237, 0.35),
    0 0 0 0 rgba(124, 58, 237, 0);
}

.fab-main:hover {
  box-shadow:
    0 6px 32px rgba(124, 58, 237, 0.5),
    0 0 20px rgba(124, 58, 237, 0.25);
}

.fab-is-open {
  box-shadow:
    0 4px 24px rgba(124, 58, 237, 0.4),
    0 0 30px rgba(124, 58, 237, 0.2);
}

/* === Liquid Blob Idle Animation === */
.idle-blob .fab-bg {
  animation: liquid-blob 6s cubic-bezier(0.4, 0, 0.2, 1) infinite;
}

@keyframes liquid-blob {
  0% {
    border-radius: 50%;
    transform: scale(1);
  }
  10% {
    border-radius: 40% 60% 70% 30% / 40% 50% 60% 50%;
    transform: scale(1.12) rotate(5deg);
  }
  15% {
    border-radius: 60% 40% 30% 70% / 50% 60% 40% 40%;
    transform: scale(1.15) rotate(-5deg);
  }
  22% {
    border-radius: 45% 55% 60% 40% / 55% 45% 50% 50%;
    transform: scale(1.08) rotate(3deg);
  }
  28% {
    border-radius: 50%;
    transform: scale(1) rotate(0deg);
  }
  100% {
    border-radius: 50%;
    transform: scale(1) rotate(0deg);
  }
}

/* === Action circles subtle glow on hover === */
.fab-circle {
  backdrop-filter: blur(8px);
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.2);
}

.fab-circle:hover {
  box-shadow:
    0 4px 20px rgba(0, 0, 0, 0.3),
    0 0 15px rgba(124, 58, 237, 0.15);
}

/* === Backdrop transition === */
.backdrop-enter-active {
  transition: opacity 0.3s ease;
}

.backdrop-leave-active {
  transition: opacity 0.2s ease;
}

.backdrop-enter-from,
.backdrop-leave-to {
  opacity: 0;
}

/* === FAB List transition === */
.fab-list-enter-active,
.fab-list-leave-active {
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.fab-list-enter-from {
  opacity: 0;
  transform: scale(0.3) translateY(20px) !important;
}

.fab-list-leave-active {
  position: absolute;
  right: -230px;
  pointer-events: none;
}

.fab-list-leave-to {
  opacity: 0;
  transform: scale(0.3) translateY(20px) !important;
}

.fab-list-move {
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
</style>

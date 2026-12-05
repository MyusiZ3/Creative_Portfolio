<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

import { useLanguage } from '@/composables/useLanguage'
import { useTheme } from '@/composables/useTheme'

const isMenuOpen = ref(false)
const navReady = ref(false)

const emit = defineEmits(['navigate', 'toggle-lang', 'show-notification', 'toggle-theme'])

const { lang, t } = useLanguage()
const { currentTheme } = useTheme()

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const handleNav = (target, label, event) => {
  event.preventDefault()
  isMenuOpen.value = false
  emit('navigate', { target, label })
}

const handleToggleLang = () => {
  isMenuOpen.value = false
  emit('toggle-lang')
}

const handleMobileNotification = () => {
  isMenuOpen.value = false
  emit('show-notification')
}

const handleKeydown = (e) => {
  if (e.key === 'Escape' && isMenuOpen.value) {
    isMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  requestAnimationFrame(() => {
    navReady.value = true
  })
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <a
    href="#main-content"
    class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-10000 focus:px-4 focus:py-2.5 focus:font-semibold focus:text-xs focus:rounded-xl focus:shadow-2xl focus:ring-2 focus:ring-white transition-all"
    :class="
      currentTheme === 'pixel'
        ? 'focus:bg-[#00ff66] focus:text-black focus:font-mono focus:border-2 focus:border-black focus:rounded-none'
        : 'focus:bg-violet-600 focus:text-white'
    "
  >
    {{ lang === 'ID' ? 'Lompati ke Konten Utama' : 'Skip to Main Content' }}
  </a>

  <header
    class="navbar-morph sticky top-0 z-50"
    :class="{ 'nav-entered': navReady, 'pixel-theme': currentTheme === 'pixel' }"
  >
    <div class="navbar-bg" aria-hidden="true"></div>

    <div v-if="currentTheme === 'pixel'" class="pixel-bottom-border" aria-hidden="true"></div>

    <div
      class="navbar-accent-shape hidden lg:block overflow-hidden"
      :class="{ 'opacity-0': currentTheme === 'pixel' }"
      aria-hidden="true"
    >
      <img
        src="/images/accents/accent_3.webp"
        alt=""
        aria-hidden="true"
        width="420"
        height="90"
        decoding="async"
        class="absolute inset-0 w-full h-full object-cover opacity-10 pointer-events-none grayscale blur-[1px]"
      />
    </div>

    <nav
      aria-label="Primary Navigation"
      class="navbar-content container mx-auto flex justify-between items-center gap-2 px-6 lg:px-12 xl:px-38 py-3 relative z-10"
    >
      <!-- Logo -->
      <a
        href="#"
        @click="handleNav('', 'Home', $event)"
        aria-label="Home"
        class="flex items-center relative z-50 nav-item hover:opacity-90 hover:scale-105 transition-all duration-200 cursor-pointer"
        style="--delay: 0"
      >
        <img
          src="/images/logo.webp"
          alt="Logo"
          width="56"
          height="56"
          decoding="async"
          class="w-10 lg:w-11 xl:w-14 aspect-square object-contain"
        />
      </a>

      <!-- Desktop Menu -->
      <div class="hidden lg:flex items-center lg:gap-4 xl:gap-14 uppercase">
        <a
          href="#"
          @click="handleNav('', t('nav_home'), $event)"
          class="nav-item nav-link text-white font-bold text-[11px] lg:text-[12px] xl:text-[15px] transition-colors"
          :class="
            currentTheme === 'pixel'
              ? 'hover:text-[#00ff66] font-silkscreen'
              : 'hover:text-violet-500 font-[\'Roboto\']'
          "
          style="--delay: 1"
          >{{ t('nav_home') }}</a
        >
        <a
          href="#about"
          @click="handleNav('about', t('nav_about'), $event)"
          class="nav-item nav-link text-white font-bold text-[11px] lg:text-[12px] xl:text-[15px] transition-colors"
          :class="
            currentTheme === 'pixel'
              ? 'hover:text-[#00ff66] font-silkscreen'
              : 'hover:text-violet-500 font-[\'Roboto\']'
          "
          style="--delay: 2"
          >{{ t('nav_about') }}</a
        >
        <a
          href="#experience"
          @click="handleNav('experience', t('nav_experience'), $event)"
          class="nav-item nav-link text-white font-bold text-[11px] lg:text-[12px] xl:text-[15px] transition-colors"
          :class="
            currentTheme === 'pixel'
              ? 'hover:text-[#00ff66] font-silkscreen'
              : 'hover:text-violet-500 font-[\'Roboto\']'
          "
          style="--delay: 4"
          >{{ t('nav_experience') }}</a
        >
        <a
          :href="currentTheme === 'pixel' ? '#projects' : '#my-projects'"
          @click="
            handleNav(
              currentTheme === 'pixel' ? 'projects' : 'my-projects',
              t('nav_projects'),
              $event,
            )
          "
          class="nav-item nav-link text-white font-bold text-[11px] lg:text-[12px] xl:text-[15px] transition-colors"
          :class="
            currentTheme === 'pixel'
              ? 'hover:text-[#00ff66] font-silkscreen'
              : 'hover:text-violet-500 font-[\'Roboto\']'
          "
          style="--delay: 5"
          >{{ t('nav_projects') }}</a
        >
        <a
          href="#contact"
          @click="handleNav('contact', t('nav_contact'), $event)"
          class="nav-item nav-link text-white font-bold text-[11px] lg:text-[12px] xl:text-[15px] transition-colors"
          :class="
            currentTheme === 'pixel'
              ? 'hover:text-[#00ff66] font-silkscreen'
              : 'hover:text-violet-500 font-[\'Roboto\']'
          "
          style="--delay: 7"
          >{{ t('nav_contact') }}</a
        >
        <div class="flex items-center lg:gap-2 xl:gap-3">
          <!-- Theme Toggle (Temporarily commented out)
          <ThemeToggle
            @toggle-theme="handleToggleTheme"
            class="nav-item"
            style="--delay: 7"
          />
          -->

          <button
            type="button"
            @click="handleToggleLang"
            :aria-label="
              lang === 'EN' ? 'Switch language to Indonesian' : 'Switch language to English'
            "
            class="nav-item w-9 h-9 flex items-center justify-center font-bold text-xs xl:text-sm transition"
            :class="
              currentTheme === 'pixel'
                ? 'bg-[#00ff66] text-black font-mono border-2 border-black shadow-[2px_2px_0px_#000] hover:bg-[#33ff88] rounded-none'
                : 'bg-violet-600 text-white rounded-xl hover:bg-violet-700 font-[\'Roboto\']'
            "
            style="--delay: 8"
          >
            {{ lang === 'EN' ? 'EN' : 'ID' }}
          </button>

          <button
            type="button"
            @click="$emit('show-notification')"
            aria-label="Open notifications"
            class="nav-item w-9 h-9 flex items-center justify-center transition relative"
            :class="
              currentTheme === 'pixel'
                ? 'bg-[#0a120d] border-2 border-[#00ff66]/50 text-[#00ff66] hover:bg-[#00ff66] hover:text-black rounded-none shadow-[2px_2px_0px_#000]'
                : 'bg-white/5 border border-white/15 text-zinc-200 hover:bg-violet-600 hover:text-white hover:border-violet-600 rounded-xl'
            "
            style="--delay: 9"
          >
            <i class="bi bi-bell-fill text-sm" aria-hidden="true"></i>
            <span
              class="absolute -top-0.5 -right-0.5 inline-flex h-2.5 w-2.5"
              :class="
                currentTheme === 'pixel'
                  ? 'bg-[#00ff66] border border-black'
                  : 'rounded-full bg-red-500 border border-[#171717]'
              "
              aria-hidden="true"
            ></span>
          </button>
        </div>
      </div>

      <button
        type="button"
        @click="toggleMenu"
        :aria-expanded="isMenuOpen"
        aria-controls="mobile-nav-drawer"
        :aria-label="isMenuOpen ? 'Close navigation menu' : 'Open navigation menu'"
        class="lg:hidden min-w-11 min-h-11 flex items-center justify-center text-white text-3xl transition relative z-50 nav-item"
        :class="currentTheme === 'pixel' ? 'hover:text-[#00ff66]' : 'hover:text-violet-400'"
        style="--delay: 1"
      >
        <i :class="isMenuOpen ? 'bi bi-x' : 'bi bi-list'" aria-hidden="true"></i>
      </button>
    </nav>

    <!-- Teleport Mobile Drawer & Backdrop to Body to escape parent stacking context -->
    <Teleport to="body">
      <!-- Mobile Backdrop Blur Overlay (Non-clickable background) -->
      <Transition name="fade">
        <div
          v-if="isMenuOpen"
          @click="isMenuOpen = false"
          class="fixed inset-0 z-[9998] bg-black/70 backdrop-blur-md lg:hidden cursor-pointer"
          aria-hidden="true"
        ></div>
      </Transition>

      <div
        id="mobile-nav-drawer"
        role="dialog"
        aria-modal="true"
        :inert="!isMenuOpen"
        aria-label="Mobile Navigation"
        class="lg:hidden fixed top-0 right-0 bottom-0 w-72.5 sm:w-80 max-w-[85vw] h-full z-9999 transition-all duration-300 ease-out flex flex-col justify-between p-6 border-l"
        :class="[
          isMenuOpen
            ? 'translate-x-0 opacity-100 pointer-events-auto ' +
              (currentTheme === 'pixel'
                ? 'bg-[#0d1117] border-[#00ff66]/60 shadow-[-10px_0_30px_rgba(0,0,0,0.8)]'
                : 'bg-[#171717] border-white/10 shadow-[-10px_0_30px_rgba(0,0,0,0.8)]')
            : 'translate-x-full opacity-0 pointer-events-none shadow-none border-transparent',
        ]"
      >
        <div class="flex items-center justify-between pb-5 border-b border-white/10">
          <a
            href="#"
            @click="handleNav('', 'Home', $event)"
            class="flex items-center hover:opacity-90 transition-opacity"
            aria-label="Home"
            :tabindex="isMenuOpen ? 0 : -1"
          >
            <img src="/images/logo.webp" alt="Logo" width="32" height="32" class="w-8 h-8 object-contain" />
          </a>
          <button
            type="button"
            @click="isMenuOpen = false"
            aria-label="Close menu"
            :tabindex="isMenuOpen ? 0 : -1"
            class="min-w-11 min-h-11 flex items-center justify-center transition-colors rounded-xl"
            :class="
              currentTheme === 'pixel'
                ? 'text-[#00ff66] hover:bg-[#00ff66]/20 rounded-none'
                : 'text-zinc-300 hover:text-white hover:bg-white/10'
            "
          >
            <i class="bi bi-x-lg text-lg" aria-hidden="true"></i>
          </button>
        </div>

        <!-- Drawer Nav Links -->
        <div class="flex flex-col gap-2 py-6 my-auto uppercase">
          <a
            href="#"
            @click="handleNav('', t('nav_home'), $event)"
            class="text-sm sm:text-base font-bold transition flex items-center justify-between py-3 px-3 rounded-xl border-b border-white/5 group"
            :class="
              currentTheme === 'pixel'
                ? 'hover:text-[#00ff66] hover:bg-[#00ff66]/10 font-silkscreen text-white'
                : 'hover:text-violet-400 hover:bg-white/5 font-[\'Poppins\'] text-zinc-100'
            "
          >
            <span>{{ t('nav_home') }}</span>
            <i
              class="bi bi-arrow-right text-xs opacity-40 group-hover:opacity-100 group-hover:translate-x-1 transition-all"
            ></i>
          </a>
          <a
            href="#about"
            @click="handleNav('about', t('nav_about'), $event)"
            class="text-sm sm:text-base font-bold transition flex items-center justify-between py-3 px-3 rounded-xl border-b border-white/5 group"
            :class="
              currentTheme === 'pixel'
                ? 'hover:text-[#00ff66] hover:bg-[#00ff66]/10 font-silkscreen text-white'
                : 'hover:text-violet-400 hover:bg-white/5 font-[\'Poppins\'] text-zinc-100'
            "
          >
            <span>{{ t('nav_about') }}</span>
            <i
              class="bi bi-arrow-right text-xs opacity-40 group-hover:opacity-100 group-hover:translate-x-1 transition-all"
            ></i>
          </a>
          <a
            href="#experience"
            @click="handleNav('experience', t('nav_experience'), $event)"
            class="text-sm sm:text-base font-bold transition flex items-center justify-between py-3 px-3 rounded-xl border-b border-white/5 group"
            :class="
              currentTheme === 'pixel'
                ? 'hover:text-[#00ff66] hover:bg-[#00ff66]/10 font-silkscreen text-white'
                : 'hover:text-violet-400 hover:bg-white/5 font-[\'Poppins\'] text-zinc-100'
            "
          >
            <span>{{ t('nav_experience') }}</span>
            <i
              class="bi bi-arrow-right text-xs opacity-40 group-hover:opacity-100 group-hover:translate-x-1 transition-all"
            ></i>
          </a>
          <a
            :href="currentTheme === 'pixel' ? '#projects' : '#my-projects'"
            @click="
              handleNav(
                currentTheme === 'pixel' ? 'projects' : 'my-projects',
                t('nav_projects'),
                $event,
              )
            "
            class="text-sm sm:text-base font-bold transition flex items-center justify-between py-3 px-3 rounded-xl border-b border-white/5 group"
            :class="
              currentTheme === 'pixel'
                ? 'hover:text-[#00ff66] hover:bg-[#00ff66]/10 font-silkscreen text-white'
                : 'hover:text-violet-400 hover:bg-white/5 font-[\'Poppins\'] text-zinc-100'
            "
          >
            <span>{{ t('nav_projects') }}</span>
            <i
              class="bi bi-arrow-right text-xs opacity-40 group-hover:opacity-100 group-hover:translate-x-1 transition-all"
            ></i>
          </a>
          <a
            href="#contact"
            @click="handleNav('contact', t('nav_contact'), $event)"
            class="text-sm sm:text-base font-bold transition flex items-center justify-between py-3 px-3 rounded-xl border-b border-white/5 group"
            :class="
              currentTheme === 'pixel'
                ? 'hover:text-[#00ff66] hover:bg-[#00ff66]/10 font-silkscreen text-white'
                : 'hover:text-violet-400 hover:bg-white/5 font-[\'Poppins\'] text-zinc-100'
            "
          >
            <span>{{ t('nav_contact') }}</span>
            <i
              class="bi bi-arrow-right text-xs opacity-40 group-hover:opacity-100 group-hover:translate-x-1 transition-all"
            ></i>
          </a>
        </div>

        <!-- Drawer Footer Controls -->
        <div class="pt-5 border-t border-white/10 flex items-center justify-between">
          <span class="text-[10px] text-zinc-400 font-mono tracking-widest">PREFERENCES</span>
          <div class="flex items-center gap-2.5">
            <!-- Theme Toggle (Temporarily commented out)
            <ThemeToggle @toggle-theme="handleToggleTheme" />
            -->
            <button
              type="button"
              @click="handleToggleLang"
              aria-label="Toggle Language"
              :tabindex="isMenuOpen ? 0 : -1"
              class="min-w-11 min-h-11 flex items-center justify-center font-bold text-xs transition"
              :class="
                currentTheme === 'pixel'
                  ? 'bg-[#00ff66] text-black font-mono border-2 border-black shadow-[2px_2px_0px_#000] hover:bg-[#33ff88] rounded-none'
                  : 'bg-violet-600 text-white rounded-xl hover:bg-violet-700 font-[\'Roboto\']'
              "
            >
              {{ lang === 'EN' ? 'EN' : 'ID' }}
            </button>
            <button
              type="button"
              @click="handleMobileNotification"
              aria-label="Notifications"
              :tabindex="isMenuOpen ? 0 : -1"
              class="min-w-11 min-h-11 flex items-center justify-center transition relative pointer-events-auto"
              :class="
                currentTheme === 'pixel'
                  ? 'bg-[#0a120d] border-2 border-[#00ff66]/50 text-[#00ff66] hover:bg-[#00ff66] hover:text-black rounded-none shadow-[2px_2px_0px_#000]'
                  : 'bg-white/5 border border-white/15 text-zinc-200 hover:bg-violet-600 hover:text-white hover:border-violet-600 rounded-xl'
              "
            >
              <i class="bi bi-bell-fill text-sm" aria-hidden="true"></i>
              <span
                class="absolute top-1 right-1 inline-flex h-2.5 w-2.5"
                :class="
                  currentTheme === 'pixel'
                    ? 'bg-[#00ff66] border border-black'
                    : 'rounded-full bg-red-500 border border-[#171717]'
                "
                aria-hidden="true"
              ></span>
            </button>
          </div>
        </div>
      </div>
    </Teleport>
  </header>
</template>

<style scoped>
/* === Morph Navbar Background === */
.navbar-morph {
  position: sticky;
  top: 0;
  z-index: 50;
  filter: drop-shadow(0 4px 10px rgba(0, 0, 0, 0.25));
}

.navbar-bg {
  position: absolute;
  inset: 0;
  background: #171717;
  clip-path: inset(0 50% 0 50%);
  transition:
    clip-path 0.7s cubic-bezier(0.65, 0, 0.35, 1),
    background 0.3s ease;
}

.nav-entered .navbar-bg {
  clip-path: inset(0 0 0 0);
}

/* Pixel theme overrides the navbar bg color */
.pixel-theme .navbar-bg {
  background: #0d1117;
}

/* Pixel theme bottom scanline border */
.pixel-bottom-border {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, #00ff66, #00f0ff, #00ff66, transparent);
  box-shadow: 0 0 8px rgba(0, 255, 102, 0.6);
  z-index: 1;
}

/* === NavBar Right Accent Shape === */
/* Adjust these variables directly to visually tweak the placement & slant curve! */
.navbar-accent-shape {
  --shape-width: 420px;
  --shape-height: 90px;
  --shape-right: 0px;
  --shape-top-offset: 1%; /* Connect seamlessly to the bottom of the nav */
  --slant-start-point: 25%; /* Left starting point of the bottom slant (25% = steep curve rightwards) */
  /* --shape-width: 820px;
  --shape-height: 200px;
  --shape-right: 0px; 
  --shape-top-offset: -140%; 
  --slant-start-point: 25%;  */

  position: absolute;
  right: var(--shape-right);
  top: var(--shape-top-offset);
  width: var(--shape-width);
  height: var(--shape-height);
  background: #171717;
  transition: background 0.3s ease;
  z-index: -1;

  /* Polygon structure: top-left (0,0), top-right (100%,0), bot-right (100%,100%), bot-left (starts at start-point) */
  clip-path: polygon(0 0, 100% 0, 100% 0, var(--slant-start-point) 0);
  transition: clip-path 0.7s cubic-bezier(0.65, 0, 0.35, 1);
  transition-delay: 0.1s;
}

.nav-entered .navbar-accent-shape {
  clip-path: polygon(0 0, 100% 0, 100% 100%, var(--slant-start-point) 100%);
}

/* === Nav items morph in === */
.nav-item {
  opacity: 0;
  filter: blur(8px);
  transform: translateY(-8px) scale(0.92);
  transition:
    opacity 0.5s cubic-bezier(0.33, 1, 0.68, 1),
    filter 0.5s cubic-bezier(0.33, 1, 0.68, 1),
    transform 0.5s cubic-bezier(0.33, 1, 0.68, 1);
  transition-delay: calc(var(--delay, 0) * 0.07s + 0.35s);
}

.nav-entered .nav-item {
  opacity: 1;
  filter: blur(0px);
  transform: translateY(0) scale(1);
}

/* === Nav link hover morph effect === */
.nav-link {
  position: relative;
  display: inline-block;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 50%;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #7c3aed, #a78bfa);
  border-radius: 999px;
  transition:
    width 0.35s cubic-bezier(0.33, 1, 0.68, 1),
    left 0.35s cubic-bezier(0.33, 1, 0.68, 1);
}

.nav-link:hover::after {
  width: 100%;
  left: 0;
}

.pixel-theme .nav-link::after {
  background: #00ff66;
  border-radius: 0px;
  box-shadow: 0 0 8px rgba(0, 255, 102, 0.6);
  height: 2px;
}

/* Pixel theme accent shape color sync */
.pixel-theme .navbar-accent-shape {
  background: #0d1117;
}

/* Backdrop blur transition */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .navbar-bg,
  .navbar-accent-shape,
  .nav-item {
    opacity: 1;
    filter: none;
    transform: none;
    transition: none;
    clip-path: none;
  }
}
</style>

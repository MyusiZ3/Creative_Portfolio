<template>
  <Navbar
    @navigate="onNavigate"
    @toggle-lang="onToggleLang"
    @show-notification="showNotification = !showNotification"
    @toggle-theme="handleThemeSwitch"
  />

  <main id="main-content" tabindex="-1">
    <template v-if="currentTheme === 'editorial'">
      <HeroEditorial />
      <ExperienceEditorial />
      <MySkillsEditorial />
      <CreativeProcessEditorial />
      <MyProjectsEditorial />
      <AchievementsEditorial />
    </template>

    <template v-else>
      <HeroPixel />
      <ImpactBentoPixel />
      <ProjectsPixel />
      <SkillsPixel />
      <ExperiencePixel />
    </template>
  </main>

  <ContactMeEditorial v-if="currentTheme === 'editorial'" />
  <ContactPixel v-else />

  <FloatingActionButton />
  <CTAPopup />
  <NotificationPopup :show="showNotification" @close="showNotification = false" />
  <CursorMultiFollow />

  <!-- Page Reveal Transition Curtain -->
  <PageReveal :active="revealActive" :label="revealLabel" @done="onRevealDone" />
</template>

<script setup>
import { ref, defineAsyncComponent } from 'vue'
import Navbar from '@/components/Navbar.vue'

// Editorial Theme Components (Loaded for initial theme)
import HeroEditorial from '@/components/themes/editorial/HeroEditorial.vue'
import ExperienceEditorial from '@/components/themes/editorial/ExperienceEditorial.vue'
import MySkillsEditorial from '@/components/themes/editorial/MySkillsEditorial.vue'
import CreativeProcessEditorial from '@/components/themes/editorial/CreativeProcessEditorial.vue'
import MyProjectsEditorial from '@/components/themes/editorial/MyProjectsEditorial.vue'
import AchievementsEditorial from '@/components/themes/editorial/AchievementsEditorial.vue'
import ContactMeEditorial from '@/components/themes/editorial/ContactMeEditorial.vue'

// Pixel Arcade Theme Components (Lazy Loaded on demand)
const HeroPixel = defineAsyncComponent(() => import('@/components/themes/pixel/HeroPixel.vue'))
const ImpactBentoPixel = defineAsyncComponent(
  () => import('@/components/themes/pixel/ImpactBentoPixel.vue'),
)
const ProjectsPixel = defineAsyncComponent(
  () => import('@/components/themes/pixel/ProjectsPixel.vue'),
)
const SkillsPixel = defineAsyncComponent(() => import('@/components/themes/pixel/SkillsPixel.vue'))
const ExperiencePixel = defineAsyncComponent(
  () => import('@/components/themes/pixel/ExperiencePixel.vue'),
)
const ContactPixel = defineAsyncComponent(
  () => import('@/components/themes/pixel/ContactPixel.vue'),
)

// Async UI Components & Modals
const PageReveal = defineAsyncComponent(() => import('@/components/PageReveal.vue'))
const FloatingActionButton = defineAsyncComponent(
  () => import('@/components/FloatingActionButton.vue'),
)
const CTAPopup = defineAsyncComponent(() => import('@/components/CTAPopup.vue'))
const NotificationPopup = defineAsyncComponent(() => import('@/components/NotificationPopup.vue'))
const CursorMultiFollow = defineAsyncComponent(() => import('@/components/CursorMultiFollow.vue'))

import { useLanguage } from '@/composables/useLanguage'
import { useTheme } from '@/composables/useTheme'

const { lang, toggleLanguage } = useLanguage()
const { currentTheme } = useTheme()

const revealActive = ref(false)
const revealLabel = ref('')
const showNotification = ref(false)
let pendingTarget = ''

const prefersReducedMotion = () =>
  typeof window !== 'undefined' &&
  window.matchMedia('(prefers-reduced-motion: reduce)').matches

const handleThemeSwitch = (nextTheme) => {
  if (prefersReducedMotion()) {
    window.scrollTo({ top: 0, behavior: 'auto' })
    return
  }
  revealLabel.value = nextTheme === 'pixel' ? 'ARCADE MODE' : 'EDITORIAL MODE'
  revealActive.value = true

  setTimeout(() => {
    window.scrollTo({ top: 0, behavior: 'instant' })
  }, 550)
}

const onNavigate = ({ target, label }) => {
  showNotification.value = false
  if (prefersReducedMotion()) {
    if (target) {
      document.getElementById(target)?.scrollIntoView({ behavior: 'auto' })
    } else {
      window.scrollTo({ top: 0, behavior: 'auto' })
    }
    return
  }
  revealLabel.value = label
  revealActive.value = true
  pendingTarget = target

  setTimeout(() => {
    if (pendingTarget) {
      const el = document.getElementById(pendingTarget)
      if (el) {
        el.scrollIntoView({ behavior: 'instant' })
      }
    } else {
      window.scrollTo({ top: 0, behavior: 'instant' })
    }
  }, 550)
}

const onToggleLang = () => {
  showNotification.value = false
  if (prefersReducedMotion()) {
    toggleLanguage()
    return
  }
  revealLabel.value = lang.value === 'EN' ? 'INDONESIA' : 'ENGLISH'
  revealActive.value = true
  pendingTarget = ''

  setTimeout(() => {
    toggleLanguage()
  }, 550)
}

const onRevealDone = () => {
  revealActive.value = false
  revealLabel.value = ''
  pendingTarget = ''
}
</script>

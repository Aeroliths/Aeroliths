<template>
  <footer class="footer">
    <div class="footer-container">
      <div class="footer-content">
        <div class="footer-info">
          <NuxtLinkLocale to="/" class="footer-brand" aria-label="Aeroliths home">Aeroliths</NuxtLinkLocale>
          <p class="footer-desc">{{ SITE_INFO.description }}</p>
          <div class="footer-counters">
            <div class="footer-counter">
              <span class="footer-counter-value">{{ stats.users }}</span>
              <span class="footer-counter-label">{{ $t('footer.registeredPlayers') }}</span>
            </div>
            <div class="footer-counter">
              <span class="footer-counter-value">{{ stats.lithos }}</span>
              <span class="footer-counter-label">{{ $t('footer.lithos') }}</span>
            </div>
            <div class="footer-counter">
              <span class="footer-counter-value">{{ stats.collections }}</span>
              <span class="footer-counter-label">{{ $t('footer.collected') }}</span>
            </div>
          </div>
        </div>
        <div class="footer-groups">
          <div class="footer-group">
            <span class="footer-group-label">{{ $t('footer.community') }}</span>
            <NuxtLinkLocale to="/friends">{{ $t('nav.friends') }}</NuxtLinkLocale>
            <NuxtLinkLocale to="/leaderboard">{{ $t('nav.leaderboard') }}</NuxtLinkLocale>
            <a :href="SITE_INFO.discord.url" target="_blank" rel="noopener noreferrer">{{ $t('footer.discord') }}</a>
          </div>
          <div class="footer-group">
            <span class="footer-group-label">{{ $t('footer.about') }}</span>
            <NuxtLinkLocale to="/legal">{{ $t('footer.legal') }}</NuxtLinkLocale>
            <NuxtLinkLocale to="/rules">{{ $t('nav.rules') }}</NuxtLinkLocale>
            <a :href="`mailto:${SITE_INFO.support.email}`">{{ $t('footer.contact') }}</a>
          </div>
        </div>
      </div>
      <div class="footer-bottom">
        <p>{{ SITE_INFO.copyright }}</p>
        <p class="footer-disclaimer">{{ $t('footer.disclaimer') }}</p>
        <p>{{ $t('footer.hostedBy') }}<a :href="SITE_INFO.hosting.website" target="_blank" rel="noopener noreferrer">{{ SITE_INFO.hosting.provider }}</a></p>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { SITE_INFO } from '~/constants/site'

const stats = ref({ users: 0, lithos: 0, collections: 0 })

onMounted(async () => {
  try {
    const data = await $fetch<{ users: number; lithos: number; collections: number }>('/api/stats/public')
    stats.value = {
      users: data.users ?? 0,
      lithos: data.lithos ?? 0,
      collections: data.collections ?? 0,
    }
  } catch {
    // Silently fail - counters stay at 0
  }
})
</script>

<style scoped src="~/assets/css/footer.css"></style>

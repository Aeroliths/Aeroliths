<template>
  <div class="error-page">
    <div class="error-container">
      <div class="error-content">
        <!-- Error Code -->
        <h1 class="error-code">{{ error.statusCode }}</h1>

        <!-- Error Message -->
        <h2 class="error-title">{{ errorTitle }}</h2>
        <p class="error-description">{{ errorDescription }}</p>

        <!-- Teapot Easter Egg (418 only) -->
        <div v-if="error.statusCode === 418" class="teapot-section">
          <div class="teapot-art">
            <div class="steam">
              <span class="steam-line"></span>
              <span class="steam-line"></span>
              <span class="steam-line"></span>
            </div>
            <pre class="teapot-ascii">
        ______
      /        \
     |  ~  ~   |
      \  ___  /
    ___)|___|(___
   /    _____    \
  |   /     \    |_
  |  |       |   | \
   \  \_____/   /  |
    \___________/  /
     \___________/
            </pre>
          </div>
          <p class="teapot-fact">
            RFC 2324 defines this status code. It was originally an April Fools' joke in 1998, but some say lithos are best served as tea...
          </p>
          <div class="teapot-recipe">
            <p class="recipe-title">Lithos Tea Recipe</p>
            <ul>
              <li>1 crushed Fire lithos for warmth</li>
              <li>2 drops of Water lithos essence</li>
              <li>A pinch of Earth lithos dust</li>
              <li>Stir with an Air lithos breeze</li>
            </ul>
          </div>
        </div>

        <!-- Action Buttons -->
        <div class="error-actions">
          <NuxtLink to="/" class="error-btn error-btn--primary">
            <Papicon name="home" :size="17" />
            <span>Back to Home</span>
          </NuxtLink>

          <button type="button" @click="handleError" class="error-btn error-btn--ghost">
            <Papicon name="arrow-right" :size="17" />
            <span>Try Again</span>
          </button>
        </div>

        <!-- Additional Info for Dev -->
        <div v-if="isDev && error.message" class="error-debug">
          <details>
            <summary>Error details (dev)</summary>
            <pre>{{ error }}</pre>
          </details>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import Papicon from '~/components/Papicon.vue'

const props = defineProps({
  error: {
    type: Object,
    required: true
  }
})

const isDev = import.meta.dev

const errorTitle = computed(() => {
  switch (props.error.statusCode) {
    case 404:
      return 'Lost in the Clouds'
    case 403:
      return 'Access Forbidden'
    case 418:
      return "I'm a Teapot"
    case 500:
      return 'Server Error'
    default:
      return 'An Error Occurred'
  }
})

const errorDescription = computed(() => {
  switch (props.error.statusCode) {
    case 404:
      return 'This page seems to have crumbled to dust. The lithos you seek does not exist.'
    case 403:
      return "You don't have permission to access this page."
    case 418:
      return "You tried to brew coffee, but Aeroliths is a teapot. We only serve lithos here, not espresso."
    case 500:
      return 'Something broke deep in the earth. Please try again later.'
    default:
      return props.error.message || 'An unexpected error occurred.'
  }
})

const handleError = () => {
  clearError({ redirect: '/' })
}

useSeoMeta({
  title: `Error ${props.error.statusCode} - Aeroliths`,
  description: errorDescription.value,
  robots: 'noindex, nofollow',
})
</script>

<style scoped>
.error-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--color-bg-base);
  padding: var(--spacing-xl);
  position: relative;
  overflow: hidden;
}

.error-container {
  position: relative;
  z-index: var(--z-base);
  width: 100%;
  max-width: 480px;
}

.error-content {
  background: var(--color-bg-primary);
  border: 1px solid var(--color-border-light);
  border-radius: var(--radius-xl);
  padding: var(--spacing-3xl) var(--spacing-xl);
  text-align: center;
  box-shadow: var(--shadow-lg);
}

/* Error code */
.error-code {
  font-family: var(--font-display);
  font-size: 5.25rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: var(--color-brand-primary-light);
  margin: 0 0 var(--spacing-sm) 0;
  line-height: 1;
  letter-spacing: -0.04em;
}

/* Title & description */
.error-title {
  font-size: var(--font-3xl);
  font-weight: var(--font-bold);
  color: var(--color-text-primary);
  margin: 0 0 var(--spacing-xs) 0;
}

.error-description {
  font-size: var(--font-base);
  color: var(--color-text-muted);
  margin: 0 0 var(--spacing-xl) 0;
  line-height: var(--line-height-relaxed);
}

/* Buttons */
.error-actions {
  display: flex;
  gap: var(--spacing-sm);
  justify-content: center;
  flex-wrap: wrap;
}

.error-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.45rem;
  padding: 0.72rem 1.35rem;
  border-radius: var(--radius-lg);
  font-size: var(--font-sm);
  font-weight: var(--font-semibold);
  text-decoration: none;
  border: 1px solid transparent;
  cursor: pointer;
  transition: var(--transition-all);
}

.error-btn--primary {
  background: var(--gradient-primary);
  color: var(--color-bg-base);
}

.error-btn--primary:hover {
  background: var(--color-brand-primary-light);
}

.error-btn--ghost {
  background: var(--bg-glass-medium);
  border-color: var(--color-border-light);
  color: var(--color-text-primary);
}

.error-btn--ghost:hover {
  border-color: var(--color-border-brand);
  color: var(--color-brand-primary-light);
}

/* Debug */
.error-debug {
  margin-top: var(--spacing-xl);
  padding-top: var(--spacing-lg);
  border-top: 1px solid var(--color-border-light);
}

.error-debug summary {
  cursor: pointer;
  color: var(--color-text-subtle);
  font-size: var(--font-xs);
  margin-bottom: var(--spacing-sm);
}

.error-debug summary:hover {
  color: var(--color-text-muted);
}

.error-debug pre {
  background: var(--color-bg-dark);
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
  color: var(--color-text-secondary);
  font-size: var(--font-xs);
  text-align: left;
  overflow-x: auto;
  max-height: 250px;
  overflow-y: auto;
}

/* Teapot 418 */
.teapot-section {
  margin-bottom: var(--spacing-xl);
}

.teapot-art {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.teapot-ascii {
  color: var(--color-brand-primary);
  font-size: 0.65rem;
  line-height: 1.2;
  margin: 0;
  opacity: 0.8;
}

.steam {
  display: flex;
  gap: 8px;
  justify-content: center;
  height: 30px;
}

.steam-line {
  display: block;
  width: 2px;
  height: 100%;
  background: linear-gradient(to top, var(--color-brand-primary), transparent);
  border-radius: var(--radius-full);
  opacity: 0.4;
  animation: steam-rise 2s ease-in-out infinite;
}

.steam-line:nth-child(2) {
  height: 80%;
  animation-delay: 0.4s;
}

.steam-line:nth-child(3) {
  height: 60%;
  animation-delay: 0.8s;
}

@keyframes steam-rise {
  0%, 100% {
    opacity: 0.1;
    transform: translateY(0) scaleY(1);
  }
  50% {
    opacity: 0.5;
    transform: translateY(-6px) scaleY(1.3);
  }
}

.teapot-fact {
  font-size: var(--font-xs);
  color: var(--color-text-subtle);
  font-style: italic;
  margin: var(--spacing-md) 0;
  line-height: var(--line-height-relaxed);
}

.teapot-recipe {
  background: var(--bg-glass-light);
  border: 1px solid var(--color-border-light);
  border-radius: var(--radius-lg);
  padding: var(--spacing-md);
  text-align: left;
}

.recipe-title {
  margin: 0 0 var(--spacing-xs) 0;
  font-size: var(--font-sm);
  font-weight: var(--font-semibold);
  color: var(--color-brand-primary);
}

.teapot-recipe ul {
  margin: 0;
  padding-left: var(--spacing-lg);
  list-style: none;
}

.teapot-recipe li {
  font-size: var(--font-xs);
  color: var(--color-text-muted);
  line-height: var(--line-height-loose);
}

.teapot-recipe li::before {
  content: "~ ";
  color: var(--color-brand-primary-dark);
}

/* Responsive */
@media (max-width: 768px) {
  .error-code {
    font-size: 4rem;
  }

  .error-title {
    font-size: var(--font-2xl);
  }

  .error-content {
    padding: var(--spacing-2xl) var(--spacing-lg);
  }

  .error-actions {
    flex-direction: column;
  }
}
</style>

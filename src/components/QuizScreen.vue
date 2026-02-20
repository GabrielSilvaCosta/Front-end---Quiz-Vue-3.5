<script setup>
import IconHtml from './icons/IconHtml.vue'
import IconCss from './icons/IconCss.vue'
import IconJs from './icons/IconJs.vue'
import IconAccessibility from './icons/IconAccessibility.vue'
import IconSun from './icons/IconSun.vue'
import IconMoon from './icons/IconMoon.vue'

const props = defineProps({
  darkMode: Boolean,
})

const emit = defineEmits(['update:darkMode'])

const subjects = [
  { id: 'html', label: 'HTML', icon: IconHtml },
  { id: 'css', label: 'CSS', icon: IconCss },
  { id: 'javascript', label: 'JavaScript', icon: IconJs },
  { id: 'accessibility', label: 'Accessibility', icon: IconAccessibility },
]

function toggleTheme() {
  emit('update:darkMode', !props.darkMode)
}
</script>

<template>
  <div class="screen" :class="{ 'screen--dark': props.darkMode }">
    <header class="header">
      <button
        type="button"
        class="theme-toggle"
        aria-label="Alternar tema"
        @click="toggleTheme"
      >
        <component :is="props.darkMode ? IconMoon : IconSun" class="theme-icon" />
        <span class="theme-label">{{ props.darkMode ? 'Dark' : 'Light' }}</span>
      </button>
      <div class="avatar" aria-hidden="true" />
    </header>

    <main class="main">
      <section class="hero">
        <h1 class="title">Welcome to the<br />Frontend Quiz!</h1>
        <p class="subtitle">pick a subject to get started.</p>
      </section>

      <nav class="subjects" aria-label="Escolha um assunto">
        <button
          v-for="subject in subjects"
          :key="subject.id"
          type="button"
          class="subject-card"
          :data-subject="subject.id"
          @click="$emit('select', subject.id)"
        >
          <component :is="subject.icon" class="subject-icon" />
          <span class="subject-label">{{ subject.label }}</span>
        </button>
      </nav>
    </main>
  </div>
</template>

<style scoped>
.screen {
  --bg: rgba(48, 40, 113, 0.88);
  --card: #3b1fba;
  --text: #ffffff;
  --text-muted: #e1dddd;
  --accent: #f452ea;
  --avatar-bg: #f9f0ec;

  min-height: 100vh;
  background: var(--bg);
  font-family: 'Inter', system-ui, sans-serif;
  color: var(--text);
  transition: background 0.25s ease;
}

.screen.screen--dark {
  --bg: #3b3b59;
  --card: #603de3;
  --text: #ffffff;
  --text-muted: #c4c4d4;
  --accent: #e83dd9;
  --avatar-bg: #e8e4e0;
}

.header {
  position: absolute;
  top: 0;
  right: 0;
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.125rem 2rem;
}

.theme-toggle {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem 1rem 0.5rem 0.75rem;
  background: var(--accent);
  border: none;
  border-radius: 26px;
  color: var(--text);
  cursor: pointer;
  font-family: inherit;
  font-size: 1rem;
  font-weight: 500;
  transition: transform 0.15s ease, opacity 0.15s ease;
}

.theme-toggle:hover {
  opacity: 0.95;
  transform: scale(1.02);
}

.theme-toggle:focus-visible {
  outline: 2px solid var(--text);
  outline-offset: 2px;
}

.theme-icon {
  width: 28px;
  height: 28px;
  flex-shrink: 0;
}

.avatar {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  background: var(--avatar-bg);
  flex-shrink: 0;
}

.main {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: 4rem;
  max-width: 1440px;
  margin: 0 auto;
  min-height: 100vh;
  padding: 7rem 6rem 4rem 10rem;
  box-sizing: border-box;
}

.hero {
  max-width: 480px;
}

.title {
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 400;
  font-size: clamp(2.5rem, 5vw, 4rem);
  line-height: 1.21;
  margin: 0 0 2rem;
  color: var(--text);
}

.subtitle {
  font-family: 'Inria Serif', Georgia, serif;
  font-weight: 400;
  font-size: 1.75rem;
  line-height: 1.2;
  color: var(--text-muted);
  margin: 0;
}

.subjects {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
  min-width: 320px;
}

.subject-card {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  width: 100%;
  max-width: 526px;
  padding: 1.25rem 1.5rem;
  background: var(--card);
  border: none;
  border-radius: 24px;
  color: var(--text);
  cursor: pointer;
  font-family: inherit;
  text-align: left;
  transition: transform 0.15s ease, box-shadow 0.2s ease;
}

.subject-card:hover {
  transform: translateX(4px);
  box-shadow: 0 8px 24px rgba(59, 31, 186, 0.5);
}

.screen--dark .subject-card:hover {
  box-shadow: 0 8px 24px rgba(96, 61, 227, 0.5);
}

.subject-card:focus-visible {
  outline: 2px solid var(--text);
  outline-offset: 2px;
}

.subject-icon {
  width: 56px;
  height: 56px;
  flex-shrink: 0;
}

.subject-label {
  font-family: 'Inria Sans', system-ui, sans-serif;
  font-weight: 700;
  font-size: 1.75rem;
  line-height: 1.2;
}

@media (max-width: 900px) {
  .main {
    grid-template-columns: 1fr;
    padding: 6rem 2rem 3rem;
    text-align: center;
  }

  .hero {
    max-width: 100%;
  }

  .title {
    margin-bottom: 1.5rem;
  }

  .subjects {
    margin: 0 auto;
  }

  .header {
    padding: 1rem;
  }
}
</style>

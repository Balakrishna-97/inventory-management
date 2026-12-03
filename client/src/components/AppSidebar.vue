<template>
  <!--
    The <aside> reserves the column width in the app grid. The inner panel is what the
    user sees; on small screens it can float above the page as an overlay while the
    <aside> keeps reserving only the narrow rail, so opening it never reflows content.
  -->
  <aside class="sidebar" :class="{ 'is-rail': reservesRailOnly }">
    <div
      v-if="overlayOpen"
      class="sidebar-backdrop"
      aria-hidden="true"
      @click="overlayOpen = false"
    ></div>

    <div class="sidebar-panel" :class="{ 'icons-only': iconsOnly, 'is-overlay': overlayOpen }">
      <div class="sidebar-brand">
        <div class="brand-mark" aria-hidden="true">{{ brandInitial }}</div>
        <div v-if="!iconsOnly" class="brand-text">
          <span class="brand-name">{{ t('nav.companyName') }}</span>
          <span class="brand-subtitle">{{ t('nav.subtitle') }}</span>
        </div>
      </div>

      <nav class="sidebar-nav" aria-label="Main">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          class="nav-link"
          :class="{ 'is-root': item.to === '/' }"
          :title="iconsOnly ? t(item.labelKey) : undefined"
          :aria-label="iconsOnly ? t(item.labelKey) : undefined"
        >
          <svg
            class="nav-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path v-for="d in item.icon" :key="d" :d="d" />
          </svg>
          <span v-if="!iconsOnly" class="nav-label">{{ t(item.labelKey) }}</span>
        </router-link>
      </nav>

      <button
        type="button"
        class="sidebar-toggle"
        :aria-expanded="String(!iconsOnly)"
        :aria-label="iconsOnly ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
        :title="iconsOnly ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
        @click="toggle"
      >
        <svg
          class="nav-icon toggle-icon"
          :class="{ flipped: iconsOnly }"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="M11 17l-5-5 5-5" />
          <path d="M18 17l-5-5 5-5" />
        </svg>
        <span v-if="!iconsOnly" class="nav-label">{{ t('nav.collapseSidebar') }}</span>
      </button>
    </div>
  </aside>
</template>

<script>
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from '../composables/useI18n'

const STORAGE_KEY = 'sidebar-collapsed'
// Matches the layout breakpoint in App.vue: below this width the sidebar is always an icon rail
const SMALL_SCREEN_QUERY = '(max-width: 1023px)'

// Icons are 24x24 stroke paths so they inherit text color via currentColor
const navItems = [
  { to: '/', labelKey: 'nav.overview', icon: ['M3 3h7v7H3z', 'M14 3h7v7h-7z', 'M14 14h7v7h-7z', 'M3 14h7v7H3z'] },
  { to: '/inventory', labelKey: 'nav.inventory', icon: ['M21 8l-9-5-9 5v8l9 5 9-5V8z', 'M3 8l9 5 9-5', 'M12 13v8'] },
  { to: '/orders', labelKey: 'nav.orders', icon: ['M9 3h6v4H9z', 'M15 5h3a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h3', 'M9 12h6', 'M9 16h6'] },
  { to: '/spending', labelKey: 'nav.finance', icon: ['M12 2v20', 'M17 6H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6'] },
  { to: '/demand', labelKey: 'nav.demandForecast', icon: ['M3 17l6-6 4 4 8-8', 'M14 7h7v7'] },
  { to: '/reports', labelKey: 'nav.reports', icon: ['M4 20V10', 'M10 20V4', 'M16 20v-7', 'M3 20h18'] }
]

// localStorage can throw (privacy mode, disabled storage); fall back to expanded
const readCollapsedPreference = () => {
  try {
    return localStorage.getItem(STORAGE_KEY) === 'true'
  } catch {
    return false
  }
}

export default {
  name: 'AppSidebar',
  setup() {
    const { t } = useI18n()
    const route = useRoute()

    // Desktop choice, remembered across reloads
    const collapsedPreference = ref(readCollapsedPreference())

    const mediaQuery = window.matchMedia(SMALL_SCREEN_QUERY)
    const isSmallScreen = ref(mediaQuery.matches)

    // Small screens only: the rail can be temporarily expanded over the page
    const overlayOpen = ref(false)

    // Small screens show icons unless the overlay is open; desktop follows the saved preference
    const iconsOnly = computed(() =>
      isSmallScreen.value ? !overlayOpen.value : collapsedPreference.value
    )

    // Column width in the grid. The overlay floats, so on small screens the column stays a rail.
    const reservesRailOnly = computed(() => isSmallScreen.value || collapsedPreference.value)

    const brandInitial = computed(() => t('nav.companyName').charAt(0))

    const toggle = () => {
      if (isSmallScreen.value) {
        // Temporary expansion on small screens is not persisted: the next visit starts as a rail
        overlayOpen.value = !overlayOpen.value
        return
      }
      collapsedPreference.value = !collapsedPreference.value
      try {
        localStorage.setItem(STORAGE_KEY, String(collapsedPreference.value))
      } catch {
        // Storage unavailable: the toggle still works for this session
      }
    }

    const onMediaChange = (event) => {
      isSmallScreen.value = event.matches
      // Crossing the breakpoint should never leave a floating overlay behind
      overlayOpen.value = false
    }

    const onKeydown = (event) => {
      if (event.key === 'Escape' && overlayOpen.value) {
        overlayOpen.value = false
      }
    }

    // Picking a page from the overlay should reveal that page, so close it on navigation
    watch(() => route.path, () => {
      overlayOpen.value = false
    })

    onMounted(() => {
      mediaQuery.addEventListener('change', onMediaChange)
      document.addEventListener('keydown', onKeydown)
    })

    onBeforeUnmount(() => {
      mediaQuery.removeEventListener('change', onMediaChange)
      document.removeEventListener('keydown', onKeydown)
    })

    return {
      t,
      navItems,
      iconsOnly,
      overlayOpen,
      reservesRailOnly,
      brandInitial,
      toggle
    }
  }
}
</script>

<style scoped>
.sidebar {
  width: var(--sidebar-width-expanded);
  flex-shrink: 0;
  transition: width 200ms ease;
  /* Stacks above the sticky topbar (z-index 100) but below modals (1000+) */
  position: relative;
  z-index: 110;
}

.sidebar.is-rail {
  width: var(--sidebar-width-collapsed);
}

.sidebar-panel {
  position: sticky;
  top: 0;
  height: 100vh;
  width: 100%;
  display: flex;
  flex-direction: column;
  background: #0f172a;
  color: #cbd5e1;
  overflow: hidden;
  transition: width 200ms ease;
}

.sidebar-panel.is-overlay {
  position: fixed;
  left: 0;
  width: var(--sidebar-width-expanded);
  z-index: 2;
  box-shadow: 0 20px 40px rgba(15, 23, 42, 0.35);
}

.sidebar-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1;
  background: rgba(15, 23, 42, 0.45);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  height: var(--topbar-height);
  padding: 0 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  flex-shrink: 0;
}

.brand-mark {
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  background: #2563eb;
  color: #ffffff;
  font-weight: 700;
  font-size: 1rem;
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
  line-height: 1.25;
}

.brand-name {
  color: #ffffff;
  font-weight: 600;
  font-size: 0.875rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-subtitle {
  color: #94a3b8;
  font-size: 0.75rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: 0.75rem 0.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

/*
 * Link padding (14px) + icon (20px) + padding (14px) = 48px, which is exactly the rail
 * width minus the nav padding, so icons stay centered in both modes without a layout jump.
 */
.nav-link,
.sidebar-toggle {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  height: 40px;
  padding: 0 0.875rem;
  border-radius: 6px;
  color: #cbd5e1;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  white-space: nowrap;
  transition: background-color 120ms ease, color 120ms ease;
}

.nav-link:hover,
.sidebar-toggle:hover {
  background: rgba(255, 255, 255, 0.06);
  color: #ffffff;
}

/*
 * "/" would otherwise count as active for every route, so it only highlights on an exact
 * match. Other links use the inclusive class so future nested routes keep their parent lit.
 */
.nav-link:not(.is-root).router-link-active,
.nav-link.is-root.router-link-exact-active {
  background: rgba(255, 255, 255, 0.1);
  color: #ffffff;
}

.nav-link:not(.is-root).router-link-active::before,
.nav-link.is-root.router-link-exact-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  bottom: 8px;
  width: 3px;
  border-radius: 0 3px 3px 0;
  background: #3b82f6;
}

.nav-link:focus-visible,
.sidebar-toggle:focus-visible {
  outline: 2px solid #60a5fa;
  outline-offset: 2px;
}

.nav-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}

.nav-label {
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-toggle {
  margin: 0.5rem;
  border: none;
  background: transparent;
  color: #94a3b8;
  font-family: inherit;
  cursor: pointer;
  flex-shrink: 0;
}

.toggle-icon {
  transition: transform 200ms ease;
}

.toggle-icon.flipped {
  transform: rotate(180deg);
}

@media (prefers-reduced-motion: reduce) {
  .sidebar,
  .sidebar-panel,
  .toggle-icon {
    transition: none;
  }
}
</style>

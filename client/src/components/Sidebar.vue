<script>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { useI18n } from '../composables/useI18n'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

export default {
  name: 'Sidebar',
  components: { LanguageSwitcher, ProfileMenu },
  emits: ['show-profile-details', 'show-tasks'],
  setup() {
    const { t } = useI18n()
    // Auto-collapse at <= 1024px viewport width
    const collapsed = ref(window.innerWidth <= 1024)

    const updateCssVar = (isCollapsed) => {
      document.documentElement.style.setProperty(
        '--sidebar-width',
        isCollapsed ? '64px' : '240px'
      )
    }

    const toggle = () => {
      collapsed.value = !collapsed.value
      updateCssVar(collapsed.value)
    }

    const handleResize = () => {
      const shouldCollapse = window.innerWidth <= 1024
      if (shouldCollapse !== collapsed.value) {
        collapsed.value = shouldCollapse
        updateCssVar(shouldCollapse)
      }
    }

    onMounted(() => {
      updateCssVar(collapsed.value)
      window.addEventListener('resize', handleResize)
    })

    onBeforeUnmount(() => {
      window.removeEventListener('resize', handleResize)
    })

    return { t, collapsed, toggle }
  }
}
</script>

<template>
  <aside :class="['sidebar', { 'sidebar--collapsed': collapsed }]">

    <!-- Header: logo + toggle button -->
    <div class="sidebar-header">
      <div class="sidebar-brand" v-if="!collapsed">
        <h1 class="sidebar-logo-title">{{ t('nav.companyName') }}</h1>
        <span class="sidebar-logo-sub">{{ t('nav.subtitle') }}</span>
      </div>
      <button class="sidebar-toggle" @click="toggle" :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'">
        <!-- Chevron left when expanded, chevron right when collapsed -->
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline v-if="!collapsed" points="15 18 9 12 15 6"/>
          <polyline v-else points="9 18 15 12 9 6"/>
        </svg>
      </button>
    </div>

    <!-- Navigation -->
    <nav class="sidebar-nav">
      <router-link to="/" class="nav-item" active-class="" exact-active-class="nav-item--active" :title="collapsed ? t('nav.overview') : ''">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/>
        </svg>
        <span class="nav-label">{{ t('nav.overview') }}</span>
      </router-link>

      <router-link to="/inventory" class="nav-item" active-class="nav-item--active" :title="collapsed ? t('nav.inventory') : ''">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <path d="M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/>
        </svg>
        <span class="nav-label">{{ t('nav.inventory') }}</span>
      </router-link>

      <router-link to="/orders" class="nav-item" active-class="nav-item--active" :title="collapsed ? t('nav.orders') : ''">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <path d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2"/><rect x="9" y="3" width="6" height="4" rx="2"/><line x1="9" y1="12" x2="15" y2="12"/><line x1="9" y1="16" x2="13" y2="16"/>
        </svg>
        <span class="nav-label">{{ t('nav.orders') }}</span>
      </router-link>

      <router-link to="/spending" class="nav-item" active-class="nav-item--active" :title="collapsed ? t('nav.finance') : ''">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/>
        </svg>
        <span class="nav-label">{{ t('nav.finance') }}</span>
      </router-link>

      <router-link to="/demand" class="nav-item" active-class="nav-item--active" :title="collapsed ? t('nav.demandForecast') : ''">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/>
        </svg>
        <span class="nav-label">{{ t('nav.demandForecast') }}</span>
      </router-link>

      <router-link to="/reports" class="nav-item" active-class="nav-item--active" :title="collapsed ? 'Reports' : ''">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10 9 9 9 8 9"/>
        </svg>
        <span class="nav-label">Reports</span>
      </router-link>

      <router-link to="/restocking" class="nav-item" active-class="nav-item--active" :title="collapsed ? 'Restocking' : ''">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="1 4 1 10 7 10"/><polyline points="23 20 23 14 17 14"/><path d="M20.49 9A9 9 0 005.64 5.64L1 10m22 4l-4.64 4.36A9 9 0 013.51 15"/>
        </svg>
        <span class="nav-label">Restocking</span>
      </router-link>
    </nav>

    <!-- Footer: language + profile -->
    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu
        @show-profile-details="$emit('show-profile-details')"
        @show-tasks="$emit('show-tasks')"
      />
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 240px;
  height: 100vh;
  position: fixed;
  left: 0;
  top: 0;
  background: #1e293b;
  border-right: 1px solid #334155;
  z-index: 200;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  /* Smooth width transition */
  transition: width 0.2s ease;
}

.sidebar--collapsed {
  width: 64px;
}

/* ── Header ── */
.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.25rem 1rem;
  border-bottom: 1px solid #334155;
  flex-shrink: 0;
  min-height: 68px;
}

.sidebar--collapsed .sidebar-header {
  justify-content: center;
  padding: 1.25rem 0;
}

.sidebar-brand {
  overflow: hidden;
}

.sidebar-logo-title {
  font-size: 1rem;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: -0.025em;
  margin: 0;
  white-space: nowrap;
}

.sidebar-logo-sub {
  display: block;
  font-size: 0.75rem;
  color: #94a3b8;
  font-weight: 400;
  margin-top: 0.25rem;
  white-space: nowrap;
}

/* Toggle button */
.sidebar-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 6px;
  border: 1px solid #334155;
  background: transparent;
  color: #64748b;
  cursor: pointer;
  flex-shrink: 0;
  transition: all 0.15s ease;
}

.sidebar-toggle:hover {
  background: #334155;
  color: #e2e8f0;
  border-color: #475569;
}

/* ── Navigation ── */
.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  padding: 0.75rem 0;
  scrollbar-width: thin;
  scrollbar-color: #334155 transparent;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 1.25rem;
  margin: 0.125rem 0.75rem;
  border-radius: 8px;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  color: #94a3b8;
  transition: all 0.15s ease;
  white-space: nowrap;
}

.nav-item:hover {
  color: #e2e8f0;
  background: #334155;
}

.nav-item--active {
  color: #ffffff !important;
  background: #2563eb !important;
}

.nav-item svg {
  flex-shrink: 0;
}

/* Icons-only mode: center icons, hide labels */
.sidebar--collapsed .nav-item {
  justify-content: center;
  padding: 0.625rem;
  margin: 0.125rem 0.5rem;
  gap: 0;
}

.nav-label {
  transition: opacity 0.15s ease;
  overflow: hidden;
}

.sidebar--collapsed .nav-label {
  opacity: 0;
  width: 0;
  pointer-events: none;
}

/* ── Footer ── */
.sidebar-footer {
  padding: 1rem 0.75rem;
  border-top: 1px solid #334155;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex-shrink: 0;
}

.sidebar--collapsed .sidebar-footer {
  padding: 0.75rem 0.5rem;
  align-items: center;
}

/* Dark theme overrides for child component buttons */
.sidebar-footer :deep(.profile-button),
.sidebar-footer :deep(.language-button) {
  background: transparent;
  border-color: #334155;
  color: #94a3b8;
  width: 100%;
  justify-content: flex-start;
  transition: all 0.15s ease;
}

.sidebar-footer :deep(.profile-button):hover,
.sidebar-footer :deep(.language-button):hover {
  background: #334155;
  border-color: #475569;
  color: #e2e8f0;
}

.sidebar-footer :deep(.profile-name),
.sidebar-footer :deep(.language-label) {
  color: #94a3b8;
  transition: opacity 0.15s ease;
}

.sidebar-footer :deep(.chevron) {
  color: #64748b;
  transition: opacity 0.15s ease;
}

/* Collapsed footer: hide labels and chevrons, centre icon */
.sidebar--collapsed .sidebar-footer :deep(.profile-name),
.sidebar--collapsed .sidebar-footer :deep(.language-label),
.sidebar--collapsed .sidebar-footer :deep(.chevron) {
  opacity: 0;
  width: 0;
  overflow: hidden;
}

.sidebar--collapsed .sidebar-footer :deep(.profile-button),
.sidebar--collapsed .sidebar-footer :deep(.language-button) {
  justify-content: center;
  padding: 0.5rem;
  width: auto;
}

/* Dropdowns open UPWARD */
.sidebar-footer :deep(.dropdown-menu) {
  bottom: calc(100% + 0.5rem);
  top: auto;
  left: 0;
  right: 0;
  width: 100%;
}
</style>

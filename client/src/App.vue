<template>
  <div class="app-shell">
    <aside class="sidebar" :class="{ collapsed: sidebarCollapsed }">
      <div class="sidebar-brand">
        <svg width="28" height="28" viewBox="0 0 28 28">
          <rect width="28" height="28" rx="6" fill="#3b82f6"/>
          <rect x="7" y="7" width="6" height="6" rx="1" fill="white" opacity="0.9"/>
          <rect x="15" y="7" width="6" height="6" rx="1" fill="white" opacity="0.6"/>
          <rect x="7" y="15" width="6" height="6" rx="1" fill="white" opacity="0.6"/>
          <rect x="15" y="15" width="6" height="6" rx="1" fill="white" opacity="0.3"/>
        </svg>
        <div class="brand-text" v-show="!sidebarCollapsed">
          <div class="brand-name">FactoryOps</div>
          <div class="brand-sub">Inventory</div>
        </div>
        <button class="sidebar-toggle" @click="toggleSidebar" :title="sidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M15 18l-6-6 6-6"/>
          </svg>
        </button>
      </div>

      <nav class="sidebar-nav">
        <router-link
          v-for="item in navItems"
          :key="item.path"
          :to="item.path"
          custom
          v-slot="{ navigate, href }"
        >
          <a
            :href="href"
            @click="navigate"
            class="nav-item"
            :class="{ active: $route.path === item.path }"
            :data-tooltip="item.label"
          >
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <path v-if="item.icon === 'home'" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>
              <path v-else-if="item.icon === 'cube'" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
              <path v-else-if="item.icon === 'clipboard'" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"/>
              <path v-else-if="item.icon === 'currency'" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
              <path v-else-if="item.icon === 'chart'" d="M7 12l3-3 3 3 4-4M8 21l4-4 4 4M3 4h18M4 4h16v12a1 1 0 01-1 1H5a1 1 0 01-1-1V4z"/>
              <path v-else-if="item.icon === 'document'" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
            </svg>
            <span v-show="!sidebarCollapsed">{{ item.label }}</span>
          </a>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <div class="lang-row" v-show="!sidebarCollapsed">
          <LanguageSwitcher />
        </div>
        <div class="sidebar-user" @click="showProfileDetails = true" :data-tooltip="sidebarCollapsed ? currentUser.name : null">
          <div class="user-avatar">{{ userInitials }}</div>
          <template v-if="!sidebarCollapsed">
            <div class="user-info">
              <span class="user-name">{{ currentUser.name }}</span>
              <span class="user-role">{{ currentUser.jobTitle }}</span>
            </div>
            <button class="tasks-btn" @click.stop="showTasks = true" title="Tasks">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/>
              </svg>
            </button>
          </template>
        </div>
      </div>
    </aside>

    <div class="content-column" :class="{ 'sidebar-collapsed': sidebarCollapsed }">
      <header class="content-topbar">
        <span class="page-title">{{ currentPageTitle }}</span>
        <FilterBar />
      </header>
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser, getInitials } = useAuth()
    const { t } = useI18n()
    const route = useRoute()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Sidebar collapsed state — persisted in localStorage
    const sidebarCollapsed = ref(localStorage.getItem('sidebar-collapsed') === 'true')

    const toggleSidebar = () => {
      sidebarCollapsed.value = !sidebarCollapsed.value
      localStorage.setItem('sidebar-collapsed', sidebarCollapsed.value)
    }

    const handleResize = () => {
      if (window.innerWidth < 1024) {
        sidebarCollapsed.value = true
      }
    }

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const userInitials = computed(() => {
      const name = currentUser.value.name
      const words = name.trim().split(/\s+/)
      if (words.length === 1) return words[0][0].toUpperCase()
      return (words[0][0] + words[words.length - 1][0]).toUpperCase()
    })

    const navItems = computed(() => [
      { path: '/',          label: t('nav.overview'),       icon: 'home' },
      { path: '/inventory', label: t('nav.inventory'),      icon: 'cube' },
      { path: '/orders',    label: t('nav.orders'),         icon: 'clipboard' },
      { path: '/spending',  label: t('nav.finance'),        icon: 'currency' },
      { path: '/demand',    label: t('nav.demandForecast'), icon: 'chart' },
      { path: '/reports',   label: 'Reports',               icon: 'document' },
    ])

    const pageTitles = {
      '/':          () => t('nav.overview'),
      '/inventory': () => t('nav.inventory'),
      '/orders':    () => t('nav.orders'),
      '/spending':  () => t('nav.finance'),
      '/demand':    () => t('nav.demandForecast'),
      '/reports':   () => 'Reports',
    }

    const currentPageTitle = computed(() => {
      const fn = pageTitles[route.path]
      return fn ? fn() : ''
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(() => {
      loadTasks()
      if (window.innerWidth < 1024) sidebarCollapsed.value = true
      window.addEventListener('resize', handleResize)
    })

    onUnmounted(() => {
      window.removeEventListener('resize', handleResize)
    })

    return {
      t,
      currentUser,
      userInitials,
      navItems,
      currentPageTitle,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask,
      sidebarCollapsed,
      toggleSidebar
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: #f8fafc;
  color: #1e293b;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

:root {
  --sidebar-bg: #0f172a;
  --sidebar-width: 240px;
  --sidebar-collapsed-width: 64px;
  --sidebar-border: #1e293b;
  --sidebar-text: #94a3b8;
  --sidebar-text-hover: #e2e8f0;
  --sidebar-active-bg: #1e293b;
  --sidebar-active-fg: #f1f5f9;
  --sidebar-accent: #3b82f6;
  --topbar-bg: #ffffff;
  --topbar-border: #e2e8f0;
  --topbar-height: 56px;
  --content-bg: #f8fafc;
  --content-padding: 1.5rem 2rem;
}

.app-shell {
  display: flex;
  height: 100vh;
  overflow: hidden;
}

.sidebar {
  width: var(--sidebar-width);
  min-width: var(--sidebar-width);
  background: var(--sidebar-bg);
  border-right: 1px solid var(--sidebar-border);
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0; left: 0; bottom: 0;
  z-index: 100;
  overflow-y: auto;
  transition: width 0.25s ease;
}

.sidebar.collapsed {
  width: var(--sidebar-collapsed-width);
  min-width: var(--sidebar-collapsed-width);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 16px;
  height: 72px;
  border-bottom: 1px solid var(--sidebar-border);
  flex-shrink: 0;
}
.brand-name { font-size: 0.9375rem; font-weight: 600; color: #f1f5f9; line-height: 1.2; }
.brand-sub  { font-size: 0.6875rem; color: #475569; }

.brand-text { display: flex; flex-direction: column; flex: 1; min-width: 0; }

.sidebar.collapsed .sidebar-brand {
  justify-content: center;
  padding: 0 8px;
  gap: 0;
}

.sidebar-toggle {
  margin-left: auto;
  background: none;
  border: none;
  color: #475569;
  cursor: pointer;
  padding: 6px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.15s;
  flex-shrink: 0;
}
.sidebar-toggle:hover { color: #94a3b8; background: #1e293b; }
.sidebar.collapsed .sidebar-toggle svg {
  transform: rotate(180deg);
}
.sidebar.collapsed .sidebar-toggle {
  margin-left: 0;
}

.sidebar-nav {
  flex: 1;
  padding: 8px 0;
  overflow-y: auto;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  margin: 2px 8px;
  border-radius: 7px;
  color: var(--sidebar-text);
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  transition: all 0.15s ease;
  border-left: 3px solid transparent;
  box-sizing: border-box;
}
.nav-item:hover {
  color: var(--sidebar-text-hover);
  background: var(--sidebar-active-bg);
}
.nav-item.active {
  color: var(--sidebar-active-fg);
  background: var(--sidebar-active-bg);
  border-left-color: var(--sidebar-accent);
  margin-left: 0;
  padding-left: 17px;
  border-radius: 0 7px 7px 0;
}

.sidebar.collapsed .nav-item {
  justify-content: center;
  padding: 10px 0;
  margin: 2px 8px;
  border-left-color: transparent;
  border-radius: 7px;
  position: relative;
}
.sidebar.collapsed .nav-item.active {
  border-left-color: transparent;
  margin-left: 8px;
  padding-left: 0;
  border-radius: 7px;
  box-shadow: inset 3px 0 0 var(--sidebar-accent);
}

/* Tooltips for collapsed nav items and user row */
.sidebar.collapsed [data-tooltip] {
  position: relative;
}
.sidebar.collapsed [data-tooltip]::after {
  content: attr(data-tooltip);
  position: absolute;
  left: calc(100% + 10px);
  top: 50%;
  transform: translateY(-50%);
  background: #1e293b;
  color: #f1f5f9;
  font-size: 0.75rem;
  font-weight: 500;
  padding: 5px 10px;
  border-radius: 6px;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.15s;
  z-index: 200;
  border: 1px solid #334155;
}
.sidebar.collapsed [data-tooltip]:hover::after {
  opacity: 1;
}

.sidebar-footer {
  border-top: 1px solid var(--sidebar-border);
  flex-shrink: 0;
}
.lang-row {
  padding: 8px 16px;
  border-bottom: 1px solid var(--sidebar-border);
}
.sidebar-user {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 16px;
  cursor: pointer;
  transition: background 0.15s;
}
.sidebar-user:hover { background: var(--sidebar-active-bg); }
.user-avatar {
  width: 32px; height: 32px;
  border-radius: 50%;
  background: #334155;
  color: #94a3b8;
  font-size: 0.75rem;
  font-weight: 600;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.user-info { flex: 1; min-width: 0; }
.user-name { display: block; font-size: 0.8rem; color: #e2e8f0; font-weight: 500; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.user-role { display: block; font-size: 0.7rem; color: #475569; }
.tasks-btn {
  margin-left: auto;
  background: none; border: none;
  color: #475569; cursor: pointer;
  padding: 4px; border-radius: 4px;
  display: flex; align-items: center;
  transition: all 0.15s;
}
.tasks-btn:hover { color: #94a3b8; background: #334155; }

.sidebar.collapsed .sidebar-footer {
  border-top: 1px solid var(--sidebar-border);
}
.sidebar.collapsed .sidebar-user {
  justify-content: center;
  padding: 12px 8px;
}

.content-column {
  margin-left: var(--sidebar-width);
  flex: 1;
  display: flex;
  flex-direction: column;
  height: 100vh;
  overflow: hidden;
  transition: margin-left 0.25s ease;
}

.content-column.sidebar-collapsed {
  margin-left: var(--sidebar-collapsed-width);
}

.content-topbar {
  height: var(--topbar-height);
  background: var(--topbar-bg);
  border-bottom: 1px solid var(--topbar-border);
  display: flex;
  align-items: center;
  padding: 0 2rem;
  gap: 1rem;
  flex-shrink: 0;
  z-index: 50;
}
.page-title {
  font-size: 0.9375rem;
  font-weight: 600;
  color: #0f172a;
  white-space: nowrap;
  margin-right: auto;
}

.main-content {
  flex: 1;
  overflow-y: auto;
  padding: var(--content-padding);
  background: var(--content-bg);
}

/* Compact FilterBar inside top bar */
.content-topbar .filters-bar,
.content-topbar .filters-container,
.content-topbar .filter-controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: nowrap;
}
.content-topbar select,
.content-topbar .filter-select {
  font-size: 0.8rem;
  padding: 5px 10px;
  height: 32px;
  border-radius: 6px;
}
.content-topbar .filter-label,
.content-topbar label {
  display: none;
}
.content-topbar button,
.content-topbar .reset-btn,
.content-topbar .reset-filters-btn {
  font-size: 0.8rem;
  padding: 5px 12px;
  height: 32px;
}

/* ─── Utility / shared styles (unchanged) ─── */

.page-header {
  margin-bottom: 1.5rem;
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: #64748b;
  font-size: 0.938rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-bottom: 1.5rem;
}

.stat-card {
  background: white;
  padding: 1.25rem;
  border-radius: 10px;
  border: 1px solid #e2e8f0;
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.stat-label {
  color: #64748b;
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.625rem;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: #ea580c;
}

.stat-card.success .stat-value {
  color: #059669;
}

.stat-card.danger .stat-value {
  color: #dc2626;
}

.stat-card.info .stat-value {
  color: #2563eb;
}

.card {
  background: white;
  border-radius: 10px;
  padding: 1.25rem;
  border: 1px solid #e2e8f0;
  margin-bottom: 1.25rem;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid #e2e8f0;
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8fafc;
  border-top: 1px solid #e2e8f0;
  border-bottom: 1px solid #e2e8f0;
}

th {
  text-align: left;
  padding: 0.5rem 0.75rem;
  font-weight: 600;
  color: #475569;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: 0.5rem 0.75rem;
  border-top: 1px solid #f1f5f9;
  color: #334155;
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: #f8fafc;
}

.badge {
  display: inline-block;
  padding: 0.313rem 0.75rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: #d1fae5;
  color: #065f46;
}

.badge.warning {
  background: #fed7aa;
  color: #92400e;
}

.badge.danger {
  background: #fecaca;
  color: #991b1b;
}

.badge.info {
  background: #dbeafe;
  color: #1e40af;
}

.badge.increasing {
  background: #d1fae5;
  color: #065f46;
}

.badge.decreasing {
  background: #fecaca;
  color: #991b1b;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: #fecaca;
  color: #991b1b;
}

.badge.medium {
  background: #fed7aa;
  color: #92400e;
}

.badge.low {
  background: #dbeafe;
  color: #1e40af;
}

.loading {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}
</style>

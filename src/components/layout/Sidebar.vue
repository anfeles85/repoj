<script setup lang="ts">
import { ref } from 'vue'
import { useRoute } from 'vue-router'
import { useAuthStore } from '@/stores/authStore'

defineProps<{
  toggled: boolean
  mobileOpen: boolean
}>()

const emit = defineEmits<{
  (e: 'toggleSidebar'): void
  (e: 'closeMobile'): void
}>()

const route = useRoute()
const authStore = useAuthStore()
const helpMenuOpen = ref(false)

const toggleHelpMenu = () => {
  helpMenuOpen.value = !helpMenuOpen.value
}

const isCurrentRoute = (path: string) => {
  if (path === '/') return route.path === '/'
  return route.path.startsWith(path)
}
</script>

<template>
  <!-- Backdrop para móviles -->
  <div
    v-if="mobileOpen"
    class="sidebar-backdrop d-md-none"
    @click="emit('closeMobile')"
  ></div>

  <!-- Sidebar Principal -->
  <aside
    :class="[
      'sidebar',
      { toggled: toggled, 'mobile-open': mobileOpen }
    ]"
  >
      <!-- Logo / Marca -->
      <router-link
        to="/"
        class="sidebar-brand text-decoration-none"
        @click="emit('closeMobile')"
      >
        <div class="sidebar-brand-icon">
          <img src="/logo_repoj.png" alt="Logo REPOJ" class="auth-card-logo" />
        </div>        
      </router-link>

      <!-- Encabezado de sección -->
      <div class="sidebar-heading">
        Módulos Principales
      </div>

      <!-- Menú de Navegación -->
      <ul class="sidebar-nav">
        <!-- Dashboard -->
        <li class="nav-item">
          <router-link
            to="/"
            class="nav-link"
            :class="{ active: isCurrentRoute('/') }"
            @click="emit('closeMobile')"
          >
            <i class="fas fa-tachometer-alt"></i>
            <span>Dashboard</span>
          </router-link>
        </li>

        <!-- Grupos -->
        <li class="nav-item">
          <router-link
            to="/grupos"
            class="nav-link"
            :class="{ active: isCurrentRoute('/grupos') }"
            @click="emit('closeMobile')"
          >
            <i class="fas fa-users-rectangle"></i>
            <span>Grupos</span>
          </router-link>
        </li>

        <!-- Análisis de Juicios Evaluativos -->
        <li class="nav-item">
          <router-link
            to="/analisis-juicios"
            class="nav-link"
            :class="{ active: isCurrentRoute('/analisis-juicios') }"
            @click="emit('closeMobile')"
          >
            <i class="fas fa-chart-pie"></i>
            <span>Análisis Juicios</span>
          </router-link>
        </li>

        <!-- Perfil -->
        <li class="nav-item">
          <router-link
            to="/perfil"
            class="nav-link"
            :class="{ active: isCurrentRoute('/perfil') }"
            @click="emit('closeMobile')"
          >
            <i class="fas fa-user-circle"></i>
            <span>Perfil</span>
          </router-link>
        </li>

        <!-- Encabezado de Administración (Solo para Administrador) -->
        <template v-if="authStore.isAdmin">
          <div class="sidebar-heading mt-2">
            Administración
          </div>

          <!-- Usuarios -->
          <li class="nav-item">
            <router-link
              to="/usuarios"
              class="nav-link"
              :class="{ active: isCurrentRoute('/usuarios') }"
              @click="emit('closeMobile')"
            >
              <i class="fas fa-users-cog"></i>
              <span>Usuarios</span>
            </router-link>
          </li>
        </template>

        <!-- Ayuda -->
        <li class="nav-item">
          <button
            type="button"
            class="nav-link help-toggle w-100 border-0 bg-transparent text-start"
            :aria-expanded="helpMenuOpen"
            title="Ayuda"
            @click="toggleHelpMenu"
          >
            <i class="fas fa-circle-question"></i>
            <span>Ayuda</span>
            <i
              class="fas help-chevron"
              :class="helpMenuOpen ? 'fa-chevron-up' : 'fa-chevron-down'"
            ></i>
          </button>

          <ul v-show="helpMenuOpen" class="sidebar-submenu">
            <li>
              <a
                href="/manual/crear_grupo/crear_grupo.html"
                target="_blank"
                rel="noopener noreferrer"
                class="nav-link submenu-link"
                title="Crear grupo"
                @click="emit('closeMobile')"
              >
                <i class="fas fa-book"></i>
                <span>Crear grupo</span>
              </a>
            </li>
            <li>
              <a
                href="/manual/analisis_juicios/analisis_juicios.html"
                target="_blank"
                rel="noopener noreferrer"
                class="nav-link submenu-link"
                title="Análisis de juicios"
                @click="emit('closeMobile')"
              >
                <i class="fas fa-book-open"></i>
                <span>Análisis de juicios</span>
              </a>
            </li>
          </ul>
        </li>
      </ul>

      <!-- Botón inferior para colapsar barra en escritorio -->
      <div class="sidebar-toggler-wrapper d-none d-md-block">
        <button
          type="button"
          class="sidebar-toggler"
          title="Alternar ancho de barra"
          @click="emit('toggleSidebar')"
        >
          <i :class="toggled ? 'fas fa-chevron-right' : 'fas fa-chevron-left'"></i>
        </button>
      </div>
    </aside>
</template>

<style scoped>
.sidebar-brand {
  height: auto;
  min-height: 95px;
  padding: 0.75rem 1rem;
}

.sidebar-brand-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
}

.auth-card-logo {
  height: 80px;
  width: auto;
  max-width: 100%;
  object-fit: contain;
  transition: transform 0.25s ease;
  filter: drop-shadow(0 4px 10px rgba(0, 0, 0, 0.25));
}

.sidebar-brand:hover .auth-card-logo {
  transform: scale(1.05);
}

.sidebar.toggled .sidebar-brand {
  min-height: 75px;
  padding: 0.5rem;
}

.sidebar.toggled .auth-card-logo {
  height: 50px;
  max-width: 65px;
}

.help-toggle {
  cursor: pointer;
}

.help-chevron {
  width: auto !important;
  margin-left: auto;
  margin-right: 0 !important;
  font-size: 0.75rem !important;
}

.sidebar-submenu {
  list-style: none;
  padding: 0.25rem 0 0.25rem 1.25rem;
  margin: 0;
}

.submenu-link {
  padding: 0.5rem 0.75rem !important;
  font-size: 0.85rem !important;
  text-decoration: none;
}

.sidebar.toggled .help-toggle {
  justify-content: center;
}

.sidebar.toggled .help-chevron {
  display: none;
}

.sidebar.toggled .sidebar-submenu {
  padding-left: 0;
}
</style>

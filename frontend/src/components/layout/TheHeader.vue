<template>
  <header class="bg-white shadow-sm border-b">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo/Brand -->
        <div class="flex items-center">
          <h1 class="text-2xl font-bold text-primary-900">xx-beastmodel</h1>
        </div>
        
        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8">
          <router-link 
            to="/dashboard" 
            class="text-gray-700 hover:text-primary-600 px-3 py-2 rounded-md text-sm font-medium transition-colors"
            active-class="text-primary-600"
          >
            Dashboard
          </router-link>
          <router-link 
            to="/categories" 
            class="text-gray-700 hover:text-primary-600 px-3 py-2 rounded-md text-sm font-medium transition-colors"
            active-class="text-primary-600"
          >
            Categorias
          </router-link>
          <router-link 
            to="/settings" 
            class="text-gray-700 hover:text-primary-600 px-3 py-2 rounded-md text-sm font-medium transition-colors"
            active-class="text-primary-600"
          >
            Configurações
          </router-link>
        </nav>
        
        <!-- Mobile menu button -->
        <div class="md:hidden">
          <button
            @click="toggleMobileMenu"
            class="text-gray-700 hover:text-primary-600 focus:outline-none focus:text-primary-600 p-2"
            :aria-label="isMobileMenuOpen ? 'Fechar menu' : 'Abrir menu'"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            role="button"
          >
            <!-- Hamburger icon -->
            <svg 
              v-if="!isMobileMenuOpen" 
              class="h-6 w-6" 
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path 
                stroke-linecap="round" 
                stroke-linejoin="round" 
                stroke-width="2" 
                d="M4 6h16M4 12h16M4 18h16"
              />
            </svg>
            <!-- Close icon -->
            <svg 
              v-else 
              class="h-6 w-6" 
              fill="none" 
              stroke="currentColor" 
              viewBox="0 0 24 24"
            >
              <path 
                stroke-linecap="round" 
                stroke-linejoin="round" 
                stroke-width="2" 
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>
        
        <!-- User menu (desktop) -->
        <div class="hidden md:flex items-center space-x-4">
          <span class="text-sm text-gray-700">Olá, {{ user?.name }}</span>
          <button
            @click="handleLogout"
            class="btn btn-secondary text-sm"
          >
            Sair
          </button>
        </div>
      </div>
    </div>
    
    <!-- Mobile menu dropdown -->
    <div
      v-if="isMobileMenuOpen"
      id="mobile-menu"
      class="md:hidden bg-white border-t"
    >
      <div class="px-2 pt-2 pb-3 space-y-1">
        <router-link 
          to="/" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-primary-600 hover:bg-gray-50 transition-colors"
          active-class="text-primary-600 bg-gray-50"
        >
          Home
        </router-link>
        <router-link 
          to="/categories" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-primary-600 hover:bg-gray-50 transition-colors"
          active-class="text-primary-600 bg-gray-50"
        >
          Categorias
        </router-link>
        <router-link 
          to="/settings" 
          @click="closeMobileMenu"
          class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-primary-600 hover:bg-gray-50 transition-colors"
          active-class="text-primary-600 bg-gray-50"
        >
          Configurações
        </router-link>
        <div class="border-t pt-3 mt-3">
          <div class="px-3 py-2">
            <p class="text-sm text-gray-700">Olá, {{ user?.name }}</p>
          </div>
          <button
            @click="handleLogout"
            class="btn btn-secondary w-full text-left px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-primary-600 hover:bg-gray-50 transition-colors"
          >
            Sair
          </button>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

export default {
  name: 'TheHeader',
  setup() {
    const router = useRouter()
    const authStore = useAuthStore()
    const isMobileMenuOpen = ref(false)
    
    // Computed property para o usuário
    const user = computed(() => authStore.user)
    
    // Função para alternar o menu mobile
    const toggleMobileMenu = () => {
      isMobileMenuOpen.value = !isMobileMenuOpen.value
    }
    
    // Função para fechar o menu mobile
    const closeMobileMenu = () => {
      isMobileMenuOpen.value = false
    }
    
    // Função para logout
    const handleLogout = () => {
      authStore.logout()
      router.push('/')
    }
    
    return {
      user,
      isMobileMenuOpen,
      toggleMobileMenu,
      closeMobileMenu,
      handleLogout
    }
  }
}
</script>

<style scoped>
/* Estilos adicionais para o componente TheHeader */
</style>
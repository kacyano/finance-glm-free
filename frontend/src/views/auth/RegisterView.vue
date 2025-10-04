<template>
  <div class="min-h-screen bg-gradient-to-br from-primary-50 to-primary-100 flex items-center justify-center">
    <div class="max-w-md w-full space-y-8">
      <div class="text-center">
        <h1 class="text-4xl font-bold text-primary-900 mb-4">xx-beastmodel</h1>
        <p class="text-primary-600">Crie sua conta</p>
      </div>
      
      <div class="bg-white p-8 rounded-lg shadow-md">
        <form @submit.prevent="handleRegister" class="space-y-6">
          <div>
            <label for="name" class="block text-sm font-medium text-gray-700 mb-2">
              Nome
            </label>
            <input
              id="name"
              v-model="form.name"
              type="text"
              class="input"
              placeholder="Digite seu nome"
              required
            />
          </div>
          
          <div>
            <label for="email" class="block text-sm font-medium text-gray-700 mb-2">
              Email
            </label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              class="input"
              placeholder="Digite seu email"
              required
            />
          </div>
          
          <div>
            <label for="password" class="block text-sm font-medium text-gray-700 mb-2">
              Senha
            </label>
            <input
              id="password"
              v-model="form.password"
              type="password"
              class="input"
              placeholder="Digite sua senha (mínimo 6 caracteres)"
              required
            />
          </div>
          
          <div>
            <label for="confirmPassword" class="block text-sm font-medium text-gray-700 mb-2">
              Confirmar Senha
            </label>
            <input
              id="confirmPassword"
              v-model="form.confirmPassword"
              type="password"
              class="input"
              placeholder="Confirme sua senha"
              required
            />
          </div>
          
          <div v-if="error" class="bg-red-50 border border-red-200 text-red-600 px-4 py-3 rounded">
            {{ error }}
          </div>
          
          <button
            type="submit"
            :disabled="loading"
            class="w-full btn btn-primary disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {{ loading ? 'Criando conta...' : 'Criar Conta' }}
          </button>
        </form>
        
        <div class="mt-6 text-center">
          <p class="text-sm text-gray-600">
            Já tem uma conta?
            <router-link to="/login" class="text-primary-600 hover:text-primary-500 font-medium">
              Faça login
            </router-link>
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { useAuthStore } from '@/stores/auth'
import { ref } from 'vue'
import { useRouter } from 'vue-router'

export default {
  name: 'RegisterView',
  setup() {
    const authStore = useAuthStore()
    const router = useRouter()
    
    const form = ref({
      name: '',
      email: '',
      password: '',
      confirmPassword: ''
    })
    
    const loading = ref(false)
    const error = ref('')
    
    const validateForm = () => {
      if (form.value.password !== form.value.confirmPassword) {
        error.value = 'As senhas não coincidem'
        return false
      }
      
      if (form.value.password.length < 6) {
        error.value = 'A senha deve ter no mínimo 6 caracteres'
        return false
      }
      
      error.value = ''
      return true
    }
    
    const handleRegister = async () => {
      if (!validateForm()) return
      
      loading.value = true
      error.value = ''
      
      try {
        const result = await authStore.register(form.value.name, form.value.email, form.value.password)
        
        if (result.success) {
          router.push('/dashboard')
        } else {
          error.value = result.message
        }
      } catch (err) {
        error.value = 'Erro ao criar conta. Tente novamente.'
      } finally {
        loading.value = false
      }
    }
    
    return {
      form,
      loading,
      error,
      handleRegister
    }
  }
}
</script>
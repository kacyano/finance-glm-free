<template>
  <div class="min-h-screen bg-gradient-to-br from-primary-50 to-primary-100 flex items-center justify-center">
    <div class="max-w-md w-full space-y-8">
      <div class="text-center">
        <h1 class="text-4xl font-bold text-primary-900 mb-4">xx-beastmodel</h1>
        <p class="text-primary-600 mb-8">Sistema de gestão e modelagem</p>
      </div>
      
      <div class="bg-white p-8 rounded-lg shadow-md">
        <div class="space-y-6">
          <div class="text-center">
            <h2 class="text-2xl font-semibold text-gray-900 mb-2">Bem-vindo!</h2>
            <p class="text-gray-600">Faça login para acessar o sistema</p>
          </div>
          
          <div class="space-y-4">
            <router-link 
              to="/login" 
              class="w-full btn btn-primary block text-center"
            >
              Entrar
            </router-link>
            
            <router-link 
              to="/register" 
              class="w-full btn btn-secondary block text-center"
            >
              Criar Conta
            </router-link>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeView'
}
</script>
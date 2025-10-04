<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 9: Watchers</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Watchers</h5>
          </div>
          <div class="card-body">
            <p>Los watchers permiten ejecutar código cuando cambian los datos reactivos:</p>
            <ul>
              <li><strong>watch()</strong> - Observa cambios en una fuente de datos</li>
              <li><strong>watchEffect()</strong> - Ejecuta código reactivamente</li>
              <li><strong>Efectos secundarios</strong> - API calls, manipulación del DOM, etc.</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="mb-3">
              <label class="form-label">Buscar usuario:</label>
              <input 
                v-model="searchQuery" 
                type="text" 
                class="form-control" 
                placeholder="Escribe un nombre de usuario..."
              >
            </div>
            
            <div v-if="loading" class="alert alert-info">
              <div class="spinner-border spinner-border-sm me-2" role="status"></div>
              Buscando usuario...
            </div>
            
            <div v-else-if="user" class="card">
              <div class="card-body">
                <h5 class="card-title">{{ user.name }}</h5>
                <p class="card-text">
                  <strong>Email:</strong> {{ user.email }}<br>
                  <strong>Teléfono:</strong> {{ user.phone }}<br>
                  <strong>Sitio web:</strong> {{ user.website }}
                </p>
              </div>
            </div>
            
            <div v-else-if="searchQuery && !loading" class="alert alert-warning">
              No se encontró el usuario "{{ searchQuery }}"
            </div>
            
            <div v-else class="alert alert-secondary">
              Escribe un nombre de usuario para buscar
            </div>
            
            <div class="mt-3">
              <small class="text-muted">
                Última búsqueda: {{ lastSearch || 'Ninguna' }}
              </small>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion8" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion10" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const searchQuery = ref('')
const user = ref(null)
const loading = ref(false)
const lastSearch = ref('')

// Simulación de usuarios
const mockUsers = [
  { id: 1, name: 'Juan Pérez', email: 'juan@email.com', phone: '555-1234', website: 'juan.com' },
  { id: 2, name: 'María García', email: 'maria@email.com', phone: '555-5678', website: 'maria.com' },
  { id: 3, name: 'Carlos López', email: 'carlos@email.com', phone: '555-9012', website: 'carlos.com' }
]

// Watcher para la búsqueda
watch(searchQuery, async (newQuery) => {
  if (newQuery.trim()) {
    loading.value = true
    user.value = null
    
    // Simular delay de API
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    const foundUser = mockUsers.find(u => 
      u.name.toLowerCase().includes(newQuery.toLowerCase())
    )
    
    user.value = foundUser || null
    loading.value = false
    lastSearch.value = new Date().toLocaleTimeString()
  } else {
    user.value = null
    lastSearch.value = ''
  }
})

useHead({
  title: 'Lección 9: Watchers',
  meta: [
    { name: 'description', content: 'Aprende sobre watchers en Vue.js' }
  ]
})
</script>

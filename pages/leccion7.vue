<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 7: Listas</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">v-for y Renderizado de Listas</h5>
          </div>
          <div class="card-body">
            <p>La directiva <code>v-for</code> permite renderizar una lista de elementos basándose en un array:</p>
            <ul>
              <li><strong>v-for="item in items"</strong> - Iteración básica</li>
              <li><strong>v-for="(item, index) in items"</strong> - Con índice</li>
              <li><strong>:key</strong> - Clave única para optimización</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="mb-3">
              <div class="input-group">
                <input 
                  v-model="newItem" 
                  @keyup.enter="addItem"
                  type="text" 
                  class="form-control" 
                  placeholder="Agregar nueva tarea..."
                >
                <button @click="addItem" class="btn btn-primary">Agregar</button>
              </div>
            </div>
            
            <ul class="list-group">
              <li 
                v-for="(item, index) in items" 
                :key="index"
                class="list-group-item d-flex justify-content-between align-items-center"
              >
                <span :class="{ 'text-decoration-line-through': item.completed }">
                  {{ item.text }}
                </span>
                <div>
                  <button 
                    @click="toggleItem(index)"
                    :class="item.completed ? 'btn btn-success btn-sm' : 'btn btn-outline-success btn-sm'"
                  >
                    {{ item.completed ? '✓' : '○' }}
                  </button>
                  <button @click="removeItem(index)" class="btn btn-danger btn-sm ms-2">×</button>
                </div>
              </li>
            </ul>
            
            <div v-if="items.length === 0" class="text-center text-muted mt-3">
              No hay tareas. ¡Agrega una!
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion6" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion8" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const newItem = ref('')
const items = reactive([
  { text: 'Aprender Vue.js', completed: true },
  { text: 'Practicar con ejemplos', completed: false },
  { text: 'Crear una aplicación', completed: false }
])

const addItem = () => {
  if (newItem.value.trim()) {
    items.push({ text: newItem.value.trim(), completed: false })
    newItem.value = ''
  }
}

const toggleItem = (index) => {
  items[index].completed = !items[index].completed
}

const removeItem = (index) => {
  items.splice(index, 1)
}

useHead({
  title: 'Lección 7: Listas',
  meta: [
    { name: 'description', content: 'Aprende sobre v-for y renderizado de listas en Vue.js' }
  ]
})
</script>

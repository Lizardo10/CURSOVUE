<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 4: Eventos</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Manejo de Eventos</h5>
          </div>
          <div class="card-body">
            <p>Vue.js proporciona el atributo <code>v-on</code> (o <code>@</code>) para escuchar eventos del DOM:</p>
            <ul>
              <li><strong>@click</strong> - Eventos de clic</li>
              <li><strong>@input</strong> - Eventos de entrada</li>
              <li><strong>@submit</strong> - Eventos de envío de formularios</li>
              <li><strong>@keyup</strong> - Eventos de teclado</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="mb-3">
              <label class="form-label">Escribe algo:</label>
              <input 
                v-model="message" 
                @input="updateCounter"
                class="form-control" 
                placeholder="Escribe aquí..."
              >
            </div>
            <div class="alert alert-info">
              <strong>Mensaje:</strong> {{ message }}
            </div>
            <div class="alert alert-warning">
              <strong>Caracteres:</strong> {{ characterCount }}
            </div>
            <div class="text-center">
              <button @click="clearMessage" class="btn btn-danger">Limpiar</button>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion3" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion5" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const message = ref('')
const characterCount = ref(0)

const updateCounter = () => {
  characterCount.value = message.value.length
}

const clearMessage = () => {
  message.value = ''
  characterCount.value = 0
}

useHead({
  title: 'Lección 4: Eventos',
  meta: [
    { name: 'description', content: 'Aprende sobre el manejo de eventos en Vue.js' }
  ]
})
</script>

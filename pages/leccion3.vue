<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 3: Atributos Dinámicos</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">v-bind y Atributos Dinámicos</h5>
          </div>
          <div class="card-body">
            <p>El atributo <code>v-bind</code> permite vincular dinámicamente atributos HTML con datos de Vue:</p>
            <ul>
              <li><strong>v-bind:id</strong> o <strong>:id</strong> - Para IDs dinámicos</li>
              <li><strong>v-bind:class</strong> o <strong>:class</strong> - Para clases CSS</li>
              <li><strong>v-bind:style</strong> o <strong>:style</strong> - Para estilos inline</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="mb-3">
              <label class="form-label">Color de fondo:</label>
              <select v-model="backgroundColor" class="form-select">
                <option value="lightblue">Azul Claro</option>
                <option value="lightgreen">Verde Claro</option>
                <option value="lightcoral">Coral Claro</option>
                <option value="lightyellow">Amarillo Claro</option>
              </select>
            </div>
            <div 
              :style="{ backgroundColor: backgroundColor }" 
              class="p-4 border rounded text-center"
            >
              <h5>Este div cambia de color dinámicamente</h5>
              <p>Color actual: {{ backgroundColor }}</p>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion2" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion4" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const backgroundColor = ref('lightblue')

useHead({
  title: 'Lección 3: Atributos Dinámicos',
  meta: [
    { name: 'description', content: 'Aprende sobre v-bind y atributos dinámicos en Vue.js' }
  ]
})
</script>

<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 1: Introducción a Vue.js</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">¿Qué es Vue.js?</h5>
          </div>
          <div class="card-body">
            <p>Vue.js es un framework progresivo de JavaScript para construir interfaces de usuario. Fue creado por Evan You y se caracteriza por:</p>
            <ul>
              <li><strong>Progresivo:</strong> Puedes adoptarlo gradualmente</li>
              <li><strong>Reactivo:</strong> Sistema de reactividad automática</li>
              <li><strong>Componentes:</strong> Arquitectura basada en componentes</li>
              <li><strong>Virtual DOM:</strong> Rendimiento optimizado</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Ejemplo Básico</h5>
          </div>
          <div class="card-body">
            <pre><code>&lt;div id="app"&gt;
  {{ message }}
&lt;/div&gt;

&lt;script&gt;
const { createApp } = Vue

createApp({
  data() {
    return {
      message: '¡Hola Vue!'
    }
  }
}).mount('#app')
&lt;/script&gt;</code></pre>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div id="demo1" class="p-3 border rounded">
              <h6>{{ message }}</h6>
              <button @click="changeMessage" class="btn btn-primary">Cambiar Mensaje</button>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/" class="btn btn-secondary">← Volver al Inicio</NuxtLink>
          <NuxtLink to="/leccion2" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const message = ref('¡Hola Vue!')

const changeMessage = () => {
  message.value = message.value === '¡Hola Vue!' ? '¡Vue es genial!' : '¡Hola Vue!'
}

useHead({
  title: 'Lección 1: Introducción a Vue.js',
  meta: [
    { name: 'description', content: 'Aprende los conceptos básicos de Vue.js' }
  ]
})
</script>

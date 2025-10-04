<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 14: Provide/Inject</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Provide/Inject</h5>
          </div>
          <div class="card-body">
            <p>Provide/Inject permite pasar datos desde un componente ancestro a sus descendientes sin usar props:</p>
            <ul>
              <li><strong>provide()</strong> - Proporciona datos a componentes descendientes</li>
              <li><strong>inject()</strong> - Inyecta datos proporcionados por ancestros</li>
              <li><strong>Evita prop drilling</strong> - No necesitas pasar props por cada nivel</li>
              <li><strong>Reactividad</strong> - Los datos inyectados son reactivos</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="row">
              <div class="col-md-4">
                <h6>Configuración Global:</h6>
                <div class="mb-3">
                  <label class="form-label">Tema:</label>
                  <select v-model="theme" class="form-select">
                    <option value="light">Claro</option>
                    <option value="dark">Oscuro</option>
                    <option value="blue">Azul</option>
                  </select>
                </div>
                <div class="mb-3">
                  <label class="form-label">Idioma:</label>
                  <select v-model="language" class="form-select">
                    <option value="es">Español</option>
                    <option value="en">English</option>
                    <option value="fr">Français</option>
                  </select>
                </div>
                <div class="mb-3">
                  <label class="form-label">Usuario:</label>
                  <input v-model="user" type="text" class="form-control">
                </div>
              </div>
              <div class="col-md-8">
                <h6>Componentes Anidados:</h6>
                <ParentComponent />
              </div>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion13" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion15" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, provide } from 'vue'

const theme = ref('light')
const language = ref('es')
const user = ref('Usuario')

// Proporcionar datos a componentes descendientes
provide('theme', theme)
provide('language', language)
provide('user', user)

// Componente ParentComponent
const ParentComponent = {
  template: `
    <div class="card mb-3">
      <div class="card-body">
        <h6>Componente Padre</h6>
        <p class="mb-0">Este componente contiene componentes hijos que acceden a datos globales.</p>
        <ChildComponent />
      </div>
    </div>
  `
}

// Componente ChildComponent
const ChildComponent = {
  inject: ['theme', 'language', 'user'],
  template: `
    <div class="card mt-3">
      <div class="card-body">
        <h6>Componente Hijo</h6>
        <div class="row">
          <div class="col-sm-4">
            <strong>Tema:</strong> {{ theme }}
          </div>
          <div class="col-sm-4">
            <strong>Idioma:</strong> {{ language }}
          </div>
          <div class="col-sm-4">
            <strong>Usuario:</strong> {{ user }}
          </div>
        </div>
        <GrandChildComponent />
      </div>
    </div>
  `
}

// Componente GrandChildComponent
const GrandChildComponent = {
  inject: ['theme', 'language', 'user'],
  template: `
    <div class="card mt-3">
      <div class="card-body">
        <h6>Componente Nieto</h6>
        <p class="mb-0">Este componente también puede acceder a los datos globales sin recibirlos como props.</p>
        <div class="mt-2">
          <span :class="'badge bg-' + (theme === 'dark' ? 'dark' : 'primary')">
            {{ theme }} theme
          </span>
          <span class="badge bg-secondary ms-2">
            {{ language.toUpperCase() }}
          </span>
          <span class="badge bg-info ms-2">
            {{ user }}
          </span>
        </div>
      </div>
    </div>
  `
}

useHead({
  title: 'Lección 14: Provide/Inject',
  meta: [
    { name: 'description', content: 'Aprende sobre provide/inject en Vue.js' }
  ]
})
</script>

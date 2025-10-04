<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 13: Slots</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Slots en Componentes</h5>
          </div>
          <div class="card-body">
            <p>Los slots permiten insertar contenido dinámico en componentes:</p>
            <ul>
              <li><strong>Slot por defecto</strong> - Contenido básico</li>
              <li><strong>Slots con nombre</strong> - Múltiples áreas de contenido</li>
              <li><strong>Slots con scope</strong> - Acceso a datos del componente hijo</li>
              <li><strong>Fallback</strong> - Contenido por defecto si no se proporciona</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="row">
              <div class="col-md-6">
                <h6>Configuración:</h6>
                <div class="mb-3">
                  <label class="form-label">Título:</label>
                  <input v-model="cardTitle" type="text" class="form-control">
                </div>
                <div class="mb-3">
                  <label class="form-label">Contenido:</label>
                  <textarea v-model="cardContent" class="form-control" rows="3"></textarea>
                </div>
                <div class="mb-3">
                  <label class="form-label">Pie de página:</label>
                  <input v-model="cardFooter" type="text" class="form-control">
                </div>
              </div>
              <div class="col-md-6">
                <h6>Resultado:</h6>
                <CardWithSlots>
                  <template #header>
                    <h5 class="card-title">{{ cardTitle }}</h5>
                  </template>
                  
                  <template #default>
                    <p class="card-text">{{ cardContent }}</p>
                  </template>
                  
                  <template #footer>
                    <small class="text-muted">{{ cardFooter }}</small>
                  </template>
                </CardWithSlots>
              </div>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion12" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion14" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const cardTitle = ref('Mi Tarjeta')
const cardContent = ref('Este es el contenido principal de la tarjeta.')
const cardFooter = ref('Pie de página de la tarjeta')

// Componente CardWithSlots
const CardWithSlots = {
  template: `
    <div class="card">
      <div class="card-header">
        <slot name="header">
          <h5 class="card-title mb-0">Título por defecto</h5>
        </slot>
      </div>
      <div class="card-body">
        <slot>
          <p class="card-text">Contenido por defecto</p>
        </slot>
      </div>
      <div class="card-footer">
        <slot name="footer">
          <small class="text-muted">Pie por defecto</small>
        </slot>
      </div>
    </div>
  `
}

useHead({
  title: 'Lección 13: Slots',
  meta: [
    { name: 'description', content: 'Aprende sobre slots en componentes de Vue.js' }
  ]
})
</script>

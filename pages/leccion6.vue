<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 6: Condicionales</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">v-if, v-else-if, v-else</h5>
          </div>
          <div class="card-body">
            <p>Las directivas condicionales permiten renderizar elementos basándose en condiciones:</p>
            <ul>
              <li><strong>v-if</strong> - Renderiza solo si la condición es verdadera</li>
              <li><strong>v-else-if</strong> - Condición alternativa</li>
              <li><strong>v-else</strong> - Renderiza si ninguna condición anterior es verdadera</li>
              <li><strong>v-show</strong> - Alternativa a v-if que usa CSS display</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="mb-3">
              <label class="form-label">Selecciona una opción:</label>
              <select v-model="selectedOption" class="form-select">
                <option value="">Selecciona...</option>
                <option value="success">Éxito</option>
                <option value="warning">Advertencia</option>
                <option value="danger">Error</option>
                <option value="info">Información</option>
              </select>
            </div>
            
            <div v-if="selectedOption === 'success'" class="alert alert-success">
              <strong>¡Éxito!</strong> Todo está funcionando correctamente.
            </div>
            <div v-else-if="selectedOption === 'warning'" class="alert alert-warning">
              <strong>Advertencia!</strong> Ten cuidado con esta acción.
            </div>
            <div v-else-if="selectedOption === 'danger'" class="alert alert-danger">
              <strong>Error!</strong> Algo salió mal.
            </div>
            <div v-else-if="selectedOption === 'info'" class="alert alert-info">
              <strong>Información:</strong> Aquí tienes algunos datos útiles.
            </div>
            <div v-else class="alert alert-secondary">
              Selecciona una opción para ver el mensaje correspondiente.
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion5" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion7" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const selectedOption = ref('')

useHead({
  title: 'Lección 6: Condicionales',
  meta: [
    { name: 'description', content: 'Aprende sobre directivas condicionales en Vue.js' }
  ]
})
</script>

<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 10: Componentes</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Componentes en Vue.js</h5>
          </div>
          <div class="card-body">
            <p>Los componentes son bloques reutilizables de código que encapsulan HTML, CSS y JavaScript:</p>
            <ul>
              <li><strong>Reutilización</strong> - Un componente puede usarse múltiples veces</li>
              <li><strong>Props</strong> - Datos que se pasan al componente</li>
              <li><strong>Emits</strong> - Eventos que el componente puede emitir</li>
              <li><strong>Slots</strong> - Contenido que se puede insertar en el componente</li>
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
                  <label class="form-label">Color:</label>
                  <select v-model="cardColor" class="form-select">
                    <option value="primary">Azul</option>
                    <option value="success">Verde</option>
                    <option value="warning">Amarillo</option>
                    <option value="danger">Rojo</option>
                    <option value="info">Cian</option>
                  </select>
                </div>
              </div>
              <div class="col-md-6">
                <h6>Resultado:</h6>
                <CardComponent 
                  :title="cardTitle"
                  :content="cardContent"
                  :color="cardColor"
                  @card-clicked="handleCardClick"
                />
              </div>
            </div>
            
            <div v-if="clickedCard" class="alert alert-success mt-3">
              ¡Se hizo clic en la tarjeta: "{{ clickedCard }}"!
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion9" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion11" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const cardTitle = ref('Mi Tarjeta')
const cardContent = ref('Este es el contenido de la tarjeta.')
const cardColor = ref('primary')
const clickedCard = ref('')

const handleCardClick = (title) => {
  clickedCard.value = title
}

// Componente simple definido inline
const CardComponent = {
  props: ['title', 'content', 'color'],
  emits: ['card-clicked'],
  template: `
    <div 
      :class="'card border-' + color" 
      @click="$emit('card-clicked', title)"
      style="cursor: pointer;"
    >
      <div :class="'card-header bg-' + color + ' text-white'">
        <h6 class="mb-0">{{ title }}</h6>
      </div>
      <div class="card-body">
        <p class="card-text">{{ content }}</p>
      </div>
    </div>
  `
}

useHead({
  title: 'Lección 10: Componentes',
  meta: [
    { name: 'description', content: 'Aprende sobre componentes en Vue.js' }
  ]
})
</script>

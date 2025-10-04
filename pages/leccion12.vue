<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 12: Emits</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Emits en Componentes</h5>
          </div>
          <div class="card-body">
            <p>Los emits permiten que un componente hijo comunique eventos al componente padre:</p>
            <ul>
              <li><strong>$emit()</strong> - Método para emitir eventos</li>
              <li><strong>Declaración</strong> - Se declaran los eventos que puede emitir</li>
              <li><strong>Datos</strong> - Se pueden pasar datos con el evento</li>
              <li><strong>Escucha</strong> - El padre escucha con @evento</li>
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
                <h6>Contador Hijo:</h6>
                <CounterComponent 
                  :initial-value="counterValue"
                  @increment="handleIncrement"
                  @decrement="handleDecrement"
                  @reset="handleReset"
                />
              </div>
              <div class="col-md-6">
                <h6>Log de Eventos:</h6>
                <div class="alert alert-info">
                  <strong>Valor actual:</strong> {{ counterValue }}
                </div>
                <div class="alert alert-secondary">
                  <strong>Total de eventos:</strong> {{ eventCount }}
                </div>
                <div class="alert alert-warning">
                  <strong>Último evento:</strong> {{ lastEvent }}
                </div>
                <button @click="clearLog" class="btn btn-outline-danger btn-sm">Limpiar Log</button>
              </div>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion11" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion13" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const counterValue = ref(0)
const eventCount = ref(0)
const lastEvent = ref('Ninguno')

const handleIncrement = () => {
  counterValue.value++
  eventCount.value++
  lastEvent.value = 'Incremento'
}

const handleDecrement = () => {
  counterValue.value--
  eventCount.value++
  lastEvent.value = 'Decremento'
}

const handleReset = () => {
  counterValue.value = 0
  eventCount.value++
  lastEvent.value = 'Reset'
}

const clearLog = () => {
  eventCount.value = 0
  lastEvent.value = 'Ninguno'
}

// Componente CounterComponent
const CounterComponent = {
  props: {
    initialValue: {
      type: Number,
      default: 0
    }
  },
  emits: ['increment', 'decrement', 'reset'],
  data() {
    return {
      count: this.initialValue
    }
  },
  methods: {
    increment() {
      this.count++
      this.$emit('increment')
    },
    decrement() {
      this.count--
      this.$emit('decrement')
    },
    reset() {
      this.count = this.initialValue
      this.$emit('reset')
    }
  },
  template: `
    <div class="card">
      <div class="card-body text-center">
        <h4 class="mb-3">{{ count }}</h4>
        <div class="btn-group" role="group">
          <button @click="decrement" class="btn btn-danger">-</button>
          <button @click="reset" class="btn btn-warning">Reset</button>
          <button @click="increment" class="btn btn-success">+</button>
        </div>
      </div>
    </div>
  `
}

useHead({
  title: 'Lección 12: Emits',
  meta: [
    { name: 'description', content: 'Aprende sobre emits en componentes de Vue.js' }
  ]
})
</script>

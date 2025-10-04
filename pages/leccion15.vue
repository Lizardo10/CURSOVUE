<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 15: Composición API</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Composición API</h5>
          </div>
          <div class="card-body">
            <p>La Composición API es una nueva forma de escribir componentes en Vue 3:</p>
            <ul>
              <li><strong>setup()</strong> - Función que se ejecuta antes de crear el componente</li>
              <li><strong>Mejor organización</strong> - Lógica agrupada por funcionalidad</li>
              <li><strong>Reutilización</strong> - Composables para compartir lógica</li>
              <li><strong>TypeScript</strong> - Mejor soporte para TypeScript</li>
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
                <h6>Contador con Composición API:</h6>
                <div class="card">
                  <div class="card-body text-center">
                    <h4 class="mb-3">{{ count }}</h4>
                    <div class="btn-group" role="group">
                      <button @click="decrement" class="btn btn-danger">-</button>
                      <button @click="reset" class="btn btn-warning">Reset</button>
                      <button @click="increment" class="btn btn-success">+</button>
                    </div>
                    <div class="mt-3">
                      <small class="text-muted">
                        Doble: {{ doubleCount }} | 
                        Cuadrado: {{ squaredCount }}
                      </small>
                    </div>
                  </div>
                </div>
              </div>
              <div class="col-md-6">
                <h6>Timer con Composición API:</h6>
                <div class="card">
                  <div class="card-body text-center">
                    <h4 class="mb-3">{{ formattedTime }}</h4>
                    <div class="btn-group" role="group">
                      <button @click="startTimer" :disabled="isRunning" class="btn btn-success">
                        Iniciar
                      </button>
                      <button @click="pauseTimer" :disabled="!isRunning" class="btn btn-warning">
                        Pausar
                      </button>
                      <button @click="stopTimer" class="btn btn-danger">
                        Detener
                      </button>
                    </div>
                    <div class="mt-3">
                      <small class="text-muted">
                        Estado: {{ isRunning ? 'Ejecutándose' : 'Detenido' }}
                      </small>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">¡Felicidades!</h5>
          </div>
          <div class="card-body text-center">
            <h5 class="text-success">🎉 Has completado el curso de Vue.js</h5>
            <p class="lead">Ahora tienes los conocimientos fundamentales para crear aplicaciones con Vue.js.</p>
            <div class="mt-4">
              <NuxtLink to="/" class="btn btn-primary btn-lg me-3">
                Volver al Inicio
              </NuxtLink>
              <a href="https://vuejs.org/guide/" target="_blank" class="btn btn-outline-primary btn-lg">
                Documentación Oficial
              </a>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion14" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/" class="btn btn-success">🏠 Volver al Inicio</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// Composable para contador
const useCounter = (initialValue = 0) => {
  const count = ref(initialValue)
  
  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = initialValue
  
  const doubleCount = computed(() => count.value * 2)
  const squaredCount = computed(() => count.value * count.value)
  
  return {
    count,
    increment,
    decrement,
    reset,
    doubleCount,
    squaredCount
  }
}

// Composable para timer
const useTimer = () => {
  const seconds = ref(0)
  const isRunning = ref(false)
  let interval = null
  
  const formattedTime = computed(() => {
    const mins = Math.floor(seconds.value / 60)
    const secs = seconds.value % 60
    return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
  })
  
  const startTimer = () => {
    if (!isRunning.value) {
      isRunning.value = true
      interval = setInterval(() => {
        seconds.value++
      }, 1000)
    }
  }
  
  const pauseTimer = () => {
    isRunning.value = false
    if (interval) {
      clearInterval(interval)
      interval = null
    }
  }
  
  const stopTimer = () => {
    pauseTimer()
    seconds.value = 0
  }
  
  onUnmounted(() => {
    if (interval) {
      clearInterval(interval)
    }
  })
  
  return {
    seconds,
    isRunning,
    formattedTime,
    startTimer,
    pauseTimer,
    stopTimer
  }
}

// Usar los composables
const { count, increment, decrement, reset, doubleCount, squaredCount } = useCounter(0)
const { isRunning, formattedTime, startTimer, pauseTimer, stopTimer } = useTimer()

useHead({
  title: 'Lección 15: Composición API',
  meta: [
    { name: 'description', content: 'Aprende sobre la Composición API en Vue.js' }
  ]
})
</script>

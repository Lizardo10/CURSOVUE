<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 2: Declaración de Reactividad</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Sistema de Reactividad</h5>
          </div>
          <div class="card-body">
            <p>Vue.js utiliza un sistema de reactividad que automáticamente actualiza la interfaz cuando los datos cambian. Esto se logra mediante:</p>
            <ul>
              <li><strong>ref():</strong> Para valores primitivos</li>
              <li><strong>reactive():</strong> Para objetos</li>
              <li><strong>computed():</strong> Para propiedades calculadas</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Ejemplo con ref()</h5>
          </div>
          <div class="card-body">
            <pre><code>&lt;script setup&gt;
import { ref } from 'vue'

const count = ref(0)
const increment = () =&gt; {
  count.value++
}
&lt;/script&gt;

&lt;template&gt;
  &lt;button @click="increment"&gt;
    Count is: {{ count }}
  &lt;/button&gt;
&lt;/template&gt;</code></pre>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <div class="p-3 border rounded text-center">
              <h4>Contador: {{ count }}</h4>
              <div class="btn-group" role="group">
                <button @click="decrement" class="btn btn-danger">-</button>
                <button @click="reset" class="btn btn-warning">Reset</button>
                <button @click="increment" class="btn btn-success">+</button>
              </div>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion1" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion3" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

const increment = () => {
  count.value++
}

const decrement = () => {
  count.value--
}

const reset = () => {
  count.value = 0
}

useHead({
  title: 'Lección 2: Declaración de Reactividad',
  meta: [
    { name: 'description', content: 'Aprende sobre el sistema de reactividad de Vue.js' }
  ]
})
</script>

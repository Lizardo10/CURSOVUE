<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 5: Formularios</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">v-model y Formularios</h5>
          </div>
          <div class="card-body">
            <p>La directiva <code>v-model</code> crea una vinculación bidireccional entre elementos de formulario y datos:</p>
            <ul>
              <li><strong>input</strong> - Campos de texto</li>
              <li><strong>textarea</strong> - Áreas de texto</li>
              <li><strong>select</strong> - Listas desplegables</li>
              <li><strong>checkbox</strong> - Casillas de verificación</li>
              <li><strong>radio</strong> - Botones de opción</li>
            </ul>
          </div>
        </div>

        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Demo Interactivo</h5>
          </div>
          <div class="card-body">
            <form @submit.prevent="submitForm">
              <div class="mb-3">
                <label class="form-label">Nombre:</label>
                <input v-model="form.name" type="text" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">Email:</label>
                <input v-model="form.email" type="email" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">Mensaje:</label>
                <textarea v-model="form.message" class="form-control" rows="3"></textarea>
              </div>
              <div class="mb-3">
                <div class="form-check">
                  <input v-model="form.newsletter" type="checkbox" class="form-check-input" id="newsletter">
                  <label class="form-check-label" for="newsletter">
                    Suscribirse al boletín
                  </label>
                </div>
              </div>
              <button type="submit" class="btn btn-primary">Enviar</button>
            </form>
            
            <div v-if="submitted" class="alert alert-success mt-3">
              <h6>Datos enviados:</h6>
              <pre>{{ JSON.stringify(form, null, 2) }}</pre>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion4" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion6" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const submitted = ref(false)
const form = reactive({
  name: '',
  email: '',
  message: '',
  newsletter: false
})

const submitForm = () => {
  submitted.value = true
}

useHead({
  title: 'Lección 5: Formularios',
  meta: [
    { name: 'description', content: 'Aprende sobre formularios y v-model en Vue.js' }
  ]
})
</script>

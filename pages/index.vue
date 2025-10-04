<template>
  <div class="container mt-5">
    <div class="row">
      <div class="col-12">
        <h1 class="display-4 text-center mb-4">Curso de Vue.js</h1>
        <p class="lead text-center mb-5">
          Bienvenido al curso completo de Vue.js. Aprende los conceptos fundamentales paso a paso.
        </p>
        
        <div class="row">
          <div class="col-md-8 mx-auto">
            <div class="card">
              <div class="card-body">
                <h5 class="card-title">¿Qué es Vue.js?</h5>
                <p class="card-text">
                  Vue.js es un framework progresivo de JavaScript para construir interfaces de usuario. 
                  Es fácil de aprender y muy potente para crear aplicaciones web modernas.
                </p>
                <p class="card-text">
                  Este curso te llevará desde los conceptos básicos hasta técnicas avanzadas, 
                  con ejemplos prácticos en cada lección.
                </p>
                <div class="text-center mt-4">
                  <NuxtLink to="/leccion1" class="btn btn-primary btn-lg">
                    Comenzar Curso
                  </NuxtLink>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Meta tags para SEO
useHead({
  title: 'Curso de Vue.js - Inicio',
  meta: [
    { name: 'description', content: 'Curso completo de Vue.js desde cero hasta avanzado' }
  ]
})
</script>

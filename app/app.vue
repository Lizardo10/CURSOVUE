<template>
  <div>
    <!-- Navbar con Bootstrap -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
      <div class="container">
        <NuxtLink to="/" class="navbar-brand">
          <strong>Vue.js Tutorial</strong>
        </NuxtLink>
        
        <button 
          class="navbar-toggler" 
          type="button" 
          data-bs-toggle="collapse" 
          data-bs-target="#navbarNav" 
          aria-controls="navbarNav" 
          aria-expanded="false" 
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav me-auto">
            <li class="nav-item">
              <NuxtLink to="/" class="nav-link">Inicio</NuxtLink>
            </li>
            <li class="nav-item dropdown">
              <a 
                class="nav-link dropdown-toggle" 
                href="#" 
                id="lessonsDropdown" 
                role="button" 
                data-bs-toggle="dropdown" 
                aria-expanded="false"
              >
                Lecciones
              </a>
              <ul class="dropdown-menu" aria-labelledby="lessonsDropdown">
                <li><NuxtLink to="/leccion1" class="dropdown-item">Lección 1: Introducción a Vue.js</NuxtLink></li>
                <li><NuxtLink to="/leccion2" class="dropdown-item">Lección 2: Declaración de Reactividad</NuxtLink></li>
                <li><NuxtLink to="/leccion3" class="dropdown-item">Lección 3: Atributos Dinámicos</NuxtLink></li>
                <li><NuxtLink to="/leccion4" class="dropdown-item">Lección 4: Eventos</NuxtLink></li>
                <li><NuxtLink to="/leccion5" class="dropdown-item">Lección 5: Formularios</NuxtLink></li>
                <li><NuxtLink to="/leccion6" class="dropdown-item">Lección 6: Condicionales</NuxtLink></li>
                <li><NuxtLink to="/leccion7" class="dropdown-item">Lección 7: Listas</NuxtLink></li>
                <li><NuxtLink to="/leccion8" class="dropdown-item">Lección 8: Computed Properties</NuxtLink></li>
                <li><NuxtLink to="/leccion9" class="dropdown-item">Lección 9: Watchers</NuxtLink></li>
                <li><NuxtLink to="/leccion10" class="dropdown-item">Lección 10: Componentes</NuxtLink></li>
                <li><NuxtLink to="/leccion11" class="dropdown-item">Lección 11: Props</NuxtLink></li>
                <li><NuxtLink to="/leccion12" class="dropdown-item">Lección 12: Emits</NuxtLink></li>
                <li><NuxtLink to="/leccion13" class="dropdown-item">Lección 13: Slots</NuxtLink></li>
                <li><NuxtLink to="/leccion14" class="dropdown-item">Lección 14: Provide/Inject</NuxtLink></li>
                <li><NuxtLink to="/leccion15" class="dropdown-item">Lección 15: Composición API</NuxtLink></li>
              </ul>
            </li>
          </ul>
          <ul class="navbar-nav">
            <li class="nav-item">
              <a 
                href="https://vuejs.org/tutorial/" 
                target="_blank" 
                class="nav-link"
                rel="noopener noreferrer"
              >
                Tutorial Oficial
              </a>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- Contenido principal -->
    <main>
      <NuxtPage />
    </main>

    <!-- Footer -->
    <footer class="bg-dark text-light py-4 mt-5">
      <div class="container">
        <div class="row">
          <div class="col-md-6">
            <h6>Curso de Vue.js</h6>
            <p class="mb-0">Aprende Vue.js desde cero hasta avanzado con ejemplos interactivos.</p>
          </div>
          <div class="col-md-6 text-md-end">
            <h6>Enlaces Útiles</h6>
            <div>
              <a href="https://vuejs.org/" target="_blank" class="text-light me-3" rel="noopener noreferrer">Vue.js</a>
              <a href="https://nuxt.com/" target="_blank" class="text-light me-3" rel="noopener noreferrer">Nuxt.js</a>
              <a href="https://getbootstrap.com/" target="_blank" class="text-light" rel="noopener noreferrer">Bootstrap</a>
            </div>
          </div>
        </div>
        <hr class="my-3">
        <div class="text-center">
          <small>&copy; 2024 Curso de Vue.js. Todos los derechos reservados.</small>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
// Meta tags globales
useHead({
  titleTemplate: '%s - Curso de Vue.js',
  meta: [
    { name: 'description', content: 'Curso completo de Vue.js con ejemplos interactivos' },
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ]
})
</script>

<style>
/* Estilos personalizados */
.navbar-brand {
  font-size: 1.5rem;
}

.dropdown-menu {
  max-height: 400px;
  overflow-y: auto;
}

main {
  min-height: calc(100vh - 200px);
}

footer {
  margin-top: auto;
}

/* Mejoras para el contenido */
.container {
  max-width: 1200px;
}

/* Estilos para código */
pre {
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 0.375rem;
  padding: 1rem;
  overflow-x: auto;
}

code {
  background-color: #f8f9fa;
  padding: 0.2rem 0.4rem;
  border-radius: 0.25rem;
  font-size: 0.875em;
}
</style>

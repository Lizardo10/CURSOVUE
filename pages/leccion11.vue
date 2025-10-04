<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 11: Props</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Props en Componentes</h5>
          </div>
          <div class="card-body">
            <p>Las props son propiedades que se pasan desde un componente padre a un componente hijo:</p>
            <ul>
              <li><strong>Declaración</strong> - Se definen en el componente hijo</li>
              <li><strong>Tipos</strong> - Pueden tener tipos específicos</li>
              <li><strong>Validación</strong> - Se pueden validar los valores</li>
              <li><strong>Valores por defecto</strong> - Se pueden establecer valores predeterminados</li>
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
                <h6>Configuración:</h6>
                <div class="mb-3">
                  <label class="form-label">Nombre:</label>
                  <input v-model="userName" type="text" class="form-control">
                </div>
                <div class="mb-3">
                  <label class="form-label">Edad:</label>
                  <input v-model.number="userAge" type="number" class="form-control">
                </div>
                <div class="mb-3">
                  <label class="form-label">Email:</label>
                  <input v-model="userEmail" type="email" class="form-control">
                </div>
                <div class="mb-3">
                  <label class="form-label">Rol:</label>
                  <select v-model="userRole" class="form-select">
                    <option value="user">Usuario</option>
                    <option value="admin">Administrador</option>
                    <option value="moderator">Moderador</option>
                  </select>
                </div>
                <div class="form-check">
                  <input v-model="userActive" type="checkbox" class="form-check-input" id="active">
                  <label class="form-check-label" for="active">
                    Usuario activo
                  </label>
                </div>
              </div>
              <div class="col-md-8">
                <h6>Perfil de Usuario:</h6>
                <UserProfile 
                  :name="userName"
                  :age="userAge"
                  :email="userEmail"
                  :role="userRole"
                  :active="userActive"
                />
              </div>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion10" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion12" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const userName = ref('Juan Pérez')
const userAge = ref(25)
const userEmail = ref('juan@email.com')
const userRole = ref('user')
const userActive = ref(true)

// Componente UserProfile con props
const UserProfile = {
  props: {
    name: {
      type: String,
      required: true,
      default: 'Usuario Anónimo'
    },
    age: {
      type: Number,
      required: true,
      default: 0
    },
    email: {
      type: String,
      required: true,
      default: 'sin-email@ejemplo.com'
    },
    role: {
      type: String,
      required: true,
      default: 'user',
      validator: (value) => ['user', 'admin', 'moderator'].includes(value)
    },
    active: {
      type: Boolean,
      default: true
    }
  },
  computed: {
    roleColor() {
      const colors = {
        user: 'secondary',
        admin: 'danger',
        moderator: 'warning'
      }
      return colors[this.role] || 'secondary'
    },
    roleText() {
      const texts = {
        user: 'Usuario',
        admin: 'Administrador',
        moderator: 'Moderador'
      }
      return texts[this.role] || 'Usuario'
    }
  },
  template: `
    <div class="card">
      <div class="card-body">
        <div class="d-flex justify-content-between align-items-start mb-3">
          <h5 class="card-title mb-0">{{ name }}</h5>
          <span :class="'badge bg-' + roleColor">{{ roleText }}</span>
        </div>
        <div class="row">
          <div class="col-sm-6">
            <p class="mb-2"><strong>Edad:</strong> {{ age }} años</p>
            <p class="mb-2"><strong>Email:</strong> {{ email }}</p>
          </div>
          <div class="col-sm-6">
            <p class="mb-2">
              <strong>Estado:</strong> 
              <span :class="active ? 'text-success' : 'text-danger'">
                {{ active ? 'Activo' : 'Inactivo' }}
              </span>
            </p>
            <p class="mb-0">
              <strong>Categoría:</strong> 
              {{ age >= 18 ? 'Adulto' : 'Menor de edad' }}
            </p>
          </div>
        </div>
      </div>
    </div>
  `
}

useHead({
  title: 'Lección 11: Props',
  meta: [
    { name: 'description', content: 'Aprende sobre props en componentes de Vue.js' }
  ]
})
</script>

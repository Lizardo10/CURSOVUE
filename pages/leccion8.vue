<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-12">
        <h1 class="display-5 mb-4">Lección 8: Computed Properties</h1>
        
        <div class="card mb-4">
          <div class="card-header">
            <h5 class="mb-0">Propiedades Computadas</h5>
          </div>
          <div class="card-body">
            <p>Las propiedades computadas son propiedades que se calculan automáticamente basándose en otros datos reactivos:</p>
            <ul>
              <li><strong>computed()</strong> - Función que retorna un valor calculado</li>
              <li><strong>Caché automático</strong> - Solo se recalcula cuando cambian las dependencias</li>
              <li><strong>Reactividad</strong> - Se actualiza automáticamente</li>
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
                <h6>Datos de Entrada:</h6>
                <div class="mb-3">
                  <label class="form-label">Precio:</label>
                  <input v-model.number="price" type="number" class="form-control" step="0.01">
                </div>
                <div class="mb-3">
                  <label class="form-label">Cantidad:</label>
                  <input v-model.number="quantity" type="number" class="form-control">
                </div>
                <div class="mb-3">
                  <label class="form-label">Descuento (%):</label>
                  <input v-model.number="discount" type="number" class="form-control" min="0" max="100">
                </div>
              </div>
              <div class="col-md-6">
                <h6>Cálculos Automáticos:</h6>
                <div class="alert alert-info">
                  <strong>Subtotal:</strong> ${{ subtotal.toFixed(2) }}
                </div>
                <div class="alert alert-warning">
                  <strong>Descuento:</strong> ${{ discountAmount.toFixed(2) }}
                </div>
                <div class="alert alert-success">
                  <strong>Total:</strong> ${{ total.toFixed(2) }}
                </div>
                <div class="alert alert-secondary">
                  <strong>Ahorro:</strong> {{ savingsPercentage.toFixed(1) }}%
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="d-flex justify-content-between mt-4">
          <NuxtLink to="/leccion7" class="btn btn-secondary">← Lección Anterior</NuxtLink>
          <NuxtLink to="/leccion9" class="btn btn-primary">Siguiente Lección →</NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const price = ref(10.00)
const quantity = ref(1)
const discount = ref(0)

const subtotal = computed(() => price.value * quantity.value)
const discountAmount = computed(() => subtotal.value * (discount.value / 100))
const total = computed(() => subtotal.value - discountAmount.value)
const savingsPercentage = computed(() => {
  if (subtotal.value === 0) return 0
  return (discountAmount.value / subtotal.value) * 100
})

useHead({
  title: 'Lección 8: Computed Properties',
  meta: [
    { name: 'description', content: 'Aprende sobre propiedades computadas en Vue.js' }
  ]
})
</script>

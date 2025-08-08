<template>
  <div class="min-h-screen bg-gray-100">
    <nav class="bg-white shadow-md p-5 flex justify-between items-center">
      <div class="flex items-center space-x-4">
      <button class="hover:text-blue-600"><i class="fas fa-bell text-2xl"></i></button>
      <div class="text-xl font-bold">StockIn</div>
    </div>
      <div class="flex space-x-8">
        <button class="hover:text-blue-600"><i class="fas fa-box-open text-2xl"></i></button>
        <button class="hover:text-blue-600"><i class="fas fa-shopping-bag text-2xl"></i></button>
        <button class="hover:text-blue-600"><i class="fas fa-chart-line text-2xl"></i></button>
        <button class="hover:text-blue-600"><i class="fa-solid fa-circle-user text-2xl"></i></button>
      </div>
    </nav>

    <main class="p-6">
      <h1 class="text-2xl font-semibold mb-4">Gestión de productos</h1>

      <form @submit.prevent="submitForm" class="grid grid-cols-1 md:grid-cols-2 gap-4 bg-white p-4 rounded shadow mb-8">
        <input v-model="form.title" type="text" placeholder="Título" class="border p-2 rounded" required />
        <input type="file" placeholder="imagen del producto" class="border p-2 rounded" required />
        <input v-model.number="form.price" type="number" placeholder="Precio" class="border p-2 rounded" required />
        <button type="submit" class="md:col-span-2 bg-blue-600 text-white py-2 rounded hover:bg-blue-700">
          {{ editingIndex === null ? 'Agregar producto' : 'Guardar cambios' }}
        </button>
      </form>

      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
        <ProductCard
          v-for="(product, index) in products"
          :key="index"
          v-bind="product"
          @edit="editProduct(index)"
        />
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ProductCard from './components/ProductCard.vue'


const form = ref({
  title: '',
  image: '',
  price: '',
})

const editingIndex = ref(null)

function submitForm() {
  if (editingIndex.value === null) {
    products.value.push({ ...form.value })
  } else {
    products.value[editingIndex.value] = { ...form.value }
    editingIndex.value = null
  }
  form.value = { title: '', image: '', price: '', rating: '' }
}

function editProduct(index) {
  form.value = { ...products.value[index] }
  editingIndex.value = index
}
</script>

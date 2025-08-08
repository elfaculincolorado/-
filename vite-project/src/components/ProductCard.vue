<template>
  <div class="bg-white shadow-md rounded-xl overflow-hidden w-full hover:scale-105 transition-transform">
    <img
      class="w-full h-48 object-cover"
      :src="image"
      :alt="title"
    />
    <div class="p-4">
      <h2 class="text-lg font-semibold line-clamp-2">{{ title }}</h2>
      <p class="text-green-600 text-xl font-bold mt-2">${{ price }}</p>

      <div class="flex items-center text-yellow-400 mt-1">
        <span v-for="n in 5" :key="n">
          <i :class="n <= rating ? 'fas fa-star' : 'far fa-star'"></i>
        </span>
      </div>

      <div class="flex space-x-2 mt-4">
        <button
          class="w-full bg-blue-600 text-white py-1 rounded-lg hover:bg-blue-700"
        >
          Agregar
        </button>
        <button
          @click="$emit('edit')"
          class="w-full bg-yellow-400 text-white py-1 rounded-lg hover:bg-yellow-500"
        >
          Editar
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  image: String,
  price: Number,
  rating: Number,
})
defineEmits(['edit'])
</script>

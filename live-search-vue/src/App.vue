<template>
  <div class="container">
    <h2>Live Product Search</h2>

    <input
      type="text"
      v-model="search"
      placeholder="Search product..."
    />

    <ul ref="listRef">
      <li v-for="product in filteredProducts" :key="product">
        {{ product }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed, onUpdated } from 'vue'

// search input
const search = ref('')

// product list
const products = ref([
  'Laptop',
  'Phone',
  'Tablet',
  'Headphones',
  'Keyboard',
  'Mouse',
  'Monitor'
])

// filtered products (live search)
const filteredProducts = computed(() => {
  return products.value.filter(product =>
    product.toLowerCase().includes(search.value.toLowerCase())
  )
})

// reference to the list
const listRef = ref(null)

// onUpdated lifecycle hook
onUpdated(() => {
  console.log('Filtered results:', filteredProducts.value)

  if (listRef.value) {
    console.log('Dropdown height:', listRef.value.offsetHeight + 'px')
  }
})
</script>

<style>
.container {
  width: 300px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
}

input {
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  background: #f2f2f2;
  margin: 4px 0;
  padding: 6px;
}
</style>


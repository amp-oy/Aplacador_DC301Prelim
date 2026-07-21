<script setup>
import { ref, computed } from "vue";


const title = "Product Inventory System";


const info = ref([
  "Product Name: Laptop",
  "Category: Electronics",
  "Price: $1200",
  "Product Code: PRD-1001",
]);


const count = ref(10);

const add = () => {
  if (count.value > 0) {
    count.value--;
  }
};

const subtract = () => {
  count.value++;
};


const sufficientStock = computed(() => count.value >= 5);


const image =
  "https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?w=600";


const materials = ref([
  "Steel",
  "Plastic",
  "Wood",
  "Glass",
  "Ceramic",
]);


const availability = computed(() => count.value > 0);
</script>

<template>
  <div class="container">
    <h1>{{ title }}</h1>
  </div>

  
  <div class="container">
    <h2>Product Information</h2>
    <ul>
      <li v-for="item in info" :key="item">
        {{ item }}
      </li>
    </ul>
  </div>

 
  <div class="container">
    <h2>Stock Quantity</h2>
    <p>Current Stock: <strong>{{ count }}</strong></p>

    <button @click="subtract">Add Stock</button>
    <button @click="add">Remove Stock</button>
  </div>

 
  <div class="container">
    <h2>Inventory Image</h2>
    <img :src="image" alt="Inventory Management" width="300" />
  </div>

  
  <div class="container">
    <h2>Product Materials</h2>
    <ul>
      <li v-for="material in materials" :key="material">
        {{ material }}
      </li>
    </ul>
  </div>

  
  <div class="container">
    <h2>Availability</h2>
    <p v-if="availability" class="green">In Stock</p>
    <p v-else class="red">Out of Stock</p>
  </div>

  
  <div class="container">
    <h2>Stock Status</h2>
    <p v-if="sufficientStock" class="green">
      
    </p>
    <p v-else class="red">
      
    </p>
  </div>
</template>


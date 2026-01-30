<template>
    <div>
      <h1 class="title">Gold Price Calculator</h1>
  
      <!-- Top Row -->
      <div class="card-grid">
        <PurityCalculator
          v-for="purity in topPurities"
          :key="purity"
          :purity="purity"
        />
      </div>
  
      <!-- Bottom Row -->
      <div class="card-grid">
        <PurityCalculator
          v-for="purity in bottomPurities"
          :key="purity"
          :purity="purity"
        />
      </div>
    </div>
  </template>
  
  <script setup>
  import PurityCalculator from '../components/PurityCalculator.vue'
  
  /* Purity grouping */
  const topPurities = ['24k', '22k', '21k']
  const bottomPurities = ['18k', '14k', '8k', '7k']
  </script>
  
  <style scoped>
  .title {
    margin-bottom: 25px;
    font-weight: 600;
  }
  
  .card-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-bottom: 30px;
  }
  
  @media (max-width: 900px) {
    .card-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }
  
  @media (max-width: 600px) {
    .card-grid {
      grid-template-columns: 1fr;
    }
  }
  </style>
  
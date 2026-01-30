<template>
    <div class="card">
      <h3>{{ purity }} Gold</h3>
  
      <input
        type="number"
        v-model.number="rate"
        placeholder="Gold rate per gram"
      />
  
      <input
        type="number"
        v-model.number="grams"
        placeholder="Weight (grams)"
      />
  
      <input
        type="number"
        v-model.number="makingCharge"
        placeholder="Making / Rating charge"
      />
  
      <div class="result">
        <p>
          Subtotal
          <span>{{ format(subtotal) }}</span>
        </p>
  
        <p>
          VAT (12%)
          <span>{{ format(vat) }}</span>
        </p>
  
        <h4>
          Total
          <span>{{ format(total) }}</span>
        </h4>
      </div>
  
      <button class="btn" @click="resetFields">
        Reset
      </button>
    </div>
  </template>
  
  <script setup>
  import { ref, computed } from 'vue'
  
  defineProps({
    purity: {
      type: String,
      required: true
    }
  })
  
  /* ------------------
     State
  ------------------ */
  const rate = ref(0)
  const grams = ref(0)
  const makingCharge = ref(0)
  
  /* ------------------
     Calculations
  ------------------ */
  const subtotal = computed(() => {
    return rate.value * grams.value + makingCharge.value
  })
  
  const vat = computed(() => {
    return subtotal.value * 0.12
  })
  
  const total = computed(() => {
    return subtotal.value + vat.value
  })
  
  /* ------------------
     Functions
  ------------------ */
  const resetFields = () => {
    rate.value = 0
    grams.value = 0
    makingCharge.value = 0
  }
  
  const format = (value) => {
    return Number(value).toFixed(2)
  }
  </script>
  
  <style scoped>
  .card {
    background: #fff;
    padding: 18px;
    border-radius: 12px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  }
  
  .card h3 {
    margin-bottom: 12px;
    color: #b8962e;
    font-weight: 600;
  }
  
  .card input {
    width: 100%;
    padding: 9px 11px;
    margin-bottom: 10px;
    border-radius: 6px;
    border: 1px solid #ddd;
  }
  
  .result {
    margin-top: 12px;
    border-top: 1px solid #eee;
    padding-top: 10px;
  }
  
  .result span {
    float: right;
  }
  
  .result h4 {
    margin-top: 10px;
  }
  
  .btn {
    width: 100%;
    margin-top: 12px;
    padding: 8px;
    border: none;
    border-radius: 6px;
    background: #b8962e;
    color: white;
    font-weight: 500;
    cursor: pointer;
  }
  
  .btn:hover {
    background: #a58425;
  }
  </style>
  
<script setup>
import FeatureCard from '@/components/FeatureCard.vue'
import { useCounterStore } from '@/stores/counter'
const counter = useCounterStore()
</script>

<template>
  <h1 class="text-4xl font-bold mb-6">Welcome to the Home</h1>
  <p class="text-lg mb-6">This is a responsive template app with dark/light theme support built with Tailwind CSS, Pinia store and Vue router.</p>
  
  <div class="mb-6">
    <button 
      @click="counter.increment()"
      class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 cursor-pointer"
    >
      Increment
    </button>
    <p class="mt-2">Count: {{ counter.count }}</p>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <FeatureCard 
        title="Feature One"
        content="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
      />
      <FeatureCard 
        title="Feature Two"
        content="Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
      />
      <FeatureCard 
        title="Feature Three"
        content="Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur."
      />
  </div>
</template>

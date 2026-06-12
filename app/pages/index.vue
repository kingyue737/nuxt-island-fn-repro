<script setup lang="ts">
const formatter = (value: number) => `Value: ${value}`
</script>

<template>
  <div>
    <h1>Island with function prop</h1>
    <!-- This breaks on Nuxt >= 4.4.6 with [400] Invalid island request hash -->
    <MyList :formatter="formatter" :items="[1, 2, 3]" />
  </div>
</template>

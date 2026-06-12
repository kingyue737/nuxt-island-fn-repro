<script setup lang="ts">
const props = defineProps<{
  formatter?: (value: number) => string
  items: number[]
}>()

function format(value: number) {
  return props.formatter ? props.formatter(value) : String(value)
}
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item">
      {{ format(item) }}
    </li>
  </ul>
</template>

<script setup lang="ts">
defineProps<{
  msg: string;
}>();
</script>

<template>
  <div class="greetings">
    <h1 class="green bg-gray-500">{{ msg }}</h1>
  </div>
</template>

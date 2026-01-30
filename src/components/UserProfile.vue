<script setup>
await new Promise((resolve) => setTimeout(resolve, 1000)); // simulate delay
const res = await fetch("https://jsonplaceholder.typicode.com/users/1");
const user = await res.json();
</script>

<template>
  <div>
    <h2>{{ user.name }}</h2>
    <p>{{ user.email }}</p>
  </div>
</template>

<script setup>
import { defineAsyncComponent } from "vue";

// App.vue được load
// setup() của App.vue chạy
// defineAsyncComponent chỉ đăng ký một async component
// Vue render template của App.vue
// Vue phát hiện <HeavyComponent />
// bắt đầu load file
// HeavyComponent setup() chạy
// HeavyComponent render & mount
const HeavyComponent = defineAsyncComponent(async () => {
  // return import("./components/HeavyComponent.vue");
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(import("./components/HeavyComponent.vue"));
    }, 2000);
  });
});
</script>

<template>
  <Suspense>
    <template #default>
      <HeavyComponent />
    </template>

    <template #fallback>
      <div class="loading">Loading component...</div>
    </template>
  </Suspense>
</template>

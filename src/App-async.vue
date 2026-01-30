<template>
  <Suspense>
    <template #default>
      <UserProfile />
    </template>

    <template #fallback>
      <div class="d-flex justify-content-center align-items-center bg-dark">
        <Loader />
      </div>
    </template>
  </Suspense>
</template>

<script setup>
import UserProfile from "./components/UserProfile.vue";
import Loader from "./components/Loader.vue";
</script>

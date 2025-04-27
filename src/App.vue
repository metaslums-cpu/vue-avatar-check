<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Check a profile picture</h1>
    <p>A single-purpose page: check a profile picture and see where it appears.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Respect people's privacy; use it to protect yourself.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>

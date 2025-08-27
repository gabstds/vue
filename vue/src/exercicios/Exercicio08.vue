<script setup>
let html= '<strong>Texto em negrito usando tag strong</strong>';
</script>

<template>
    <div v-html="html"></div>
    <div>{{ html }}</div>
</template>
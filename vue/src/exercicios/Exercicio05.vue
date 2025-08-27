<script setup>
let idade = 20
</script>

<template>
    <p>Sua idade é {{ idade }} anos </p>
<p v-if="idade >=0 && idade <= 12">Criança</p>
<p v-else-if="idade >=13 && idade <=17">Adolescente</p>
<p v-else-if="idade >=18 && idade <=59">Adulto</p>
<p v-else>Idoso</p>
</template>
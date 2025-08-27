<script setup>
let nomes = ['Guilherme', 'Janaina', 'Gabriella', 'João', 'Miguel', 'Pedro Henrique', 'Theo'];
</script>

<template>

<ul>
    <li v-for="(nome, index) in nomes"> {{ index + 1 }}. {{ nome }} </li>
</ul>

</template>

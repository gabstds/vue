<script setup>
let compras = ['Pão', 'Leite', 'Ovos', 'Frutas'];
</script>
""
<template>
    <ul>
        <li v-for="(compra, index) in compras"> {{ index + 1 }}. {{ compra }} </li>
    </ul>
</template>

<style scoped>
    ul {
        list-style-type: none;
        padding: 0;
    }

    li {
        background-color: #773333;
        margin: 10px 0;
        padding: 10px;
        border-radius: 8px;
    }
</style>



<script setup>
let produtos = ([
    { nome: 'Pão', preco: 5.00, categoria: 'Alimento' },
    { nome: 'Leite', preco: 4.59, categoria: 'Alimento' },
    { nome: 'Ovos', preco: 29.90, categoria: 'Alimento' },
    { nome: 'Frutas', preco: 15.30, categoria: 'Alimento'}
]);
</script>

<template>
        <div v-for="produto in produtos"> 
            <h3>{{ produto.nome}}</h3>
            <p>Preco: {{produto.preco}} </p>
            <p>Categoria: {{produto.categoria}} </p> 
        </div>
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


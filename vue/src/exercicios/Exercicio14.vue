<script setup>
    const props = defineProps({
        titulo: String,
        preco: String,
        imagem: String,
        inStock: Boolean, 
    });
</script>

<template>
  <div class="card" v-if="titulo">
    <h3>{{ titulo }}</h3>
    <p v-if="preco">Preço do Produto: R$ {{ preco }}</p>
    <img v-if="imagem" :src="imagem" alt="Imagem do Produto" class="produto-imagem"/>
    <div :class="inStock ? 'ativo' : 'inativo'">{{ inStock ? 'Em Estoque' : 'Fora de Estoque' }}</div>
  </div>
</template>

<style scoped>
.card{
    border: 1px solid #ccc;
    padding: 1rem;
    margin: 1rem;
}
.produto-imagem {
    max-width: 200px;
    height: auto;
    display: block;
    margin-top: 1rem;
}
.ativo{
    color: green;
}
.inativo{
    color: red;
}
</style>
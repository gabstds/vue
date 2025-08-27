<script setup>
    import {ref} from 'vue'
    let nome = ref('')
    let email = ref('')
    let idade = ref('')
    let bio = ref('')
</script>

<template>
    <div>
    <p>Nome: {{ nome }}</p>
    <label><input type="nome" v-model="nome"></label>
    <p>Email: {{ email }}</p>
    <label><input type="email" v-model="email"></label>
    <p>Idade: {{ idade }}</p>
    <label><input type="number" v-model="idade"></label>
    <p>Bio: {{ bio }}</p>
    <label><input type="bio" v-model="bio"></label>
    </div>
</template>
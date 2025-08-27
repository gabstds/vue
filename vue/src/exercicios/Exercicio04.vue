<script setup>
import { ref } from 'vue'

let UsuarioLogado = ref(false)

</script>

<template>
  <h1 v-if="UsuarioLogado">Bem-vindo!</h1>
  <p v-else>Faça Login</p>

  <button @click="UsuarioLogado = !UsuarioLogado">
   Fazer Login/ Sair
  </button>
</template>

<script setup>
import { reactive } from "vue"

let estado = reactive({
  ativo: false,
  inativo: true,
  carregando: false
})

function mudarEstado() {
  if (estado.inativo) {
    estado.inativo = false
    estado.carregando = true

    setTimeout(() => {
      estado.carregando = false
      estado.ativo = true
    }, 1500)
  } else if (estado.ativo) {
    estado.ativo = false
    estado.inativo = true
  }
}
</script>

<template>
 
    <p :class="{
      'ativo': estado.ativo,
      'inativo': estado.inativo,
      'carregando': estado.carregando
    }">
     
      <strong>
        {{ estado.ativo ? "Ativo" : estado.inativo ? "Inativo" : "Carregando..." }}
      </strong>
    </p>

    <button
      :disabled="estado.carregando"
      @click="mudarEstado"
      :class="{
        'btn': true,
        'ativo': estado.ativo,
        'inativo': estado.inativo,
        'carregando': estado.carregando
      }"
    >
      {{ estado.carregando ? "Carregando..." : "clique aqui!" }}
    </button>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  font-family: Arial, sans-serif;
}

.btn {
  padding: 15px 25px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.4s ease;
}

.ativo {
  color: rgb(0, 0, 0);
  background: #4caf50;
}

.inativo {
  color: rgb(0, 0, 0);
  background: #888;
}

.carregando {
  color: rgb(0, 0, 0);
  background: #ff4000;
  cursor: wait;
  animation: pulsar 2s infinite;
}

@keyframes pulsar {
  0% { opacity: 1; }
  50% { opacity: 0.5; }
  100% { opacity: 1; }
}

button:disabled {
  opacity: 0.7;
}
</style>

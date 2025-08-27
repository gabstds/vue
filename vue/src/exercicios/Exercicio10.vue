<script setup>
import { ref, computed } from 'vue';

const peso = ref('');
const altura = ref('');

function calcularIMC(peso, altura) {
    const p = parseFloat(peso);
    const a = parseFloat(altura);
    if (!p || !a) return '';
    return (p / (a * a)).toFixed(2);
}

function classificarIMC(imc) {
    const resultado = parseFloat(imc);
    if (!resultado) return '';
    else if (resultado < 18.5) return 'Abaixo do peso';
    else if (resultado < 25) return 'Peso normal';
    else if (resultado < 30) return 'Sobrepeso';
    else if (resultado < 35) return 'Obesidade grau 1';
    else if (resultado < 40) return 'Obesidade grau 2';
    return 'Obesidade grau 3';
}

const imc = computed(() => calcularIMC(peso.value, altura.value));
const classificacao = computed(() => classificarIMC(imc.value));
</script>

<template>
    <div>
        <h1>Calculadora de IMC</h1>
        <label>Peso (kg): <input type="number" v-model="peso"/></label>
        <label>Altura (m): <input type="number" v-model="altura"/></label>
        <p v-if="imc">IMC: {{ imc }}</p>
        <p v-if="classificacao">Classificação: {{ classificacao }}</p>
    </div>
</template>
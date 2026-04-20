<template>
  <div>
    <Semaforo :color="seleccion" />

    <select v-model="seleccion">
      <option value="gray">Apagado</option>
      <option value="red">Rojo</option>
      <option value="yellow">Amarillo</option>
      <option value="green">Verde</option>
    </select>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Semaforo from '~/components/Semaforo.vue'

const seleccion = ref('gray')
</script>
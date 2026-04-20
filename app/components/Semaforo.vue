<template>
  <div class="semaforo-caja">
    <div class="poste"></div>
    <div class="cuerpo">
      <div class="luz" :class="fondo === 'circulorojo' ? 'circulorojo' : 'circulodesactivado'"></div>
      <div class="luz" :class="fondo === 'circuloamarillo' ? 'circuloamarillo' : 'circulodesactivado'"></div>
      <div class="luz" :class="fondo === 'circuloverde' ? 'circuloverde' : 'circulodesactivado'"></div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps(['color'])
const fondo = ref('circulodesactivado')

watch(props, (newValue) => {
  switch (newValue.color) {
    case 'red':
      fondo.value = 'circulorojo'
      break
    case 'yellow':
      fondo.value = 'circuloamarillo'
      break
    case 'green':
      fondo.value = 'circuloverde'
      break
    default:
      fondo.value = 'circulodesactivado'
      break
  }
})
</script>

<style>
.semaforo-caja {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.cuerpo {
  background-color: #1a1a1a;
  border-radius: 16px;
  border: 4px solid #333;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: fit-content;
}

.poste {
  width: 14px;
  height: 60px;
  background-color: #444;
  border-radius: 4px 4px 0 0;
}

.luz {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  border: 3px solid #2a2a2a;
  transition: background-color 0.3s, box-shadow 0.3s;
}

.circulodesactivado {
  background-color: rgb(52, 51, 51);
}

.circulorojo {
  background-color: rgb(246, 5, 5);
  box-shadow: 0 0 20px 6px rgba(246, 5, 5, 0.6);
}

.circuloamarillo {
  background-color: rgb(244, 244, 5);
  box-shadow: 0 0 20px 6px rgba(244, 244, 5, 0.6);
}

.circuloverde {
  background-color: rgb(5, 200, 5);
  box-shadow: 0 0 20px 6px rgba(5, 200, 5, 0.6);
}
</style>
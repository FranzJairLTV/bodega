<template>
  <div class="card-lista">
    <h3>Control de Lotes y Vencimientos</h3>
    <table class="tabla-moderna">
      <thead>
      <tr>
        <th>PRODUCTO</th>
        <th>CANTIDAD</th>
        <th>VENCIMIENTO</th>
        <th>ESTADO</th>
      </tr>
      </thead>
      <tbody>
      <tr v-for="(lote, i) in lotesOrdenados" :key="i">
        <td>{{ lote.producto }}</td>
        <td>{{ lote.cantidad }}</td>
        <td>{{ lote.fechaVencimiento }}</td>
        <td>
            <span :class="['badge', lote.estado === 'Vigente' ? 'vigente' : 'caducado']">
              {{ lote.estado }}
            </span>
        </td>
      </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { computed } from 'vue';
const props = defineProps(['compras']);

const lotesOrdenados = computed(() => {
  const hoy = new Date();
  return [...props.compras].map(l => {
    const [dia, mes] = l.fechaVencimiento.split('/').map(Number);
    const fechaVenc = new Date(hoy.getFullYear(), mes - 1, dia);

    return {
      ...l,
      estado: fechaVenc < hoy ? 'Caducado' : 'Vigente'
    };
  }).sort((a, b) => a.estado === 'Caducado' ? 1 : -1); // Caducados al final
});
</script>

<style scoped>
.badge { padding: 4px 8px; border-radius: 4px; font-size: 12px; font-weight: bold; }
.vigente { background: #d4edda; color: #155724; }
.caducado { background: #f8d7da; color: #721c24; }
</style>
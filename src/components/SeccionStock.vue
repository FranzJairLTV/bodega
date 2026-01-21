<template>
  <div class="card-lista">
    <h3>Inventario General (Stock)</h3>
    <table class="tabla-moderna">
      <thead>
      <tr>
        <th>CÓDIGO</th>
        <th>PRODUCTO</th>
        <th>CANTIDAD TOTAL</th>
        <th>PRECIO PROMEDIO</th>
      </tr>
      </thead>
      <tbody>
      <tr v-for="item in stockCalculado" :key="item.codigo">
        <td>{{ item.codigo }}</td>
        <td>{{ item.producto }}</td>
        <td><strong>{{ item.cantidadTotal }}</strong></td>
        <td>S/ {{ item.precioPromedio }}</td>
      </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { computed } from "vue";

// Por ahora recibimos los datos de las compras registradas
const props = defineProps(['compras']);

const stockCalculado = computed(() => {
  const productos = {};

  props.compras.forEach(c => {
    if (!productos[c.codigo]) {
      productos[c.codigo] = {
        codigo: c.codigo,
        producto: c.producto,
        cantidadTotal: 0,
        sumaPrecios: 0,
        conteo: 0
      };
    }
    productos[c.codigo].cantidadTotal += c.cantidad;
    productos[c.codigo].sumaPrecios += c.precio;
    productos[c.codigo].conteo += 1;
  });

  return Object.values(productos).map(p => ({
    ...p,
    precioPromedio: (p.sumaPrecios / p.conteo).toFixed(2)
  }));
});
</script>

<style scoped>
.tabla-moderna {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0 10px;
  margin-top: 20px;
}

.tabla-moderna th {
  padding: 15px;
  background: transparent;
  color: #888;
  text-transform: uppercase;
  font-size: 12px;
  letter-spacing: 1px;
}

.tabla-moderna td {
  padding: 18px 15px;
  background: white;
  border-top: 1px solid #f0f0f0;
  border-bottom: 1px solid #f0f0f0;
}

.tabla-moderna td:first-child { border-left: 1px solid #f0f0f0; border-radius: 10px 0 0 10px; }
.tabla-moderna td:last-child { border-right: 1px solid #f0f0f0; border-radius: 0 10px 10px 0; }
</style>
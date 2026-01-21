<template>
  <div class="compras-container">
    <div class="card-formulario">
      <h3>Nueva Compra de Producto</h3>
      <div class="grid-inputs">
        <div class="input-group">
          <label>Código</label>
          <input v-model="nuevaCompra.codigo" placeholder="Ej: 0001" />
        </div>
        <div class="input-group">
          <label>Producto</label>
          <input v-model="nuevaCompra.producto" placeholder="Nombre del producto" />
        </div>
        <div class="input-group">
          <label>Cantidad</label>
          <input v-model.number="nuevaCompra.cantidad" type="number" placeholder="0" />
        </div>
        <div class="input-group">
          <label>Precio Unitario</label>
          <input v-model.number="nuevaCompra.precio" type="number" placeholder="S/ 0.00" />
        </div>
        <div class="input-group">
          <label>Vencimiento</label>
          <input v-model="nuevaCompra.fechaVencimiento" placeholder="DD/MM" />
        </div>
      </div>
      <button @click="agregarALista" class="btn-comprar">Añadir a la lista</button>
    </div>

    <div class="card-lista">
      <h3>Resumen de Ingresos Recientes</h3>
      <table class="tabla-moderna">
        <thead>
        <tr>
          <th>CÓDIGO</th>
          <th>PRODUCTO</th>
          <th>CANTIDAD</th>
          <th>PRECIO</th>
          <th>P. PROMEDIO</th>
          <th>VENCIMIENTO</th>
        </tr>
        </thead>
        <tbody>
        <tr v-for="(item, index) in listaExistente" :key="index">
          <td>{{ item.codigo }}</td>
          <td>{{ item.producto }}</td>
          <td>{{ item.cantidad }}</td>
          <td>S/ {{ item.precio }}</td>
          <td class="promedio-destacado">S/ {{ item.precioPromedio }}</td>
          <td>{{ item.fechaVencimiento }}</td>
        </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, defineProps, defineEmits } from 'vue';

const props = defineProps(['listaExistente']);
const emit = defineEmits(['actualizar-compras']);

const nuevaCompra = ref({
  codigo: '',
  producto: '',
  cantidad: null,
  precio: null,
  fechaVencimiento: ''
});

const agregarALista = () => {
  // Validación de campos vacíos
  if (!nuevaCompra.value.codigo || !nuevaCompra.value.precio || !nuevaCompra.value.cantidad) {
    alert("Por favor completa los campos principales");
    return;
  }

  // Lógica de precio promedio
  const comprasMismoProducto = props.listaExistente.filter(c => c.codigo === nuevaCompra.value.codigo);
  let sumaPrecios = nuevaCompra.value.precio;
  comprasMismoProducto.forEach(c => sumaPrecios += c.precio);

  const promedio = (sumaPrecios / (comprasMismoProducto.length + 1)).toFixed(2);

  // Actualizamos la lista global
  const listaActualizada = [
    ...props.listaExistente,
    { ...nuevaCompra.value, precioPromedio: promedio }
  ];

  emit('actualizar-compras', listaActualizada);

  // Limpiar formulario
  nuevaCompra.value = { codigo: '', producto: '', cantidad: null, precio: null, fechaVencimiento: '' };
};
</script>

<style scoped>
.compras-container { display: flex; flex-direction: column; gap: 30px; }

.card-formulario {
  background: white;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
}

.grid-inputs {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 15px;
  margin-bottom: 25px;
}

.input-group { display: flex; flex-direction: column; gap: 5px; }
.input-group label { font-size: 12px; color: #888; font-weight: bold; text-transform: uppercase; }

input {
  padding: 12px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background: #fdfdfd;
  font-size: 14px;
}

.btn-comprar {
  background: #42b883; /* Verde para diferenciar de Ventas (Rojo) */
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}

.btn-comprar:hover { background: #33a06f; transform: translateY(-1px); }

.card-lista {
  background: white;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
}

.tabla-moderna {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0 12px;
}

.tabla-moderna th {
  padding: 10px 15px;
  color: #888;
  font-size: 0.85rem;
  text-align: left;
}

.tabla-moderna td {
  padding: 15px;
  background: #fcfcfc;
  border-top: 1px solid #f0f0f0;
  border-bottom: 1px solid #f0f0f0;
}

.tabla-moderna td:first-child { border-left: 1px solid #f0f0f0; border-radius: 10px 0 0 10px; }
.tabla-moderna td:last-child { border-right: 1px solid #f0f0f0; border-radius: 0 10px 10px 0; }

.promedio-destacado { font-weight: bold; color: #42b883; }
</style>
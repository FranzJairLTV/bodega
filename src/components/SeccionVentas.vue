<template>
  <div class="compras-container">
    <div class="card-formulario">
      <h3>Registrar Despacho</h3>
      <div class="grid-inputs">
        <select v-model="nuevaVenta.codigo">
          <option value="" disabled>Seleccionar Producto</option>
          <option v-for="p in productosDisponibles" :key="p.codigo" :value="p.codigo">
            {{ p.producto }} (Stock: {{ p.stock }})
          </option>
        </select>
        <input v-model.number="nuevaVenta.cantidad" type="number" placeholder="Cantidad" />
        <input v-model.number="nuevaVenta.precioVenta" type="number" placeholder="Precio de Venta (S/)" />
        <input v-model.number="nuevaVenta.descuento" type="number" placeholder="Descuento (S/)" />
      </div>
      <button @click="vender" class="btn-venta">Registrar Venta</button>
    </div>

    <div class="card-lista">
      <h3>Historial de Ventas Realizadas</h3>
      <table class="tabla-moderna">
        <thead>
        <tr>
          <th>CÓDIGO</th>
          <th>PRODUCTO</th>
          <th>CANTIDAD</th>
          <th>P. VENTA</th>
          <th>DESC.</th>
          <th>TOTAL</th>
        </tr>
        </thead>
        <tbody>
          <tr v-for="(v, i) in ventasRealizadas" :key="i">
            <td>{{ v.codigo }}</td>
            <td>{{ v.producto }}</td>
            <td>{{ v.cantidad }}</td>
            <td>S/ {{ v.precioVenta }}</td>
            <td>S/ {{ v.descuento }}</td>
            <td class="total-negrita">S/ {{ (v.precioVenta * v.cantidad) - v.descuento }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, defineProps, defineEmits } from 'vue';
const props = defineProps(['productosDisponibles']);
const emit = defineEmits(['realizar-venta']);
const ventasRealizadas = ref([]);

const nuevaVenta = ref({
  codigo: '',
  cantidad: null,
  precioVenta: null,
  descuento: 0
});

const vender = () => {
  const prod = props.productosDisponibles.find(p => p.codigo === nuevaVenta.value.codigo);

  if (!prod) {
    alert("Por favor, selecciona un producto.");
    return;
  }
  if (nuevaVenta.value.cantidad <= 0 || nuevaVenta.value.precioVenta <= 0) {
    alert("La cantidad y el precio deben ser mayores a cero.");
    return;
  }

  if (nuevaVenta.value.cantidad > prod.stock) {
    alert(`Stock insuficiente. Solo quedan ${prod.stock} unidades de ${prod.producto}.`);
    return;
  }

  const ventaFinal = {
    codigo: nuevaVenta.value.codigo,
    producto: prod.producto,
    cantidad: nuevaVenta.value.cantidad,
    precioVenta: nuevaVenta.value.precioVenta,
    descuento: nuevaVenta.value.descuento,
    total: (nuevaVenta.value.precioVenta * nuevaVenta.value.cantidad) - nuevaVenta.value.descuento
  };

  ventasRealizadas.value.push(ventaFinal);

  emit('realizar-venta', {
    codigo: ventaFinal.codigo,
    cantidad: ventaFinal.cantidad
  });

  nuevaVenta.value = {
    codigo: '',
    cantidad: null,
    precioVenta: null,
    descuento: 0
  };

  alert("Venta registrada exitosamente");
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
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 15px;
  margin-bottom: 20px;
}

input, select {
  padding: 12px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background: #fdfdfd;
}

.btn-venta {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}

.btn-venta:hover { background: #c0392b; }

.tabla-moderna {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0 12px;
}

.tabla-moderna th {
  padding: 10px 15px;
  color: #888;
  font-size: 0.85rem;
  text-transform: uppercase;
}

.tabla-moderna td {
  padding: 15px;
  background: white;
  border-top: 1px solid #f0f0f0;
  border-bottom: 1px solid #f0f0f0;
}

.tabla-moderna td:first-child { border-left: 1px solid #f0f0f0; border-radius: 10px 0 0 10px; }
.tabla-moderna td:last-child { border-right: 1px solid #f0f0f0; border-radius: 0 10px 10px 0; }

.total-negrita { font-weight: bold; color: #2c3e50; }
</style>
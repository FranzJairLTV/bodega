<template>
  <div class="layout-principal">
    <aside class="sidebar-negro">
      <div class="logo-contenedor">
        <h2>BODEGA APP</h2>
      </div>
      <nav class="navegacion">
        <button @click="seccion = 'compras'" :class="{ activo: seccion === 'compras' }">🛒 Compras</button>
        <button @click="seccion = 'stock'" :class="{ activo: seccion === 'stock' }">📦 Stock</button>
        <button @click="seccion = 'ventas'" :class="{ activo: seccion === 'ventas' }">💰 Ventas</button>
        <button @click="seccion = 'lotes'" :class="{ activo: seccion === 'lotes' }">⏳ Lotes</button>
      </nav>
    </aside>

    <main class="vista-derecha">
      <header class="encabezado">
        <h1>{{ seccion.toUpperCase() }}</h1>
      </header>

      <div class="espaciado-interno">
        <SeccionCompras
            v-if="seccion === 'compras'"
            :lista-existente="comprasMaster"
            @actualizar-compras="recibirNuevaCompra"
        />

        <SeccionStock
            v-if="seccion === 'stock'"
            :compras="comprasMaster"
        />

        <SeccionVentas
            v-if="seccion === 'ventas'"
            :productos-disponibles="resumenStock"
            @realizar-venta="descontarStock"
        />

        <SeccionLotes
            v-if="seccion === 'lotes'"
            :compras="comprasMaster"
        />
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import SeccionCompras from './components/SeccionCompras.vue'
import SeccionStock from './components/SeccionStock.vue'
import SeccionVentas from './components/SeccionVentas.vue'
import SeccionLotes from './components/SeccionLotes.vue'

const seccion = ref('compras')
const comprasMaster = ref([])

const recibirNuevaCompra = (nuevaLista) => {
  comprasMaster.value = nuevaLista
}

const descontarStock = (datosVenta) => {
  let cantidadARestar = datosVenta.cantidad;

  comprasMaster.value = comprasMaster.value.map(item => {
    if (item.codigo === datosVenta.codigo && cantidadARestar > 0) {
      const cantidadOriginal = item.cantidad;
      const nuevaCantidad = Math.max(0, cantidadOriginal - cantidadARestar);
      cantidadARestar -= (cantidadOriginal - nuevaCantidad);
      return { ...item, cantidad: nuevaCantidad };
    }
    return item;
  });
};

const resumenStock = computed(() => {
  const productos = {}
  comprasMaster.value.forEach(c => {
    if (!productos[c.codigo]) {
      productos[c.codigo] = {
        codigo: c.codigo,
        producto: c.producto,
        stock: 0,
        sumaPrecios: 0,
        conteo: 0,
        precioPromedio: 0
      }
    }
    productos[c.codigo].stock += c.cantidad
    productos[c.codigo].sumaPrecios += Number(c.precio)
    productos[c.codigo].conteo++
    productos[c.codigo].precioPromedio = (productos[c.codigo].sumaPrecios / productos[c.codigo].conteo).toFixed(2)
  })
  return Object.values(productos)
})
</script>

<style>
/* Reset básico para quitar bordes blancos */
body, html { margin: 0; padding: 0; height: 100%; }

.layout-principal { display: flex; height: 100vh; background-color: #f0f2f5; }

/* Estilos del Sidebar Oscuro */
.sidebar-negro {
  width: 260px;
  background-color: #1a1a2e; /* El color oscuro que querías */
  color: white;
  padding: 20px;
  display: flex;
  flex-direction: column;
}

.logo-contenedor h2 {
  color: #42b883; /* Verde Vue */
  text-align: center;
  margin-bottom: 30px;
  font-size: 1.5rem;
}

.navegacion { display: flex; flex-direction: column; gap: 10px; }

.navegacion button {
  background: none;
  border: none;
  color: #a0a0ba;
  padding: 15px;
  text-align: left;
  cursor: pointer;
  font-size: 16px;
  border-radius: 8px;
  transition: 0.3s;
}

.navegacion button:hover { background-color: #252545; color: white; }

.navegacion button.activo {
  background-color: #42b883;
  color: #1a1a2e;
  font-weight: bold;
}

/* Estilos de la derecha */
.vista-derecha { flex: 1; display: flex; flex-direction: column; overflow-y: auto; }

.encabezado {
  background: white;
  padding: 20px 40px;
  border-bottom: 1px solid #ddd;
}

.encabezado h1 { margin: 0; font-size: 20px; color: #333; }

.espaciado-interno { padding: 30px; }
</style>
<script setup>
import { ref, computed, watch } from 'vue'


const rutas = ref([
  { id: 1, origen: 'Bucaramanga', destino: 'Bogotá',    hora: '06:00', precio: 75000, asientos: 32 },
  { id: 2, origen: 'Bucaramanga', destino: 'San Gil',   hora: '08:30', precio: 18000, asientos: 24 },
  { id: 3, origen: 'Bucaramanga', destino: 'Cúcuta',    hora: '10:15', precio: 55000, asientos: 28 },
  { id: 4, origen: 'Bucaramanga', destino: 'Barichara', hora: '14:00', precio: 22000, asientos: 18 },
  { id: 5, origen: 'Bucaramanga', destino: 'Pamplona',  hora: '16:45', precio: 35000, asientos: 4  },
  { id: 6, origen: 'Bucaramanga', destino: 'Málaga',    hora: '18:00', precio: 28000, asientos: 0  }
])

const rutaSeleccionada = ref(null)
const cantidad = ref(1)
const tipoPasajero = ref('general')
const ticketsComprados = ref([])


const notificacion = ref({ visible: false, mensaje: '', tipo: 'success' })
let timeoutNotif = null


const formatearPesos = (valor) => {
  return new Intl.NumberFormat('es-CO', {
    style: 'currency',
    currency: 'COP',
    minimumFractionDigits: 0
  }).format(valor)
}


const descuento = computed(() => {
  if (tipoPasajero.value === 'estudiante') return 10
  if (tipoPasajero.value === 'adultoMayor') return 25
  return 0
})


const subtotal = computed(() => {
  if (!rutaSeleccionada.value) return 0
  return rutaSeleccionada.value.precio * cantidad.value
})

const montoDescuento = computed(() => {
  return subtotal.value * (descuento.value / 100)
})


const total = computed(() => {
  return subtotal.value - montoDescuento.value
})


const puedeComprar = computed(() => {
  if (!rutaSeleccionada.value) return false
  if (cantidad.value < 1) return false
  if (cantidad.value > rutaSeleccionada.value.asientos) return false
  return true
})


const etiquetaPasajero = computed(() => {
  const etiquetas = {
    general: 'General',
    estudiante: 'Estudiante',
    adultoMayor: 'Adulto Mayor'
  }
  return etiquetas[tipoPasajero.value]
})


watch(cantidad, (nuevoValor) => {
  if (rutaSeleccionada.value && nuevoValor > rutaSeleccionada.value.asientos) {
    cantidad.value = rutaSeleccionada.value.asientos
    mostrarNotificacion(
      `Solo hay ${rutaSeleccionada.value.asientos} asientos disponibles`,
      'warning'
    )
  }
  if (nuevoValor < 1) {
    cantidad.value = 1
  }
})


watch(tipoPasajero, (nuevo) => {
  if (nuevo === 'estudiante') {
    mostrarNotificacion('Descuento del 10% aplicado para estudiantes', 'info')
  } else if (nuevo === 'adultoMayor') {
    mostrarNotificacion('Descuento del 25% aplicado para adulto mayor', 'info')
  }
})


watch(rutaSeleccionada, (nueva) => {
  if (nueva) {
    cantidad.value = 1
    tipoPasajero.value = 'general'
  }
})

// Registrar en consola cada compra (deep watch)
watch(ticketsComprados, (nuevo) => {
  console.log('Tickets comprados actualizados:', nuevo)
}, { deep: true })


function seleccionarRuta(ruta) {
  if (ruta.asientos === 0) return
  rutaSeleccionada.value = ruta
  mostrarNotificacion(`Ruta a ${ruta.destino} seleccionada`, 'info')
}

function confirmarCompra() {
  if (!puedeComprar.value) return


  ticketsComprados.value.push({
    id: Date.now(),
    ruta: { ...rutaSeleccionada.value },
    cantidad: cantidad.value,
    tipoPasajero: etiquetaPasajero.value,
    total: total.value,
    fecha: new Date().toLocaleString('es-CO')
  })


  const rutaOriginal = rutas.value.find(r => r.id === rutaSeleccionada.value.id)
  if (rutaOriginal) {
    rutaOriginal.asientos -= cantidad.value
  }

  mostrarNotificacion(
    `¡Compra exitosa! ${cantidad.value} ticket(s) a ${rutaSeleccionada.value.destino}`,
    'success'
  )


  rutaSeleccionada.value = null
  cantidad.value = 1
  tipoPasajero.value = 'general'
}

function mostrarNotificacion(mensaje, tipo = 'success') {
  notificacion.value = { visible: true, mensaje, tipo }
  if (timeoutNotif) clearTimeout(timeoutNotif)
  timeoutNotif = setTimeout(() => {
    notificacion.value.visible = false
  }, 3000)
}

function disponibilidad(asientos) {
  if (asientos === 0) return 'Agotado'
  if (asientos <= 10) return 'Pocos asientos'
  return 'Disponible'
}

function claseDisponibilidad(asientos) {
  if (asientos === 0) return 'estado-agotado'
  if (asientos <= 10) return 'estado-pocos'
  return 'estado-disponible'
}
</script>

<template>
  <div class="app">
    <!-- ENCABEZADO -->
    <header class="header">
      <h1>🚌 Rutas del Oriente S.A.S.</h1>
      <p>Sistema de venta de tickets de transporte intermunicipal</p>
    </header>

    <main class="contenedor">
      <!-- LISTA DE RUTAS DISPONIBLES -->
      <section class="seccion">
        <h2>Rutas disponibles</h2>
        <div class="rutas-grid">
          <article
            v-for="ruta in rutas"
            :key="ruta.id"
            class="tarjeta"
            :class="{ seleccionada: rutaSeleccionada?.id === ruta.id }"
          >
            <div class="tarjeta-header">
              <h3>{{ ruta.origen }} → {{ ruta.destino }}</h3>
              <span class="hora">🕐 {{ ruta.hora }}</span>
            </div>

            <div class="tarjeta-body">
              <p class="precio">{{ formatearPesos(ruta.precio) }}</p>
              <p :class="['estado', claseDisponibilidad(ruta.asientos)]">
                {{ disponibilidad(ruta.asientos) }} · {{ ruta.asientos }} asientos
              </p>
            </div>

            <div class="tarjeta-footer">
              <button
                @click="seleccionarRuta(ruta)"
                :disabled="ruta.asientos === 0"
              >
                {{ rutaSeleccionada?.id === ruta.id ? 'Seleccionada ✓' : 'Seleccionar' }}
              </button>
            </div>
          </article>
        </div>
      </section>

      <!-- FORMULARIO DE COMPRA -->
      <section v-if="rutaSeleccionada" class="seccion">
        <h2>Compra tu ticket</h2>
        <div class="tarjeta formulario">
          <div class="tarjeta-header">
            <h3>Viaje a {{ rutaSeleccionada.destino }}</h3>
          </div>

          <div class="tarjeta-body">
            <div class="campo">
              <label>Cantidad de tickets:</label>
              <input
                type="number"
                v-model.number="cantidad"
                min="1"
                :max="rutaSeleccionada.asientos"
              />
            </div>

            <div class="campo">
              <label>Tipo de pasajero:</label>
              <select v-model="tipoPasajero">
                <option value="general">General (sin descuento)</option>
                <option value="estudiante">Estudiante (10% off)</option>
                <option value="adultoMayor">Adulto Mayor (25% off)</option>
              </select>
            </div>
          </div>

          <div class="tarjeta-footer">
            <button
              class="btn-comprar"
              @click="confirmarCompra"
              :disabled="!puedeComprar"
            >
              Confirmar compra
            </button>
          </div>
        </div>
      </section>

      <!-- RESUMEN -->
      <section v-if="rutaSeleccionada" class="seccion">
        <h2>Resumen de tu compra</h2>
        <div class="tarjeta resumen">
          <div class="tarjeta-header">
            <h3>Detalle</h3>
          </div>

          <div class="tarjeta-body">
            <p><strong>Destino:</strong> {{ rutaSeleccionada.destino }}</p>
            <p><strong>Hora:</strong> {{ rutaSeleccionada.hora }}</p>
            <p><strong>Pasajero:</strong> {{ etiquetaPasajero }}</p>
            <p><strong>Cantidad:</strong> {{ cantidad }} ticket(s)</p>
            <hr />
            <p>Subtotal: {{ formatearPesos(subtotal) }}</p>
            <p v-if="descuento > 0" class="descuento">
              Descuento ({{ descuento }}%): -{{ formatearPesos(montoDescuento) }}
            </p>
            <p class="total">Total: {{ formatearPesos(total) }}</p>
          </div>
        </div>
      </section>

      <!-- HISTORIAL -->
      <section v-if="ticketsComprados.length > 0" class="seccion">
        <h2>Historial de compras</h2>
        <ul class="historial">
          <li v-for="ticket in ticketsComprados" :key="ticket.id">
            {{ ticket.cantidad }} ticket(s) a {{ ticket.ruta.destino }}
            ({{ ticket.tipoPasajero }}) — {{ formatearPesos(ticket.total) }}
            <small>{{ ticket.fecha }}</small>
          </li>
        </ul>
      </section>
    </main>

    <!-- NOTIFICACIÓN TOAST -->
    <div
      v-if="notificacion.visible"
      :class="['toast', `toast-${notificacion.tipo}`]"
    >
      {{ notificacion.mensaje }}
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.app {
  font-family: 'Segoe UI', Tahoma, sans-serif;
  background: #f4f6f9;
  min-height: 100vh;
  color: #2c3e50;
}

.header {
  background: #1e3a5f;
  color: white;
  padding: 2rem;
  text-align: center;
}

.header h1 {
  margin: 0 0 0.5rem 0;
}

.header p {
  margin: 0;
  opacity: 0.85;
}

.contenedor {
  max-width: 1100px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.seccion {
  margin-bottom: 2.5rem;
}

.seccion h2 {
  border-bottom: 2px solid #1e3a5f;
  padding-bottom: 0.5rem;
  margin-bottom: 1rem;
}

.rutas-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 1rem;
}

.tarjeta {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
}

.tarjeta.seleccionada {
  outline: 3px solid #2e8b57;
  transform: translateY(-2px);
}

.tarjeta-header {
  background: #1e3a5f;
  color: white;
  padding: 0.75rem 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.tarjeta-header h3 {
  margin: 0;
  font-size: 1rem;
}

.hora {
  font-size: 0.85rem;
}

.tarjeta-body {
  padding: 1rem;
}

.precio {
  font-size: 1.5rem;
  font-weight: bold;
  color: #1e3a5f;
  margin: 0 0 0.5rem 0;
}

.estado {
  font-size: 0.85rem;
  font-weight: 600;
  margin: 0;
}

.estado-disponible { color: #2e8b57; }
.estado-pocos      { color: #e67e22; }
.estado-agotado    { color: #c0392b; }

.tarjeta-footer {
  padding: 0.75rem 1rem;
  border-top: 1px solid #ecf0f1;
}

button {
  background: #1e3a5f;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.95rem;
  width: 100%;
  transition: background 0.2s;
}

button:hover:not(:disabled) {
  background: #2c5282;
}

button:disabled {
  background: #95a5a6;
  cursor: not-allowed;
}

.btn-comprar {
  background: #2e8b57;
}

.btn-comprar:hover:not(:disabled) {
  background: #267349;
}

.formulario, .resumen {
  max-width: 500px;
}

.campo {
  margin-bottom: 1rem;
}

.campo label {
  display: block;
  margin-bottom: 0.4rem;
  font-weight: 600;
}

.campo input,
.campo select {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #bdc3c7;
  border-radius: 4px;
  font-size: 1rem;
}

.descuento {
  color: #2e8b57;
  font-weight: 600;
}

.total {
  font-size: 1.3rem;
  font-weight: bold;
  color: #1e3a5f;
  margin-top: 0.5rem;
}

.historial {
  list-style: none;
  padding: 0;
}

.historial li {
  background: white;
  padding: 0.75rem 1rem;
  margin-bottom: 0.5rem;
  border-radius: 4px;
  border-left: 4px solid #2e8b57;
}

.historial small {
  display: block;
  color: #7f8c8d;
  margin-top: 0.25rem;
}

.toast {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  padding: 1rem 1.5rem;
  border-radius: 6px;
  color: white;
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
  animation: slideIn 0.3s ease-out;
  max-width: 320px;
}

.toast-success { background: #2e8b57; }
.toast-warning { background: #e67e22; }
.toast-info    { background: #1e3a5f; }

@keyframes slideIn {
  from { transform: translateX(120%); opacity: 0; }
  to   { transform: translateX(0); opacity: 1; }
}
</style>
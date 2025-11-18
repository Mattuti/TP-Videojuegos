<script setup>
import { ref } from 'vue'

const juegoNuevo = ref({
  Nombre: '',
  Plataforma: '',
  Estado: '',
  Puntuaje: ''
})

const filtro = ref({
  Nombre: '',
  Plataforma: '',
  Estado: '',
  Puntuaje: ''
})

const videojuegos = ref([])
const todos = ref([]) 
const seleccionado = ref(null)

function agregar() {
  videojuegos.value.push({
    Nombre: juegoNuevo.value.Nombre,
    Plataforma: juegoNuevo.value.Plataforma,
    Estado: juegoNuevo.value.Estado,
    Puntuaje: juegoNuevo.value.Puntuaje
  })
  
  juegoNuevo.value = { Nombre: '', Plataforma: '', Estado: '', Puntuaje: '' }

  todos.value = [...videojuegos.value]
}

function masinfo(idx) {
  seleccionado.value = videojuegos.value[idx] ?? null
}

function eliminar(idx) {
  videojuegos.value.splice(idx, 1)
  todos.value = [...videojuegos.value]
  if (seleccionado.value && seleccionado.value === videojuegos.value[idx]) {
    seleccionado.value = null
  }
}

function filtrar() {
  todos.value = videojuegos.value.filter(j => {
    const matchNombre = !filtro.value.Nombre || j.Nombre.toLowerCase().includes(filtro.value.Nombre.toLowerCase())
    const matchPlataforma = !filtro.value.Plataforma || j.Plataforma === filtro.value.Plataforma
    const matchEstado = !filtro.value.Estado || j.Estado === filtro.value.Estado
    return matchNombre && matchPlataforma && matchEstado
  })
}

function restablecerFiltro() {
  filtro.value = { Nombre: '', Plataforma: '', Estado: '', Puntuaje: '' }
  todos.value = [...videojuegos.value]
}

function limpiarSeleccion() {
  seleccionado.value = null
}

todos.value = [...videojuegos.value]
</script>

<template>
  <div class="app">
    <h1>Agregar Videojuego</h1>
    <form @submit.prevent="agregar">
      <label>Nombre</label>
      <input type="text" v-model="juegoNuevo.Nombre" />

      <label>Plataforma</label>
      <select v-model="juegoNuevo.Plataforma">
        <option value=""></option>
        <option value="ps4">PS4</option>
        <option value="ps5">PS5</option>
        <option value="xbox">XBOX</option>
        <option value="pc">PC</option>
      </select>

      <label>Estado</label>
      <select v-model="juegoNuevo.Estado">
        <option value=""></option>
        <option value="pendiente">Pendiente</option>
        <option value="jugando">Jugando</option>
        <option value="completado">Completado</option>
      </select>

      <label>Puntaje</label>
      <input type="text" v-model="juegoNuevo.Puntuaje" />

      <button type="submit">Agregar</button>
    </form>

    <div class="filtro">
      <h2>Filtrado de datos</h2>
      <label>Nombre</label>
      <input type="text" v-model="filtro.Nombre" />

      <label>Plataforma</label>
      <select v-model="filtro.Plataforma">
        <option value=""></option>
        <option value="ps4">PS4</option>
        <option value="ps5">PS5</option>
        <option value="xbox">XBOX</option>
        <option value="pc">PC</option>
      </select>

      <label>Estado</label>
      <select v-model="filtro.Estado">
        <option value=""></option>
        <option value="pendiente">Pendiente</option>
        <option value="jugando">Jugando</option>
        <option value="completado">Completado</option>
      </select>

      <button type="button" @click="filtrar">Buscar</button>
      <button type="button" @click="restablecerFiltro">Restablecer</button>
    </div>

    <h2>Lista de Videojuegos</h2>
    <table>
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Plataforma</th>
          <th>Estado</th>
          <th>Puntaje</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(j, idx) in todos" :key="idx">
          <td>{{ j.Nombre }}</td>
          <td>{{ j.Plataforma }}</td>
          <td>{{ j.Estado }}</td>
          <td>{{ j.Puntuaje }}</td>
          <td>
            <button @click="masinfo(idx)">+</button>
            <button @click="eliminar(idx)">x</button>
          </td>
        </tr>
        <tr v-if="todos.length === 0">
          <td colspan="5">No hay videojuegos.</td>
        </tr>
      </tbody>
    </table>

    <div v-if="seleccionado" id="masinfo" class="masinfo">
      <h2>Información del juego</h2>
      <p>Nombre: {{ seleccionado.Nombre }}</p>
      <p>Plataforma: {{ seleccionado.Plataforma }}</p>
      <p>Estado: {{ seleccionado.Estado }}</p>
      <p>Puntaje: {{ seleccionado.Puntuaje }}</p>
      <button @click="limpiarSeleccion">Menos Info</button>
    </div>
  </div>
</template>


<style scoped>
label { 
  margin-top: 10px;
  margin-left: 1%; 
}
.app { 
  padding: 10px; 
}
table { 
  width: 100%; 
  border-collapse: collapse; 
  margin-top: 1%; 
}
th, td { 
  border: 1px solid #ccc; 
  padding: 5px; 
  text-align: left; 
}
.masinfo { 
  margin-top: 10px; 
  padding: 10px; 
  border: 1px solid #ddd; 
}
</style>

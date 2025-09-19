<template>
  <div class="container">
    <h1>Registrar Persona</h1>
    <form @submit.prevent="crearPersona">
      <div>
        <label>Nombre:</label>
        <input v-model="nombre" required />
      </div>
      <div>
        <label>Edad:</label>
        <input type="number" v-model="edad" required />
      </div>
      <div>
        <label>Email:</label>
        <input type="email" v-model="email" required />
      </div>
      <button type="submit">Guardar</button>
    </form>

    <p v-if="mensaje" :class="mensaje.includes('✅') ? 'success' : 'error'">
      {{ mensaje }}
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const nombre = ref('')
const edad = ref('')
const email = ref('')
const mensaje = ref('')

const crearPersona = async () => {
  try {
    await axios.post('http://localhost:4000/api/personas', {
      nombre: nombre.value,
      edad: edad.value,
      correo: email.value
    })
    mensaje.value = '✅ Persona creada correctamente'
    nombre.value = ''
    edad.value = ''
    email.value = ''
  } catch (error) {
    console.error(error)
    mensaje.value = '❌ Error al crear persona'
  }
}
</script>

<style>
body {
  margin: 0;
  padding: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #1f1c2c, #928dab);
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.container {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(8px);
  border-radius: 16px;
  padding: 30px;
  width: 400px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
  text-align: center;
  color: white;
}

h1 {
  margin-bottom: 20px;
  font-size: 1.8rem;
  font-weight: bold;
  color: #e0e0e0;
}

label {
  font-size: 0.9rem;
  display: block;
  text-align: left;
  margin-bottom: 5px;
}

input {
  width: 100%;
  padding: 10px;
  margin-bottom: 15px;
  border: none;
  border-radius: 8px;
  background-color: rgba(255, 255, 255, 0.1);
  color: white;
  font-size: 1rem;
  outline: none;
  transition: background-color 0.3s ease;
}

input:focus {
  background-color: rgba(255, 255, 255, 0.2);
}

button {
  background: linear-gradient(90deg, #00c6ff, #0072ff);
  color: white;
  font-weight: bold;
  padding: 12px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  width: 100%;
  transition: transform 0.2s ease, background 0.3s ease;
}

button:hover {
  transform: scale(1.03);
  background: linear-gradient(90deg, #0099cc, #0055aa);
}

.success {
  color: #4CAF50;
  margin-top: 10px;
  font-weight: bold;
}

.error {
  color: #ff6b6b;
  margin-top: 10px;
  font-weight: bold;
}
</style>
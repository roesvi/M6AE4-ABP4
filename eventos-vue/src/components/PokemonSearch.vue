Users\Flor\Desktop\DESARROLLO DE APLICACIONES FRONT END\MODULO 6\M6AE4 - APB4\eventos-vue\src\components\PokemonSearch.vue
<script setup>
import { ref, onMounted } from 'vue'
import pokemonesData from '../data/pokemones.json'

const pokemonName = ref('')
const error = ref(null)
const listaPokemones = ref([])
const pokemonesFiltrados = ref([])
const pokemonSeleccionado = ref(null)
const formErrors = ref({})
const isSubmitted = ref(false)

onMounted(() => {
  // Inicializar las listas con la data del JSON
  listaPokemones.value = pokemonesData[0].pokemones
  pokemonesFiltrados.value = listaPokemones.value
})

const validateForm = () => {
  formErrors.value = {}
  
  if (!pokemonName.value) {
    formErrors.value.pokemonName = 'Por favor ingresa un nombre de Pokemon'
    return false
  }
  
  if (pokemonName.value.length < 3) {
    formErrors.value.pokemonName = 'El nombre debe tener al menos 3 caracteres'
    return false
  }
  
  return true
}

const buscarPokemon = () => {
  isSubmitted.value = true
  
  if (!validateForm()) {
    return
  }

  const pokemonEncontrado = listaPokemones.value.find(
    p => p.nombre.toLowerCase() === pokemonName.value.toLowerCase()
  )
  
  if (pokemonEncontrado) {
    pokemonSeleccionado.value = pokemonEncontrado
    error.value = null
  } else {
    error.value = 'El pokemon que desea buscar no existe'
    pokemonSeleccionado.value = null
  }
}

const filtrarPokemones = () => {
  if (pokemonName.value === '') {
    pokemonesFiltrados.value = listaPokemones.value
  } else {
    pokemonesFiltrados.value = listaPokemones.value.filter(pokemon => 
      pokemon.nombre.toLowerCase().includes(pokemonName.value.toLowerCase())
    )
  }
  
  if (pokemonesFiltrados.value.length === 0) {
    error.value = 'El pokemon que desea buscar no existe'
  } else {
    error.value = null
  }
}

const seleccionarPokemon = (pokemon) => {
  pokemonName.value = pokemon.nombre
  pokemonSeleccionado.value = pokemon
  error.value = null
}
</script>

<template>
  <div class="container">
    <div class="row justify-content-center">
      <div class="col-md-8">
        <div class="card mt-5">
          <div class="card-body">
            <h1 class="card-title text-center mb-4">Buscador de Pokemon</h1>
            
            <form @submit.prevent="buscarPokemon" class="mb-4">
              <div class="mb-3">
                <input 
                  type="text" 
                  class="form-control"
                  :class="{'is-invalid': formErrors.pokemonName && isSubmitted}"
                  v-model="pokemonName"
                  placeholder="Ingresa el nombre del Pokemon"
                  @input="filtrarPokemones"
                >
                <div class="invalid-feedback" v-if="formErrors.pokemonName && isSubmitted">
                  {{ formErrors.pokemonName }}
                </div>
              </div>
              
              <button type="submit" class="btn btn-primary w-100">
                Buscar Pokemon
              </button>
            </form>

            <div v-if="error" class="alert alert-danger" role="alert">
              {{ error }}
            </div>

            <div class="card mb-4">
              <div class="card-body">
                <h3 class="card-title">Pokemones Disponibles:</h3>
                <div class="list-group">
                  <button 
                    v-for="pokemon in pokemonesFiltrados" 
                    :key="pokemon.id"
                    class="list-group-item list-group-item-action"
                    :class="{ active: pokemonSeleccionado?.id === pokemon.id }"
                    @click="seleccionarPokemon(pokemon)"
                  >
                    {{ pokemon.nombre }}
                  </button>
                </div>
              </div>
            </div>

            <div v-if="pokemonSeleccionado" class="card">
              <div class="card-body text-center">
                <h2 class="card-title">Pokemon Seleccionado</h2>
                <div class="card-text">
                  <p><strong>ID:</strong> {{ pokemonSeleccionado.id }}</p>
                  <p><strong>Nombre:</strong> {{ pokemonSeleccionado.nombre }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.list-group-item {
  cursor: pointer;
}

.list-group-item:hover {
  background-color: #f8f9fa;
}

.list-group-item.active {
  background-color: #0d6efd;
  border-color: #0d6efd;
}
</style>
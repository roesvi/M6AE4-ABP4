# Buscador de Pokemon

Este proyecto es una aplicación Vue.js que permite buscar y filtrar Pokemones desde una lista predefinida.

## Características

- Búsqueda de Pokemones por nombre
- Filtrado en tiempo real
- Validación de formularios
- Interfaz responsive con Bootstrap
- Lista de Pokemones disponibles
- Visualización de detalles del Pokemon seleccionado

## Tecnologías Utilizadas

- Vue.js 3
- Bootstrap 5
- JavaScript
- HTML/CSS

## Requisitos Previos

- Node.js (versión 14 o superior)
- npm (incluido con Node.js)

## Instalación

1. Clona el repositorio:
```bash
git clone [url-del-repositorio]
```

2. Navega al directorio del proyecto:
```bash
cd eventos-vue
```

3. Instala las dependencias:
```bash
npm install
```

4. Inicia el servidor de desarrollo:
```bash
npm run dev
```

## Estructura del Proyecto

```
eventos-vue/
├── src/
│   ├── components/
│   │   └── PokemonSearch.vue
│   ├── data/
│   │   └── pokemones.json
│   ├── App.vue
│   └── main.js
├── public/
└── package.json
```

## Uso

1. Ingresa el nombre del Pokemon en el campo de búsqueda
2. La lista se filtrará automáticamente mientras escribes
3. Selecciona un Pokemon de la lista o presiona el botón "Buscar"
4. Los detalles del Pokemon seleccionado se mostrarán en la parte inferior

## Validaciones

- El campo de búsqueda no puede estar vacío
- El nombre debe tener al menos 3 caracteres
- Solo se pueden buscar Pokemones que estén en la lista predefinida




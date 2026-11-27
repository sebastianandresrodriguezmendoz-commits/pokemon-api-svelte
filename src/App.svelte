<script>
  import PokeCard from './lib/PokeCard.svelte';

  let search = 'pikachu';
  let pokemon = null;
  let loading = false;
  let errorMsg = '';

  async function buscarPokemon() {
    const query = search.trim().toLowerCase();
    if (!query) {
      pokemon = null;
      errorMsg = 'Escribe el nombre o número de un Pokémon.';
      return;
    }

    loading = true;
    errorMsg = '';
    pokemon = null;

    try {
      const response = await fetch(`https://pokeapi.co/api/v2/pokemon/${encodeURIComponent(query)}`);
      if (!response.ok) {
        throw new Error('No encontrado');
      }
      pokemon = await response.json();
    } catch (err) {
      errorMsg = `No se encontró el Pokémon "${search}".`;
    } finally {
      loading = false;
    }
  }

  function handleSubmit(event) {
    event.preventDefault();
    buscarPokemon();
  }

  buscarPokemon();
</script>

<h1 class="title">Buscador PokéAPI (Svelte)</h1>

<div class="contenedor">
  <form class="buscador" on:submit={handleSubmit}>
    <input
      type="text"
      bind:value={search}
      placeholder="Ej. charizard, ditto o 25..."
    />
    <button class="boton" type="submit">Buscar</button>
  </form>

  {#if loading}
    <p class="title">Cargando...</p>
  {:else if errorMsg}
    <p class="title">{errorMsg}</p>
  {:else if pokemon}
    <div class="grid">
      <PokeCard {pokemon} />
    </div>
  {/if}
</div>

<style>
  .buscador {
    display: flex;
    gap: 0.5rem;
    justify-content: center;
    margin-bottom: 1.5rem;
  }

  .buscador input {
    padding: 8px 12px;
    border-radius: 5px;
    border: 1px solid silver;
    min-width: 260px;
  }

  .subcard img {
    width: 100%;
    max-width: 200px;
    margin: 0 auto;
  }
</style>
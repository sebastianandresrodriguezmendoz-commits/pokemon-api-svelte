<script>
  export let pokemon;
</script>

<div class="subcard">
  <img
    src={pokemon.sprites.other['official-artwork'].front_default || pokemon.sprites.front_default}
    alt={pokemon.name}
  />
  <h2>#{pokemon.id} · {pokemon.name}</h2>
  <h3>Tipo: {pokemon.types.map((t) => t.type.name).join(', ')}</h3>
  <h3>Peso: {pokemon.weight / 10} kg</h3>
</div>
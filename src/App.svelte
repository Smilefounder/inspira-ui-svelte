<script lang="ts">
  import svelteLogo from './assets/svelte.svg';
  import viteLogo from '/vite.svg';
  import Counter from './lib/Counter.svelte';
  import FlickeringGrid from './components/inspira/ui/flickering-grid/FlickeringGrid.svelte';
  let gridProps = {
    squareSize: 6,
    gridGap: 8,
    flickerChance: 0.4,
    color: '#00bcd4',
    maxOpacity: 0.5,
    width: 400,
    height: 300,
    className: 'rounded-lg border shadow-lg'
  };
</script>

<main>
  <div>
    <a href="https://vite.dev" target="_blank" rel="noreferrer">
      <img src={viteLogo} class="logo" alt="Vite Logo" />
    </a>
    <a href="https://svelte.dev" target="_blank" rel="noreferrer">
      <img src={svelteLogo} class="logo svelte" alt="Svelte Logo" />
    </a>
  </div>
  <h1>Vite + Svelte</h1>

  <div class="card">
    <Counter />
  </div>

  <section class="mt-8">
    <h2 class="text-2xl font-bold mb-4">Flickering Grid Demo</h2>
    <FlickeringGrid {...gridProps} />
    <div class="mt-6 text-gray-600 text-sm">
      <p>This is a demo of the FlickeringGrid Svelte component. You can adjust the props to see different effects.</p>
    </div>
  </section>

  <p class="read-the-docs">
    Click on the Vite and Svelte logos to learn more
  </p>
</main>

<style>
  .logo {
    height: 6em;
    padding: 1.5em;
    will-change: filter;
    transition: filter 300ms;
  }
  .logo:hover {
    filter: drop-shadow(0 0 2em #646cffaa);
  }
  .logo.svelte:hover {
    filter: drop-shadow(0 0 2em #ff3e00aa);
  }
  .read-the-docs {
    color: #888;
  }
</style>

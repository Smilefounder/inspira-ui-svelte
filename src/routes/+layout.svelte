<script lang="ts">
  // You can add global imports or logic here
</script>

<nav class="bg-gray-100 p-4 flex gap-4 border-b">
  <a href="/" class="font-bold text-blue-600">Home</a>
  <a href="/examples/flickering-grid" class="text-blue-600">Flickering Grid Demo</a>
  <!-- Add more links to subpages as needed -->
</nav>

<main class="p-8">
  <slot />
</main>

<style>
nav a {
  text-decoration: none;
  margin-right: 1rem;
}
nav a:hover {
  text-decoration: underline;
}
</style>

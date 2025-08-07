<script lang="ts">
  import FlickeringGrid from '../../../components/inspira/ui/flickering-grid/FlickeringGrid.svelte';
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

<div class="flex flex-col items-center justify-center min-h-[400px] p-8 bg-gray-50">
  <h2 class="text-2xl font-bold mb-4">Flickering Grid Demo</h2>
  <FlickeringGrid {...gridProps} />
  <div class="mt-6 text-gray-600 text-sm">
    <p>This is a demo of the FlickeringGrid Svelte component. You can adjust the props to see different effects.</p>
  </div>
</div>

<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { createEventDispatcher } from 'svelte';

  export let squareSize: number = 4;
  export let gridGap: number = 6;
  export let flickerChance: number = 0.3;
  export let color: string = "rgb(0, 0, 0)";
  export let width: number = 400;
  export let height: number = 300;
  export let className: string = "";
  export let maxOpacity: number = 0.3;

  let containerRef: HTMLDivElement;
  let canvasRef: HTMLCanvasElement;
  let context: CanvasRenderingContext2D | null = null;
  let isInView = false;
  let canvasSize = { width: 0, height: 0 };

  function hexToRgba(hex: string): string {
    if (hex.startsWith('rgb')) return hex.replace(/\)$/,'');
    hex = hex.replace(/^#/, "");
    if (hex.length === 3) hex = hex.split('').map(x => x + x).join('');
    const bigint = parseInt(hex, 16);
    const r = (bigint >> 16) & 255;
    const g = (bigint >> 8) & 255;
    const b = bigint & 255;
    return `rgba(${r}, ${g}, ${b},`;
  }

  let computedColor: string;

  $: computedColor = hexToRgba(color);

  function setupCanvas(canvas: HTMLCanvasElement, width: number, height: number) {
    const dpr = window.devicePixelRatio || 1;
    canvas.width = width * dpr;
    canvas.height = height * dpr;
    canvas.style.width = `${width}px`;
    canvas.style.height = `${height}px`;
    const cols = Math.floor(width / (squareSize + gridGap));
    const rows = Math.floor(height / (squareSize + gridGap));
    const squares = new Float32Array(cols * rows);
    for (let i = 0; i < squares.length; i++) {
      squares[i] = Math.random() * maxOpacity;
    }
    return { cols, rows, squares, dpr };
  }

  function updateSquares(squares: Float32Array, deltaTime: number) {
    for (let i = 0; i < squares.length; i++) {
      if (Math.random() < flickerChance * deltaTime) {
        squares[i] = Math.random() * maxOpacity;
      }
    }
  }

  function drawGrid(ctx: CanvasRenderingContext2D, width: number, height: number, cols: number, rows: number, squares: Float32Array, dpr: number) {
    ctx.clearRect(0, 0, width, height);
    ctx.fillStyle = "transparent";
    ctx.fillRect(0, 0, width, height);
    for (let i = 0; i < cols; i++) {
      for (let j = 0; j < rows; j++) {
        const opacity = squares[i * rows + j];
        ctx.fillStyle = `${computedColor}${opacity})`;
        ctx.fillRect(
          i * (squareSize + gridGap) * dpr,
          j * (squareSize + gridGap) * dpr,
          squareSize * dpr,
          squareSize * dpr
        );
      }
    }
  }

  let gridParams: ReturnType<typeof setupCanvas>;
  let animationFrameId: number | undefined;
  let resizeObserver: ResizeObserver | undefined;
  let intersectionObserver: IntersectionObserver | undefined;
  let lastTime = 0;

  function updateCanvasSize() {
    const newWidth = width || containerRef?.clientWidth || 0;
    const newHeight = height || containerRef?.clientHeight || 0;
    canvasSize = { width: newWidth, height: newHeight };
    gridParams = setupCanvas(canvasRef, newWidth, newHeight);
  }

  function animate(time: number) {
    if (!isInView) return;
    const deltaTime = (time - lastTime) / 1000;
    lastTime = time;
    updateSquares(gridParams.squares, deltaTime);
    drawGrid(
      context!,
      canvasRef.width,
      canvasRef.height,
      gridParams.cols,
      gridParams.rows,
      gridParams.squares,
      gridParams.dpr
    );
    animationFrameId = requestAnimationFrame(animate);
  }

  onMount(() => {
    if (!canvasRef || !containerRef) return;
    context = canvasRef.getContext("2d");
    if (!context) return;
    updateCanvasSize();
    resizeObserver = new ResizeObserver(() => {
      updateCanvasSize();
    });
    intersectionObserver = new IntersectionObserver(
      ([entry]) => {
        isInView = entry.isIntersecting;
        animationFrameId = requestAnimationFrame(animate);
      },
      { threshold: 0 }
    );
    resizeObserver.observe(containerRef);
    intersectionObserver.observe(canvasRef);
  });

  onDestroy(() => {
    if (animationFrameId) {
      cancelAnimationFrame(animationFrameId);
    }
    resizeObserver?.disconnect();
    intersectionObserver?.disconnect();
  });
</script>

<div bind:this={containerRef} class={`w-full h-full ${className}`}>
  <canvas
    bind:this={canvasRef}
    class="pointer-events-none"
    width={canvasSize.width}
    height={canvasSize.height}
  />
</div>

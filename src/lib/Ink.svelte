<script lang="ts">
	// Apple Pencil annotations. The pen always draws; fingers keep working the board as usual.
	// Each screen (the board, or a question) keeps its own ink.
	let { screen }: { screen: string } = $props();

	const INK_COLOR = '#ff2d9b';
	const PEN_WIDTH = 4;
	const ERASER_WIDTH = 40;

	type Point = { x: number; y: number; w: number };
	type Stroke = { erase: boolean; points: Point[] };

	const layers: Record<string, Stroke[]> = {};
	const strokes = () => (layers[screen] ??= []);

	let canvas: HTMLCanvasElement;
	let ctx: CanvasRenderingContext2D;
	let tool = $state<'pen' | 'eraser'>('pen');
	let hasInk = $state(false);

	let current: Stroke | null = null;
	let penId: number | null = null;
	// A pen tap still fires a click (e.g. advancing the question); swallow it
	let suppressClick = false;

	function drawSegment(erase: boolean, a: Point, b: Point) {
		ctx.globalCompositeOperation = erase ? 'destination-out' : 'source-over';
		ctx.lineWidth = b.w;
		ctx.beginPath();
		ctx.moveTo(a.x, a.y);
		ctx.lineTo(b.x, b.y);
		ctx.stroke();
	}

	function redraw() {
		ctx.clearRect(0, 0, canvas.width, canvas.height);
		for (const s of strokes()) {
			s.points.forEach((p, i) => drawSegment(s.erase, s.points[i - 1] ?? p, p));
		}
		hasInk = strokes().length > 0;
	}

	function resize() {
		const dpr = window.devicePixelRatio || 1;
		canvas.width = window.innerWidth * dpr;
		canvas.height = window.innerHeight * dpr;
		// Resizing resets the context, so restore its settings
		ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
		ctx.lineCap = 'round';
		ctx.lineJoin = 'round';
		ctx.strokeStyle = INK_COLOR;
		redraw();
	}

	function addPoint(e: PointerEvent) {
		if (!current) return;
		const w = current.erase ? ERASER_WIDTH : PEN_WIDTH * (0.5 + (e.pressure || 0.5));
		const p = { x: e.clientX, y: e.clientY, w };
		const prev = current.points.at(-1) ?? p;
		current.points.push(p);
		drawSegment(current.erase, prev, p);
	}

	// Real controls (judge buttons, wager slider, this toolbar) still respond to the pen
	const isControl = (t: EventTarget | null) =>
		t instanceof Element && !!t.closest('input, button:not([data-inkable])');

	function onPointerDown(e: PointerEvent) {
		suppressClick = false;
		if (e.pointerType !== 'pen' || isControl(e.target)) return;
		e.preventDefault();
		e.stopPropagation();
		suppressClick = true;
		penId = e.pointerId;
		current = { erase: tool === 'eraser', points: [] };
		strokes().push(current);
		hasInk = true;
		addPoint(e);
	}

	function onPointerMove(e: PointerEvent) {
		if (e.pointerId !== penId) return;
		e.preventDefault();
		e.stopPropagation();
		const coalesced = e.getCoalescedEvents?.();
		for (const ev of coalesced?.length ? coalesced : [e]) addPoint(ev);
	}

	function onPointerUp(e: PointerEvent) {
		if (e.pointerId !== penId) return;
		e.stopPropagation();
		penId = null;
		current = null;
	}

	function onClick(e: MouseEvent) {
		if (!suppressClick) return;
		suppressClick = false;
		e.preventDefault();
		e.stopPropagation();
	}

	function clear() {
		layers[screen] = [];
		tool = 'pen';
		redraw();
	}

	$effect(() => {
		ctx = canvas.getContext('2d')!;
		resize();

		// Capture phase, so pen strokes never reach the board's own tap/hold handlers
		const opts = { capture: true, passive: false };
		window.addEventListener('pointerdown', onPointerDown, opts);
		window.addEventListener('pointermove', onPointerMove, opts);
		window.addEventListener('pointerup', onPointerUp, opts);
		window.addEventListener('pointercancel', onPointerUp, opts);
		window.addEventListener('click', onClick, opts);
		window.addEventListener('resize', resize);
		return () => {
			window.removeEventListener('pointerdown', onPointerDown, opts);
			window.removeEventListener('pointermove', onPointerMove, opts);
			window.removeEventListener('pointerup', onPointerUp, opts);
			window.removeEventListener('pointercancel', onPointerUp, opts);
			window.removeEventListener('click', onClick, opts);
			window.removeEventListener('resize', resize);
		};
	});

	$effect(() => {
		screen;
		current = null;
		penId = null;
		redraw();
	});
</script>

<canvas bind:this={canvas} class="ink"></canvas>

{#if hasInk}
	<div class="ink-tools">
		<button
			class:active={tool === 'pen'}
			aria-label="Pen"
			onclick={() => (tool = 'pen')}
			style:--ink={INK_COLOR}
		>
			<span class="swatch"></span>
		</button>
		<button class:active={tool === 'eraser'} aria-label="Eraser" onclick={() => (tool = 'eraser')}>
			<svg viewBox="0 0 24 24" aria-hidden="true">
				<path d="M15 4l5 5-9 9H6l-3-3z" />
				<path d="M9 10l5 5" />
				<path d="M11 20h9" />
			</svg>
		</button>
		<button aria-label="Clear ink" onclick={clear}>
			<svg viewBox="0 0 24 24" aria-hidden="true">
				<path d="M4 7h16" />
				<path d="M9 7V4h6v3" />
				<path d="M6 7l1 13h10l1-13" />
			</svg>
		</button>
	</div>
{/if}

<style>
	.ink {
		position: fixed;
		inset: 0;
		width: 100vw;
		height: 100vh;
		z-index: 150;
		pointer-events: none;
	}

	/* Kept clear of the iPad status bar and the score in the top-right */
	.ink-tools {
		position: fixed;
		top: max(8px, env(safe-area-inset-top));
		left: 10px;
		z-index: 151;
		display: flex;
		gap: 6px;
		padding: 4px;
		border-radius: 26px;
		background: rgba(0, 0, 0, 0.55);
	}

	.ink-tools button {
		width: 44px;
		height: 44px;
		display: grid;
		place-items: center;
		border: 2px solid transparent;
		border-radius: 50%;
		background: none;
		color: white;
		cursor: pointer;
		touch-action: manipulation;
	}

	.ink-tools button.active {
		border-color: white;
		background: rgba(255, 255, 255, 0.15);
	}

	.ink-tools svg {
		width: 22px;
		height: 22px;
		fill: none;
		stroke: currentColor;
		stroke-width: 2;
		stroke-linecap: round;
		stroke-linejoin: round;
	}

	.swatch {
		width: 20px;
		height: 20px;
		border-radius: 50%;
		background: var(--ink);
	}
</style>

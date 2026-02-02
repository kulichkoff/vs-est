<script lang="ts">
	import type { Snippet } from 'svelte';

	let { children }: { children?: Snippet } = $props();
</script>

<button
	type="button"
	class="rounded-md bg-black/10 px-3 py-2 text-sm font-semibold text-black inset-ring inset-ring-white/5 hover:bg-black/20 dark:bg-white/10 dark:text-white dark:hover:bg-white/20"
>
	{@render children?.()}
</button>

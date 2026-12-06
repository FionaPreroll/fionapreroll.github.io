<script lang="ts">
	interface Props {
		id: string;
		title: string;
		intro?: string;
	}

	let { id, title, intro }: Props = $props();
</script>

<header class="max-w-2xl">
	<h2 {id} class="text-3xl font-semibold tracking-tight sm:text-4xl">{title}</h2>
	{#if intro}
		<p class="mt-4 text-lg leading-relaxed text-muted">{intro}</p>
	{/if}
</header>

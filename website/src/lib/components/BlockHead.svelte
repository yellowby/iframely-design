<script lang="ts">
	import type { Snippet } from 'svelte';

	// A block's head, as on /embeds (written out there block by block): the tag in mono blue, with the block's number
	// in a small light blue box before it; under it two halves, the heading on the left and the tagline on the right.
	// The tagline is the caller's own markup (a <p class="t-body text-tagline">, so its links are the taglines' links,
	// routes/layout.css). A block with no tagline has the heading alone.
	// balance: the heading's lines are of about one length (text-wrap: balance), for a heading of two sentences that
	// would otherwise break in the middle of the second
	let { num = '', tag = '', title, balance = false, children }: { num?: string; tag?: string; title: string; balance?: boolean; children?: Snippet } = $props();
</script>

{#if tag}
	<p class="t-tag flex items-center gap-2.5 text-rich">
		{#if num}<span class="rounded-sm bg-rich/10 px-1.5 py-1 text-[12px] leading-none">{num}</span>{/if}{tag}
	</p>
{/if}
<div class="grid gap-x-16 gap-y-8 md:grid-cols-2 {tag ? 'mt-5' : ''}">
	<!-- (with !, over the headings' own text-wrap: pretty, which routes/layout.css sets outside the layers) -->
	<h2 class="t-h2 text-fg {balance ? 'text-balance!' : ''}">{title}</h2>
	{#if children}<div>{@render children()}</div>{/if}
</div>

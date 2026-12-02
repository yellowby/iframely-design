<script lang="ts">
	// FAQ list; answers may contain inline HTML links.
	// (The box's border and the lines between the questions are the figures' hairlines, black at a tenth and at
	// 7%, since 2026-12-02: they were the rule's #f2f2f2, which all but vanished on the page's #fafafa: "border is
	// too thin", the user's, on /data-api. For every page that has the list.)
	let { items }: { items: { q: string; a: string }[] } = $props();
</script>

<div class="divide-y divide-black/[0.07] rounded-lg border border-black/10 bg-white">
	{#each items as item (item.q)}
		<details class="group p-5">
			<summary class="flex cursor-pointer list-none items-start justify-between gap-4 font-medium text-ink-900">
				{item.q}
				<span class="mt-0.5 text-ink-400 transition group-open:rotate-45">+</span>
			</summary>
			<p class="prose-links mt-3 text-ink-600">{@html item.a}</p>
		</details>
	{/each}
</div>

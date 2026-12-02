<script lang="ts">
	// The figure of /data-api's quick start ("Your first request"): the request in a window on grey paper, with a
	// button in the window's bar that copies it. The two parameters the steps beside it are about, the processing
	// mode and the use, are in the page's blue.
	// The request is the documented one (iframe.ly/api/data with url, mode, use and api_key), broken over four lines
	// so it fits the window; it runs as it is.
	// Under the request, the window's foot: the answer's status and its parts by their names in the JSON; the one in
	// blue is the record, which the third step says to check.
	let {
		code,
		mark = [],
		back = [],
		hot = ''
	}: { code: string; /* the pieces to set in blue */ mark?: string[]; /* the answer's parts */ back?: string[]; /* the part in blue */ hot?: string } = $props();

	// the code as pieces: [text, marked]
	const pieces = $derived.by(() => {
		if (!mark.length) return [[code, false]] as [string, boolean][];
		const re = new RegExp(`(${mark.map((m) => m.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')).join('|')})`);
		return code
			.split(re)
			.filter(Boolean)
			.map((p) => [p, mark.includes(p)] as [string, boolean]);
	});

	let copied = $state(false);
	async function copy() {
		try {
			await navigator.clipboard.writeText(code);
			copied = true;
			setTimeout(() => (copied = false), 1500);
		} catch {
			// clipboard unavailable
		}
	}
</script>

<div class="fig-paper flex h-full flex-col justify-center p-4 sm:p-6">
	<div class="fig-win">
		<div class="fig-bar">
			Request
			<button type="button" class="copy ml-auto" onclick={copy}>{copied ? 'Copied' : 'Copy'}</button>
		</div>
		<pre class="code">{#each pieces as [text, on], n (n)}{#if on}<span class="text-rich">{text}</span>{:else}{text}{/if}{/each}</pre>
		{#if back.length}
			<div class="back" aria-hidden="true">
				<p class="flex items-center gap-1.5 font-mono text-[12px] leading-none text-mute"><i class="size-1.5 rounded-full bg-rich"></i>200 OK</p>
				<p class="mt-3 flex flex-wrap gap-1.5">
					{#each back as part (part)}<span class="fig-chip" class:grey={part !== hot}>{part}</span>{/each}
				</p>
			</div>
		{/if}
	</div>
</div>

<style>
	.code {
		margin: 0;
		padding: 16px;
		overflow-x: auto;
		font:
			12px/1.75 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-fg);
	}
	/* the foot: what comes back */
	.back {
		padding: 14px 16px 16px;
		border-top: 1px solid rgb(0 0 0 / 0.07);
	}
	.copy {
		margin-right: -6px;
		padding: 5px 8px;
		border-radius: 4px;
		font: inherit;
		color: var(--color-mute);
		cursor: pointer;
		transition:
			color 0.15s,
			background-color 0.15s;
	}
	.copy:hover {
		background: rgb(0 0 0 / 0.05);
		color: var(--color-fg);
	}
	.copy:focus-visible {
		outline: 2px solid var(--color-rich);
		outline-offset: 1px;
	}
</style>

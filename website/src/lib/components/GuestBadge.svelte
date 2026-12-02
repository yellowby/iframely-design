<script lang="ts">
	// The figure of /data-api's block 03 ("Good guests are welcome back"): the handshake as two things on grey paper.
	// On the left the agent's visitor badge: who it is, signed (Web Bot Auth), on whose behalf it comes and for what
	// (transitive trust: your app, and the processing mode you declared). On the right the site's side: a sheet with
	// the signals Iframely respects and passes on to you, each ticked as read. A thin blue line joins the two.
	// The small numbers are the three texts' under the figure: 1 the signature, 2 the introduction, 3 the site's
	// content and signals.
	// The sheet is the page's own copy (its heading and the eight names); the badge is a drawing, its words drafts.
	// Names only on the sheet, and no third-party logos: they would suggest endorsement.
	let { signals, lead }: { signals: string[]; lead: string } = $props();
</script>

{#snippet num(n: number)}<span class="num">{n}</span>{/snippet}

<div class="fig-paper grid items-center gap-y-0 p-4 sm:p-6 lg:grid-cols-[auto_56px_minmax(0,1fr)]">
	<!-- the badge -->
	<div class="fig-win badge mx-auto w-full max-w-[340px] lg:w-[340px]" aria-hidden="true">
		<i class="slot"></i>
		<p class="fig-mono text-center">visitor</p>
		<p class="mt-3 text-center font-mono text-[15px] leading-none font-bold text-fg"><span class="font-extrabold text-rich">//</span>iframely</p>
		<p class="fig-mono mt-2 text-center">Data API agent</p>
		<dl class="mt-5">
			<div><dt>{@render num(1)}signed</dt><dd>Web Bot Auth <span class="fig-chip">verified</span></dd></div>
			<div><dt>{@render num(2)}on behalf of</dt><dd>your app</dd></div>
			<div><dt></dt><dd><span class="text-mute">purpose</span> <span class="fig-chip">Search</span></dd></div>
		</dl>
	</div>

	<!-- the line between the two: across from lg up, a short stem under it -->
	<span class="wire" aria-hidden="true"></span>

	<!-- the site's side: the signals, as a sheet of rules that have been read -->
	<div class="fig-win min-w-0">
		<!-- (the bar's words are the page's copy, so they wrap on a narrow screen and are never cut) -->
		<div class="fig-bar h-auto! min-h-9 py-2.5 whitespace-normal!"><span class="-ml-1 flex flex-none items-center self-start">{@render num(3)}</span><span class="leading-[1.4]">{lead}</span></div>
		<ul class="grid sm:grid-cols-2">
			{#each signals as signal (signal)}
				<li>
					<span class="tick" aria-hidden="true"><svg width="10" height="10" viewBox="0 0 10 10" fill="none" stroke="#fff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M2 5.2 4.2 7.4 8 3" /></svg></span>
					{signal}
				</li>
			{/each}
		</ul>
	</div>
</div>

<style>
	/* a number, as the blocks' tags have theirs: in a small light blue box */
	.num {
		display: inline-grid;
		place-items: center;
		width: 16px;
		height: 16px;
		margin-right: 8px;
		border-radius: 2px;
		background: color-mix(in srgb, var(--color-rich) 10%, transparent);
		font:
			11px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-rich);
	}
	/* the badge: a card with a slot for its strap */
	.badge {
		padding: 16px 0 6px;
		border-radius: 10px;
	}
	.slot {
		display: block;
		width: 44px;
		height: 8px;
		margin: 0 auto 16px;
		border-radius: 999px;
		background: #f4f4f5;
		box-shadow: inset 0 0 0 1px rgb(0 0 0 / 0.08);
	}
	dl div {
		display: flex;
		align-items: center;
		min-height: 40px;
		padding: 0 16px;
		border-top: 1px solid rgb(0 0 0 / 0.07);
		font:
			12px/1 var(--ff-mono),
			ui-monospace,
			monospace;
	}
	/* (the badge's third line is the second's other half: no hairline between them, and no number) */
	dl div:last-child {
		border-top: 0;
		min-height: 30px;
		margin-top: -6px;
		padding-bottom: 10px;
	}
	dt {
		display: flex;
		align-items: center;
		width: 124px;
		flex: none;
		color: var(--color-mute);
	}
	dd {
		display: flex;
		align-items: center;
		gap: 8px;
		color: var(--color-fg);
		white-space: nowrap;
	}
	.wire {
		position: relative;
		justify-self: center;
		width: 1px;
		height: 28px;
		background: color-mix(in srgb, var(--color-rich) 45%, transparent);
	}
	.wire::before,
	.wire::after {
		position: absolute;
		left: -2px;
		width: 5px;
		height: 5px;
		border-radius: 999px;
		background: var(--color-rich);
		content: '';
	}
	.wire::before {
		top: -2px;
	}
	.wire::after {
		bottom: -2px;
	}
	@media (min-width: 1024px) {
		.wire {
			width: 100%;
			height: 1px;
		}
		.wire::before,
		.wire::after {
			top: -2px;
			bottom: auto;
		}
		.wire::before {
			left: 0;
		}
		.wire::after {
			right: 0;
			left: auto;
		}
	}
	/* the sheet's rows: two columns of names, a hairline over each row but the first */
	li {
		display: flex;
		align-items: center;
		gap: 12px;
		height: 44px;
		padding: 0 16px;
		font-size: 14px;
		line-height: 1.2;
		color: var(--color-fg);
	}
	li:nth-child(n + 2) {
		border-top: 1px solid rgb(0 0 0 / 0.07);
	}
	@media (min-width: 640px) {
		li:nth-child(2) {
			border-top: 0;
		}
		li:nth-child(even) {
			border-left: 1px solid rgb(0 0 0 / 0.07);
		}
	}
	.tick {
		display: grid;
		flex: none;
		place-items: center;
		width: 16px;
		height: 16px;
		border-radius: 4px;
		background: var(--color-rich);
	}
</style>

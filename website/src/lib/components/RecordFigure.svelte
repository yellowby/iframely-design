<script lang="ts">
	// /data-api's block 04 ("Every result explains itself"): try E of 2026-12-02, at the user's word ("reimplement
	// like 02 but with some new twist"), and the block's figure since the same day ("keep only E"; the figure
	// before it, a plain window with notes in the code, is in the scratchpad's dropped components as RecordCode):
	// block 02's annotated figure (components/ResponseFigure.svelte) for the
	// record. The record, the answer's `access` object, as a window in the page's middle, in 02's dress: its three
	// fields in the blue, a rule at the window's edge beside each, the pointer's band.
	// The twist: 02's notes stand on both sides turn about, and all say what a part is. Here the figure reads
	// across. In the left margin the record's three parts, named, each with the text's own words for it (the
	// processing mode you declared, the signals found for the page, what was allowed and why). In the right margin
	// what the record answers: a verdict for each kind of content, joined not to a part but to the very line that
	// gives it (`allowed: true`, which lies on a blue band), with the reason the record gives in a few words.
	// The window and the notes share the figure's rows (a subgrid), as in 02; the decision is two rows, one for each
	// kind of content, so that a verdict can be set level with its line. Under lg there are no margins: the window,
	// then the three parts and the two verdicts as a list.
	// The record is the one the block had (a Search request; an excerpt in Iframely's defaults and supported by the
	// license, the full text not in them and promoted by it), built from the docs' field names, not a captured
	// response. The page is made up and this figure's own (the block's first figure had Wikipedia's article on
	// oEmbed). The parts' names are the docs' (/docs/content-access: Requested, Signals, Decision); the verdicts'
	// reasons are ours (DRAFTS), read off the record's fields.
	import Json from './Json.svelte';

	// the window's four rows: the code, which of the three parts it belongs to, and the line that gives a verdict
	// (no line is longer than 44 characters: a phone's window has room for no more)
	const ROWS = [
		{ of: 0, ok: -1, code: `requested: {\n  modes: [⟪"search"⟫],\n  use: "reference"\n},` },
		{ of: 1, ok: -1, code: `signals: {\n  license: {\n    common_name: ⟪"CC BY-SA 4.0"⟫, …\n  },\n  "robots.txt": { status: 200, … }\n},` },
		{ of: 2, ok: 4, code: `decision: {\n  excerpt: {\n    iframely_default: true,\n    supported_by: [⟪"license"⟫],\n    allowed: true\n  },` },
		{ of: 2, ok: 3, code: `  fulltext: {\n    iframely_default: false,\n    promoted_by: [⟪"license"⟫],\n    allowed: true\n  }, …\n}` }
	];
	// (⟪…⟫: the values the record turns on, set as blue pills, at the user's word: the mode that was declared, the
	// license that was found, and the license again where it is the reason for a verdict)
	const groups = (code: string, ok: number) => code.split('\n').map((_, i) => (i === ok ? 'ok' : undefined));

	// the left margin: the record's three parts, and the rows each stands beside (the first row is the window's bar)
	const PARTS = [
		['Requested', 'The processing mode you declared.', 'lg:row-start-2'],
		['Signals', 'The signals found for the page.', 'lg:row-start-3'],
		['Decision', 'What was allowed and why.', 'lg:row-start-4 lg:row-span-2']
	];
	// the right margin: the verdicts; `at` is how far down its row the verdict's line is, in lines of the code,
	// and `pad` what the row has over its first line
	const VERDICTS = [
		{ name: 'Excerpt', why: 'A default for Search, supported by the license.', row: 'lg:row-start-4', at: 4.5, pad: 5 },
		{ name: 'Full text', why: 'Not a default; promoted by the license.', row: 'lg:row-start-5', at: 3.5, pad: 0 }
	];

	let hot = $state(-1);
</script>

<div class="grid gap-y-10 lg:grid-cols-[1fr_minmax(0,460px)_1fr] lg:gap-y-0">
	<div class="fig-win lg:col-start-2 lg:row-span-5 lg:row-start-1 lg:grid lg:grid-rows-subgrid" aria-hidden="true">
		<div class="fig-bar"><span>access</span><span class="ml-auto truncate text-mute">larchwood.example/dry-stone-walls</span></div>
		{#each ROWS as row, z (z)}
			<!-- svelte-ignore a11y_no_static_element_interactions -->
			<div class="z" class:first={z === 0} class:last={z === 3} class:down={z === 2} class:up={z === 3} class:hot={hot === row.of} onmouseenter={() => (hot = row.of)} onmouseleave={() => (hot = -1)}>
				<!-- (strong: the two kinds of content the verdicts are for, a little heavier: the user's, 2026-12-03) -->
				<Json json5 tint code={row.code} groups={groups(row.code, row.ok)} hot="ok" strong={['excerpt', 'fulltext']} class="py-0!" />
			</div>
		{/each}
	</div>

	{#each PARTS as [name, body, place], z (name)}
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="note flex items-center lg:col-start-1 {place}" class:hot={hot === z} onmouseenter={() => (hot = z)} onmouseleave={() => (hot = -1)}>
			<div class="lg:w-[72%]">
				<h3 class="text-[18px] leading-[1.35] font-medium text-fg">{name}</h3>
				<p class="t-small mt-1.5 text-[15px]! text-pretty text-mute">{body}</p>
			</div>
			<span class="lead max-lg:hidden" aria-hidden="true"></span>
		</div>
	{/each}

	{#each VERDICTS as v (v.name)}
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="note v flex items-center lg:col-start-3 lg:flex-row-reverse {v.row}" class:hot={hot === 2} style="--at: {v.at}; --pad: {v.pad}px" onmouseenter={() => (hot = 2)} onmouseleave={() => (hot = -1)}>
			<div class="lg:w-[72%]">
				<h3 class="flex flex-wrap items-center gap-x-2.5 gap-y-1 text-[18px] leading-[1.35] font-medium text-fg">
					{v.name}
					<span class="fig-chip ok">
						<svg width="11" height="11" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2 6.500l2.500 2.500L10 3.500" /></svg>
						allowed
					</span>
				</h3>
				<p class="t-small mt-1.5 text-[15px]! text-pretty text-mute">{v.why}</p>
			</div>
			<span class="lead r max-lg:hidden" aria-hidden="true"></span>
		</div>
	{/each}
</div>

<style>
	/* a row of the record: its lines bring 16px at their sides, as the bar's; 5px over and under them, so two parts'
	   lines are 10px apart, half a line (block 02's measures) */
	.z {
		position: relative;
		padding: 5px 0;
		transition: background-color 0.2s;
	}
	.z.first {
		margin-top: 6px;
	}
	.z.last {
		margin-bottom: 8px;
	}
	/* (the decision's two rows are one part: nothing between them) */
	.z.down {
		padding-bottom: 0;
	}
	.z.up {
		padding-top: 0;
	}
	.z.hot {
		background: color-mix(in srgb, var(--color-rich) 4%, white);
	}
	/* the verdict itself, the `true` on a banded line, in the blue (the user's, 2026-12-03; it was the values' grey) */
	.z :global(.ln.hot .s) {
		color: var(--color-rich);
	}
	/* the measure: a rule at the window's left edge, beside the part's note */
	.z::before {
		position: absolute;
		top: 5px;
		bottom: 5px;
		left: 0;
		width: 2px;
		background: var(--color-rich);
		content: '';
	}
	.z.down::before {
		bottom: 0;
	}
	.z.up::before {
		top: 0;
	}
	/* From lg a note takes no room in its row, as in block 02: a part's note stands with its middle on its part's;
	   a verdict's with its middle on its line, which is --at lines of the code (21px each) under the row's top, and
	   the first of the decision's two rows has the part's 5px over its lines. */
	@media (min-width: 1024px) {
		.note {
			align-self: center;
			height: 0;
		}
		.note.v {
			align-self: start;
			margin-top: calc(var(--pad) + var(--at) * 21px);
		}
	}
	/* the verdict: the figures' chip, rounded as block 03's badges are, with a tick */
	.fig-chip.ok {
		display: inline-flex;
		align-items: center;
		gap: 5px;
		padding: 5px 9px 5px 7px;
		border-radius: 999px;
		font-size: 12px;
		font-weight: 400;
	}
	/* a note's line to the window: a dot at the text, then a hairline (block 02's) */
	.lead {
		position: relative;
		flex-grow: 1;
		height: 1px;
		margin-left: 16px;
		background: color-mix(in srgb, var(--color-rich) 40%, transparent);
		transition: background-color 0.2s;
	}
	.lead.r {
		margin-right: 16px;
		margin-left: 0;
	}
	.lead::before {
		position: absolute;
		top: -2px;
		left: 0;
		width: 5px;
		height: 5px;
		border-radius: 999px;
		background: var(--color-rich);
		content: '';
	}
	.lead.r::before {
		right: 0;
		left: auto;
	}
	.note.hot .lead {
		background: var(--color-rich);
	}
	@media (prefers-reduced-motion: reduce) {
		.z,
		.lead {
			transition: none;
		}
	}
</style>

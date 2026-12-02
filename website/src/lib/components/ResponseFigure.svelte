<script lang="ts">
	// The figure of /data-api's block 02 ("The Data API takes the Preview API further"), since 2026-12-02: one
	// annotated figure, as /embeds's block 03 (components/ReadersFigure.svelte): the answer as a tall window in the
	// middle of the page, and the block's four texts in the margins as notes, each joined to its part of the answer
	// by a thin line with a dot at the text.
	// Down the answer: meta and links (the preview data), entities, the excerpt, the full text (one line of JSON and
	// under it the Markdown it holds, fading out). The answer is in two, with a hairline between: the first part is
	// the Preview API's, named so in a badge in its right corner, its rule at the window's edge and its note's line in
	// grey; the other three are the Data API's, named once in the corner of the first of them, in the page's blue. (Until the evening of
	// 2026-12-02 every part had its API's name in its corner, the Data API's three times, and the window was half
	// as tall again: each part's lines were opened out, with 20px over and under them.)
	// The window and the notes share the figure's rows (a subgrid: the window's bar, then the four parts), so a
	// note stands level with its part. A note takes no room in its row (since the evening of 2026-12-02), so the
	// parts are as tall as their lines and follow one another closely. Pointing at a note or at its part marks both.
	// Under lg there are no margins: the window, then the notes as a list.
	// (For an hour on 2026-12-02 this block was a line across the page with four tiles on it, as /embeds's timeline;
	// before that the four as a list beside the shortened answer on grey paper: components/ResponseMap.svelte.)
	// The sample is this figure's own (the user's rule, 2026-12-02: a sample is not used twice, on a page or between
	// pages; it was the hero's article): a made-up toolmaker's shop, "Oak & Iron", and the page of one of its planes,
	// so the entity here is a product where the hero's is an article. The field names are the docs'; the values are
	// a drawing, shortened, not a captured response.
	import Json from './Json.svelte';

	// items: the four kinds of content as [heading, text], in the order of the answer's fields
	let { items }: { items: string[][] } = $props();

	// the answer's four parts
	// The answer's lines were redrawn late on 2026-12-02 (the user's: the figure is the right one, "but json part
	// looks bad"). What was wrong with them, as we read it: the lines were mostly brackets and dots
	// (`links: { thumbnail: [ … ], … },`), each half's name hung in the corner beside a line's end, and the full
	// text was a boxed block of another kind. Now: the Data API's parts are opened out with real values, a line
	// each, as the hero's answer is; and the full text is the line's value, set in from it. (Each half's name was
	// for an hour a note in the code, "// Preview API" and "// + Data API", on a line of its own. The user had
	// them back at the right, as badges, and without the plus: see the markup.)
	const PARTS = [
		// (written as JSON5, the page's way since 2026-12-02: keys without quotes)
		// (The Preview API's two fields are opened out too, a few lines each, at the user's word: they were a line
		// each, "the data the reader knows already". title and site are Iframely's meta fields, thumbnail and icon
		// its links' groups.)
		// (What the drawing leaves out is said in words, in a small pill, where there were three dots: the user's,
		// "replace ... with things like '3 entries' in rounded badges". ⟦ ⟧ marks a pill: components/Json.svelte. The
		// counts are a drawing's, as the values are. A pill is for a list's entries only: where an object has more
		// fields than are drawn, the three dots are back, at the user's word; "5 more" in a pill was tried.)
		`meta: {
  title: "No. 4 smoothing plane",
  site: "Oak & Iron", …
},
links: {
  thumbnail: [⟦2 entries⟧],
  icon: [⟦1 entry⟧], …
},`,
		// (an entity is the page's schema.org object, as in the docs' sample: name, brand)
		`entities: {
  product: {
    name: "No. 4 smoothing plane",
    brand: "Oak & Iron", …
  }
},`,
		// (snippet, headings and hyperlinks are the docs' three; the snippet is cut short so that its line fits a
		// phone's window, 44 letters wide: its three dots are the text's own, a cut sentence, and stay)
		`excerpt: {
  snippet: "A cast-iron bench plane…",
  headings: [⟦4 entries⟧],
  hyperlinks: [⟦12 entries⟧]
},`,
		// (no value on the line: the Markdown under it is the value)
		`fulltext:`
	];
	// The answer is in two: what the Preview API gives too, and what the Data API adds. Each half has its name over
	// it, once; the second half starts at the part of this index.
	const OURS = 1;
	// a note's place: the left margin or the right one, turn about
	// (the first of the figure's five rows is the window's bar)
	const PLACE = ['lg:col-start-1 lg:row-start-2', 'lg:col-start-3 lg:row-start-3', 'lg:col-start-1 lg:row-start-4', 'lg:col-start-3 lg:row-start-5'];

	let hot = $state(-1);
</script>

<div class="grid gap-y-10 lg:grid-cols-[1fr_minmax(0,460px)_1fr] lg:gap-y-0">
	<!-- (the window and its bar are the figures' own, as the hero's: .fig-win and .fig-bar, with the answer's status) -->
	<div class="fig-win lg:col-start-2 lg:row-span-5 lg:row-start-1 lg:grid lg:grid-rows-subgrid" aria-hidden="true">
		<div class="fig-bar">
				<span class="rounded-sm bg-rich/10 px-1.5 py-[3px] text-[11px] font-semibold text-rich">GET</span>
			<!-- (the link itself is three dots, as in the hero's bar, at the user's word: it was "oakandiron.example/…") -->
			<span class="truncate">iframe.ly/api/data<span class="text-mute">?url=…</span></span>
			<span class="ml-auto flex flex-none items-center gap-1.5 text-mute max-sm:hidden"><i class="size-1.5 rounded-full bg-rich"></i>200 OK</span>
		</div>
		{#each PARTS as code, z (z)}
			<div class="part" class:cut={z === OURS} class:first={z === 0}>
				<!-- svelte-ignore a11y_no_static_element_interactions -->
				<div class="z" class:base={z < OURS} class:r={z % 2 === 1} class:hot={hot === z} onmouseenter={() => (hot = z)} onmouseleave={() => (hot = -1)}>
					<!-- each half's name, once, as a badge in its right corner (the figures' chip: grey for the Preview
					     API, the blue one for the Data API) -->
					{#if z === 0}<p class="half"><span class="fig-chip" class:grey={hot !== 0}>Preview API</span></p>{:else if z === OURS}<p class="half"><span class="fig-chip">Data API</span></p>{/if}
					<Json json5 tint {code} class="py-0!" />
					{#if z === 3}
						<!-- what the line holds: the page as Markdown, fading out at the foot -->
						<div class="md">
							<p><b># No. 4 smoothing plane</b></p>
							<p>A cast-iron bench plane for the last passes over a board, with a 50 mm blade ground and honed by hand.</p>
							<p><b>## In the box</b></p>
							<p>The plane, a spare blade and a card of setting notes.</p>
						</div>
					{/if}
				</div>
			</div>
		{/each}
	</div>

	{#each items as [name, body], z (name)}
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="note flex items-center {PLACE[z]} {z % 2 ? 'lg:flex-row-reverse' : ''}" class:base={z === 0} class:hot={hot === z} onmouseenter={() => (hot = z)} onmouseleave={() => (hot = -1)}>
			<div class="lg:w-[72%]">
				<h3 class="text-[18px] leading-[1.35] font-medium text-fg">{name}</h3>
				<p class="t-small mt-1.5 text-[15px]! text-pretty text-mute">{body}</p>
			</div>
			<span class="lead max-lg:hidden" class:r={z % 2 === 1} aria-hidden="true"></span>
		</div>
	{/each}
</div>

<style>
	/* a part of the answer: a column, so that its lines take all its row has */
	.part {
		display: flex;
		flex-direction: column;
	}
	/* The two halves: a hairline between them, and room at both its sides. */
	.part.first {
		padding-top: 6px;
	}
	.part.first .z {
		margin-bottom: 6px;
	}
	/* The line between the halves, "a bit fancier" at the user's word (it was a plain hairline): dashed as the hero's
	   measures are, going from the Preview API's grey at the left to the Data API's blue at the right, and in its
	   middle a small round mark with a plus: what follows is what the Data API adds. */
	.part.cut {
		position: relative;
		padding-top: 7px;
	}
	.part.cut::before {
		position: absolute;
		top: 0;
		right: 0;
		left: 0;
		height: 1px;
		background: linear-gradient(90deg, rgb(0 0 0 / 0.22), var(--color-rich));
		mask-image: repeating-linear-gradient(90deg, #000 0 3px, #0000 3px 6px);
		content: '';
	}
	.part.cut::after {
		position: absolute;
		z-index: 1;
		top: -8px;
		left: calc(50% - 8.5px);
		width: 17px;
		height: 17px;
		border-radius: 999px;
		background:
			linear-gradient(var(--color-rich), var(--color-rich)) center / 7px 1px no-repeat,
			linear-gradient(var(--color-rich), var(--color-rich)) center / 1px 7px no-repeat,
			#fff;
		box-shadow: 0 0 0 1px color-mix(in srgb, var(--color-rich) 40%, transparent);
		content: '';
	}
	/* A half's name: a badge in the half's right corner, level with its first line (19px tall on a 21px line). The
	   first line of either half is a field's name and a bracket, so the corner is free at every width. (While the
	   first half's lines were long, a phone had the badge on a line of its own over the code.) */
	/* (a flex row, so that the badge is not set on a line of the copy's height and pushed down by it) */
	.half {
		position: absolute;
		top: 6px;
		right: 16px;
		display: flex;
	}
	/* (The code is tinted here, "a little syntax highlighting", the user's: the answer's own fields are in the blue
	   and a little heavier, by the code's rule. That is right for the Data API's three. The Preview API's two
	   fields are not what the Data API adds: they are in the headings' black, heavier too. So the blue in the
	   window says one thing, as the badge, the rules at its edges and the notes' lines do.) */
	.z.base :global(.top) {
		color: var(--color-fg);
	}
	/* (Its lines bring 16px at their sides, as the bar's. A part has 5px over and under its lines, so two parts'
	   lines are 10px apart, half a line: the answer reads as one piece of code.) */
	/* The figure's accent is the page's blue: the Data API's field names, its badge, the rules at the window's edge,
	   the notes' lines, the pointer's band. (For some minutes late on 2026-12-02 it was the Data API's own colour,
	   the home page's purple, a try at the user's word; the user had the blue back.) The Preview API's half is in
	   black and grey, and turns to the blue too while the pointer is on it or on its note: the user's, "keep grey
	   for preview api, but make it default blue on hover". */
	.z {
		--ink: var(--color-rich);
		position: relative;
		flex-grow: 1;
		padding: 5px 0;
		transition: background-color 0.2s;
	}
	/* From lg a note takes no room in its row: it stands with its middle on its part's, and may reach over the row's
	   edges. So the rows are as tall as the answer's lines and no taller, and the parts follow one another closely.
	   (The notes are on the two sides turn about, so two on one side are a part apart and do not meet.) */
	@media (min-width: 1024px) {
		.note {
			align-self: center;
			height: 0;
		}
	}
	.z.base {
		--ink: rgb(0 0 0 / 0.3);
	}
	.z.hot {
		background: color-mix(in srgb, var(--color-rich) 4%, white);
	}
	.z.base.hot {
		--ink: var(--color-rich);
	}
	.z.base.hot :global(.top) {
		color: var(--color-rich);
	}
	.z :global(.top),
	.z::before,
	.fig-chip {
		transition:
			color 0.2s,
			background-color 0.2s;
	}
	/* the measure: a rule at the window's edge, on the side of the part's note (left, right, left, right) */
	.z::before {
		position: absolute;
		top: 5px;
		bottom: 5px;
		left: 0;
		width: 2px;
		background: var(--ink);
		content: '';
	}
	.z.r::before {
		right: 0;
		left: auto;
	}
	/* the full text itself, under its line and set in from it as a value is (two of the code's spaces; it had a
	   hairline at its left and stood apart, a block of another kind): the figures' mono in the copy's grey, the
	   heading in black */
	.md {
		/* (six lines and a little of the seventh; it was four: "a little bit taller", the user's) */
		height: 136px;
		margin: 0 16px 4px;
		padding-left: 2ch;
		overflow: hidden;
		font:
			12px/1.75 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-mute);
		mask-image: linear-gradient(#000 calc(100% - 44px), #0000 calc(100% - 4px));
	}
	/* (a blank line between the heading and the text, as in the Markdown itself: the lines keep the code's step) */
	.md p + p {
		margin-top: 21px;
	}
	.md b {
		font-weight: 500;
		color: var(--color-fg);
	}
	/* the note's line to the window: a dot at the text, then a hairline */
	.note {
		--ink: var(--color-rich);
	}
	.note.base {
		--ink: rgb(0 0 0 / 0.45);
	}
	.note.base.hot {
		--ink: var(--color-rich);
	}
	.lead::before {
		transition: background-color 0.2s;
	}
	.lead {
		position: relative;
		flex-grow: 1;
		height: 1px;
		margin-left: 16px;
		background: color-mix(in srgb, var(--ink) 40%, transparent);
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
		background: var(--ink);
		content: '';
	}
	.lead.r::before {
		right: 0;
		left: auto;
	}
	.note.hot .lead {
		background: var(--ink);
	}
	@media (prefers-reduced-motion: reduce) {
		.z,
		.z :global(.top),
		.z::before,
		.fig-chip,
		.lead,
		.lead::before {
			transition: none;
		}
	}
</style>

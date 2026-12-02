<script lang="ts">
	// /preview-api's Developers figure: a small list app. It began as the next turn of the figure before it
	// (InfraTodoNotes.svelte, gone since late 2026-12-02 with the other tries); what was different, by the four
	// faults found in that one (the notes below are of that day's turns: since then the button is two tabs,
	// "Assigned to: Me / //iframely", and with all handed over no card is open and nothing takes turns):
	//   1. The button and the card no longer say two things. Until the tasks are handed over, the card's lower
	//      part is named "With Iframely"; handed over, "Handled by Iframely". The foot's count says whose the
	//      six are: "7 of 7 done, 6 by Iframely".
	//   2. All six answers are seen. Handed over, every line that is not the open one shows what Iframely does
	//      about its task, in one line.
	//   3. Less of the mono: the six labels ("parsing", "rendering"…) are gone, the button's words are in the
	//      page's own face. "the easy part" is beside its task.
	//   4. `wide`: the window is as wide as the block and set on the heading's two columns. A task is at the
	//      left; what Iframely does about it is at the right and starts where the block's tagline does. The open
	//      card is then split left and right, not upper and lower. Under lg, and without `wide`, it is the narrow
	//      window in the page's middle, split upper and lower.
	// One task is always open, the first at the start. Pressing another (or coming to it with the keyboard) opens
	// that one; pointing alone does not, since the lines move when one opens. Nothing moves by itself.
	// The tasks' words are the copy's; the rest is ours (drafts).
	type Item = { text: string; tag: string; note: string; done: string; facts: string[] };
	//   5. `laps` (the turn after G and H): no button. The clock does the handing over: when its line has gone
	//      round the open task's box, the box ticks blue, the card's lower part is "Handled by Iframely" for a
	//      beat, and the next open task takes its turn; the ticked ones stay ticked and grey, and the foot
	//      counts up, "2 of 7 done, 1 by Iframely" … "7 of 7 done, 6 by Iframely". Then, after a longer beat,
	//      all six are open again and it starts anew. Picking a ticked task opens it and unticks it. The shut
	//      tasks have no line of Iframely's here: each is shown open in its turn, and the window keeps its height.
	// Every open card is as tall as the tallest would be (the tallest note, the tallest lower part, measured),
	// so the window does not change height from task to task at any width.
	// name: the list's name in the bar. sign: the small list sign before it (without it the name starts where the
	// boxes do). foot: the status line with the count.
	let {
		items,
		wide = false,
		laps = false,
		name = 'Link previews',
		sign = true,
		foot = true
	}: { items: Item[]; wide?: boolean; laps?: boolean; name?: string; sign?: boolean; foot?: boolean } = $props();
	// The tasks take turns by themselves (the user's thought, as block 04's items do,
	// components/CustomizeList.svelte): the open task's box is its clock. A blue line runs round the box's edge
	// in TURN seconds, then the next task opens, round and round. It stands still while the pointer is over the
	// window, while the keyboard's focus is in it and while it is out of view; picking a task starts its line
	// anew. With reduced motion there is no line and nothing takes turns.
	import { onMount } from 'svelte';
	const TURN = 6;
	let hot = $state(0);
	let run = $state(0); // goes up to start the line again
	let given = $state(false);
	// `laps`: the tasks the clock has ticked, and the beat before the next one opens
	let got: boolean[] = $state([]);
	let wait: ReturnType<typeof setTimeout> | undefined;
	const BEAT = 900;
	const REST = 3000;
	const pick = (i: number) => {
		clearTimeout(wait);
		if (laps && got[i]) got[i] = false;
		hot = i;
		run++;
	};
	// the clock's line has gone round task i's box
	const lap = (i: number) => {
		if (!laps) return pick((i + 1) % items.length);
		got[i] = true;
		const all = items.every((_, k) => got[k]);
		wait = setTimeout(
			() => {
				let next = 0;
				if (all) got = [];
				else for (next = (i + 1) % items.length; got[next]; ) next = (next + 1) % items.length;
				hot = next;
				run++;
			},
			all ? REST : BEAT
		);
	};
	const isDone = (i: number) => (laps ? !!got[i] : given);
	// The card that is open. With the button, when all is handed to Iframely none is: the list is then seven
	// ticked, struck lines, each of the six with what Iframely does about it under it (the "completed" words),
	// and nothing takes turns. The six lines are made as tall together as the open card was, so the window
	// keeps its height (see measure()).
	const shown = $derived(!laps && given ? -1 : hot);
	const count = $derived(laps ? items.filter((_, k) => got[k]).length : given ? items.length : 0);

	let root: HTMLDivElement;
	let seen = $state(false);
	onMount(() => {
		const io = new IntersectionObserver((es) => (seen = es[0].isIntersecting), { threshold: 0.35 });
		io.observe(root);
		// The tallest note and the tallest lower part, for every card to be that tall: measured with the two
		// heights let go, then set; again when the window's width changes and when the page's faces are in.
		let width = 0;
		// Then the two states of the list are made one height: what an open card adds to its line (note, the 8px
		// over the lower part, the lower part) and what the six "completed" lines add together. The smaller is
		// padded up to the larger: a little more room over each completed line, or a taller lower part.
		const measure = () => {
			width = root.offsetWidth;
			const set = (k: string, v: number) => root.style.setProperty(k, `${v}px`);
			set('--note-h', 0);
			set('--reply-h', 0);
			set('--ans-pad', 0);
			const hs = (sel: string) => [...root.querySelectorAll<HTMLElement>(sel)].map((el) => el.getBoundingClientRect().height);
			const n = Math.max(0, ...hs('.note'));
			const r = Math.max(0, ...hs('.reply'));
			const card = n + 8 + r;
			const lines = hs('.ans').reduce((a, b) => a + b, 0);
			set('--note-h', n);
			set('--reply-h', r + Math.max(0, lines - card));
			set('--ans-pad', Math.max(0, card - lines) / items.length);
		};
		measure();
		const ro = new ResizeObserver(() => root.offsetWidth !== width && measure());
		ro.observe(root);
		document.fonts?.ready.then(measure);
		return () => {
			io.disconnect();
			ro.disconnect();
			clearTimeout(wait);
		};
	});
</script>

{#snippet tick(size: number)}
	<svg width={size} height={size} viewBox="0 0 10 10" fill="none"><path d="M2 5.200 4.200 7.400 8 3" stroke="#fff" stroke-width="1.700" stroke-linecap="round" stroke-linejoin="round" /></svg>
{/snippet}

<div bind:this={root} class="fig-win app" class:wide class:given={!laps && given} class:idle={!seen} style="--turn: {TURN}s">
	<div class="fig-bar bar">
		{#if sign}
			<svg class="sign" width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.500" stroke-linecap="round" aria-hidden="true"><path d="M6.500 4h7M6.500 8h7M6.500 12h7M2.500 4h.010M2.500 8h.010M2.500 12h.010" /></svg>
		{/if}
		<span class="name">{name}</span>
		<!-- Whose the list is, as two tabs after "Assigned to": "Me" and "//iframely" (the user's turn of late
		     2026-12-02; before, one button, "Assign all to //iframely", then "Assign all to me"). The tab that is
		     on says whose work the ticked lines are, which the ticks and the struck words alone did not. -->
		{#if !laps}
			<span class="assign ml-auto">
				<span class="to" aria-hidden="true">Assigned to</span>
				<span class="tabs" role="group" aria-label="Assigned to">
					<button type="button" class="tab" aria-pressed={!given} onclick={() => (given = false)}>Me</button>
					<button type="button" class="tab ours" aria-pressed={given} onclick={() => (given = true)}><span class="logo" aria-hidden="true"><b>//</b>iframely</span><span class="sr-only">Iframely</span></button>
				</span>
			</span>
		{/if}
	</div>
	<ul class="list">
		<li class="row">
			<span class="top">
				<span class="box on" aria-hidden="true">{@render tick(10)}</span>
				<span><s>Fetching one URL</s><span class="sr-only"> (done)</span> <span class="fig-chip easy">the easy part</span></span>
			</span>
		</li>
		{#each items as it, i (it.text)}
			<!-- svelte-ignore a11y_no_noninteractive_tabindex, a11y_click_events_have_key_events, a11y_no_noninteractive_element_interactions -->
			<li class="row open" class:hot={shown === i} class:done={isDone(i)} style="--i: {i}" tabindex={shown < 0 ? -1 : 0} onfocus={() => pick(i)} onclick={() => pick(i)}>
				<!-- the developer's own: the task and, open, the note under its words -->
				<span class="top">
					<span class="box" aria-hidden="true">
						{@render tick(10)}
						<!-- the open task's clock: a line round the box's edge; at its end the next task opens -->
						{#if shown === i && !(laps && got[i])}
							{#key run}
								<svg class="clock" width="16" height="16" viewBox="0 0 16 16" fill="none"><rect class="track" x="0.750" y="0.750" width="14.500" height="14.500" rx="3.250" /><rect class="go" x="0.750" y="0.750" width="14.500" height="14.500" rx="3.250" pathLength="100" onanimationend={() => lap(i)} /></svg>
							{/key}
						{/if}
					</span>
					<span>
						<span class="what">{it.text}{#if isDone(i)}<span class="sr-only"> (handled by Iframely)</span>{/if}</span>
						<span class="more" class:show={shown === i} aria-hidden={shown !== i}><span class="in"><span class="note">{it.note}</span></span></span>
					</span>
					<!-- handed over (and not an open card): what Iframely does about it, in one line -->
					<span class="more line" class:show={!laps && given && shown !== i} aria-hidden={laps || !given || shown === i}>
						<!-- (for a moment on 2026-12-02 the line began with the logo's two strokes; dropped) -->
						<span class="in"><span class="ans"><span class="sr-only">Handled by Iframely: </span>{it.done}</span></span>
					</span>
				</span>
				<!-- Iframely's part of the open line, on its blue -->
				<span class="more low" class:show={shown === i} aria-hidden={shown !== i}>
					<span class="in">
						<span class="reply">
							<span class="kick">{isDone(i) ? 'Handled by Iframely' : 'With Iframely'}</span>
							<span class="say">{it.done}</span>
							<span class="facts">
								{#each it.facts as fact (fact)}<span class="fact">{fact}</span>{/each}
							</span>
						</span>
					</span>
				</span>
			</li>
		{/each}
	</ul>
	{#if foot}
		<p class="foot" aria-live={laps ? 'off' : 'polite'}>
			{1 + count} of {items.length + 1} done{#if count}, {count} by Iframely{/if}
		</p>
	{/if}
</div>

<style>
	/* a narrow window, in the page's middle (680px; 760 until late 2026-12-02, a bit too wide for its words);
	   `wide`, as wide as the block */
	.app {
		max-width: 680px;
		margin: 0 auto;
	}
	.app.wide {
		max-width: none;
	}
	/* (the running words keep a measure of their own) */
	.note,
	.say,
	.ans {
		max-width: 460px;
	}
	/* The bar: the kit's, a little taller, set on the list's own lines: the sign over the boxes, the name over
	   the tasks' words. */
	.bar {
		gap: 12px;
		height: 44px;
		padding: 0 20px;
	}
	.sign {
		flex: none;
		color: rgb(0 0 0 / 0.4);
	}
	.name {
		min-width: 0;
		overflow: hidden;
		font:
			600 14px/1.4 var(--ff-base),
			system-ui,
			sans-serif;
		color: var(--color-fg);
		text-overflow: ellipsis;
	}
	/* The bar's tabs, whose the list is: grey words "Assigned to", then two tabs in one thin edge (its right side
	   on the open card's). The tab that is on has a ground: pale grey and darker words for "Me", the page's blue
	   and white words for Iframely; the other is grey words only, darker under the pointer (no ground there). */
	.assign {
		display: inline-flex;
		flex: none;
		gap: 8px;
		align-items: center;
		margin-right: -12px;
		font:
			12px/1 var(--ff-base),
			system-ui,
			sans-serif;
		color: var(--color-mute);
		white-space: nowrap;
	}
	.tabs {
		display: inline-flex;
		gap: 2px;
		/* (3px between the edge and the tab that is on: at 2px the two shapes ran together) */
		padding: 3px;
		border-radius: 8px;
		box-shadow: inset 0 0 0 1px rgb(0 0 0 / 0.1);
	}
	.tab {
		display: inline-flex;
		align-items: center;
		height: 22px;
		padding: 0 9px;
		border-radius: 5px;
		font: inherit;
		color: var(--color-mute);
		cursor: pointer;
		transition:
			background-color 0.15s,
			color 0.15s;
	}
	.tab:hover {
		color: var(--color-fg);
	}
	.tab[aria-pressed='true'] {
		background: rgb(0 0 0 / 0.06);
		font-weight: 500;
		color: var(--color-fg);
		cursor: default;
	}
	/* (Iframely's, on: the page's blue itself, white words, the logo's strokes white too, a little lighter) */
	.tab.ours[aria-pressed='true'] {
		background: var(--color-rich);
		color: #fff;
	}
	.tab.ours[aria-pressed='true'] .logo b {
		color: rgb(255 255 255 / 0.7);
	}
	.tab:focus-visible {
		outline: 2px solid var(--color-rich);
		outline-offset: 2px;
	}
	.tab .logo {
		font: 500 11.5px/1 'JetBrains Mono', ui-monospace, monospace;
	}
	.tab .logo b {
		font-weight: 700;
		color: var(--color-rich);
	}
	/* (a phone has no room for the words before the tabs) */
	@media (max-width: 479px) {
		.to {
			display: none;
		}
	}
	.list {
		padding: 8px;
		background: rgb(0 0 0 / 0.03);
	}
	.foot {
		padding: 10px 20px;
		border-top: 1px solid rgb(0 0 0 / 0.07);
		font:
			11px/1.3 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-mute);
	}
	/* a line: the developer's part (its box, the words and what is under them) and, shut until the line is
	   open, Iframely's part. The line cuts at its round corners, so the blue goes to the card's own edge. */
	.row {
		overflow: hidden;
		border-radius: 8px;
		font-size: 14px;
		line-height: 1.45;
		color: var(--color-fg);
		transition:
			background-color 0.2s,
			box-shadow 0.2s;
	}
	.top {
		display: grid;
		grid-template-columns: 16px minmax(0, 1fr);
		gap: 0 12px;
		align-items: start;
		padding: 11px 12px;
	}
	/* Iframely's one line at a task, under its words (for a moment on 2026-12-02 it was not shown in the narrow
	   window, since the window grew by five lines when the tasks were handed over; now no card is open then,
	   and the six lines take the open card's room) */
	.line {
		grid-column: 2;
	}
	/* (all handed over: the lines are not to be pressed) */
	.given .open {
		cursor: default;
	}
	@media (hover: hover) {
		.given .open:not(.hot):hover {
			background: none;
		}
	}
	.easy {
		margin-left: 8px;
	}
	.open {
		cursor: pointer;
		outline: none;
	}
	.open:focus-visible {
		outline: 2px solid var(--color-rich);
		outline-offset: -2px;
	}
	/* the open line: a white card, a little lifted */
	.hot {
		background: #fff;
		box-shadow:
			0 0 0 1px rgb(0 0 0 / 0.08),
			0 1px 2px rgb(0 0 0 / 0.05),
			0 3px 8px rgb(0 0 0 / 0.06);
		cursor: default;
	}
	.box {
		display: grid;
		place-items: center;
		width: 16px;
		height: 16px;
		margin-top: 2px;
		border: 1.5px solid rgb(0 0 0 / 0.28);
		border-radius: 4px;
		background: #fff;
	}
	.box.on {
		border-color: var(--color-rich);
		background: var(--color-rich);
	}
	/* The clock: the open task's box has its edge drawn (the box's own is then clear, or the two would lie one
	   on the other and look broken): the grey edge, and over it a blue line from the top left corner round in
	   --turn. It stands still out of view, with the keyboard's focus in the window, and under the pointer.
	   Handed over, the box is all blue and the clock is not shown (it still runs). */
	.box {
		position: relative;
	}
	/* (the drawing's class is not "ring": that is a Tailwind utility, which drew a square outline round it) */
	.open .box:has(.clock) {
		border-color: transparent;
	}
	.track {
		stroke: rgb(0 0 0 / 0.28);
		stroke-width: 1.5;
	}
	.open.done .box svg.clock {
		opacity: 0;
	}
	/* (set from the box's middle, not from its edge: a screen may round the edge's 1.5px, and the line would
	   then lie beside it) */
	.open .box svg.clock {
		position: absolute;
		top: 50%;
		left: 50%;
		translate: -50% -50%;
		opacity: 1;
	}
	.go {
		stroke: var(--color-rich);
		stroke-width: 1.5;
		stroke-dasharray: 100;
		stroke-dashoffset: 100;
		animation: ring var(--turn) linear forwards;
	}
	@keyframes ring {
		to {
			stroke-dashoffset: 0;
		}
	}
	.app.idle .go,
	.app:has(:focus-visible) .go {
		animation-play-state: paused;
	}
	@media (hover: hover) {
		.app:hover .go {
			animation-play-state: paused;
		}
	}
	/* pointing at a line that is not the open one: its box's edge darkens a little */
	.open .box {
		transition:
			border-color 0.15s,
			background-color 0.2s;
	}
	.open .box svg {
		opacity: 0;
		transition: opacity 0.2s;
	}
	.open:not(.hot):hover .box {
		border-color: rgb(0 0 0 / 0.5);
	}
	/* (and the line itself is a shade darker than the list, very little: it can be pressed) */
	@media (hover: hover) {
		.open:not(.hot):hover {
			background: rgb(0 0 0 / 0.035);
		}
	}
	/* All handed to Iframely: the six boxes tick blue, each a little after the one over it (the wait is only on
	   the way in), the tasks' words go grey, and Iframely's lines open. */
	.open.done .box,
	.open.done:not(.hot):hover .box {
		border-color: var(--color-rich);
		background: var(--color-rich);
	}
	.open.done .box svg:not(.clock) {
		opacity: 1;
	}
	/* (the lines themselves open all at once, as the card shuts: together they keep the window's height) */
	.given .open .box,
	.given .open .box svg,
	.given .open .what {
		transition-delay: calc(var(--i) * 60ms);
	}
	.row s {
		color: var(--color-faint);
		text-decoration-color: rgb(0 0 0 / 0.3);
	}
	.what {
		display: block;
		transition: color 0.2s;
	}
	.hot .what {
		font-weight: 500;
	}
	/* (a ticked task is struck through, as the first one is; its words stay a step darker than that one's, to be
	   read beside Iframely's line) */
	.open.done .what {
		color: var(--color-mute);
		text-decoration: line-through;
		text-decoration-color: rgb(0 0 0 / 0.3);
	}
	/* what opens: by its row's height, 0 to its own */
	.more {
		display: grid;
		grid-template-rows: 0fr;
		transition: grid-template-rows 0.28s cubic-bezier(0.2, 0.8, 0.2, 1);
	}
	.more.show {
		grid-template-rows: 1fr;
	}
	.in {
		display: block;
		min-height: 0;
		overflow: hidden;
	}
	/* (every note and every lower part is as tall as the tallest of its kind: --note-h, --reply-h, measured) */
	.note {
		min-height: var(--note-h, 0px);
	}
	.reply {
		min-height: var(--reply-h, 0px);
	}
	.note {
		display: block;
		padding-top: 4px;
		font-size: 13.5px;
		line-height: 1.5;
		color: var(--color-mute);
		text-wrap: pretty;
	}
	/* Iframely's one line at a shut task: dark under (or beside) the task's grey */
	.ans {
		display: block;
		padding-top: calc(3px + var(--ans-pad, 0px));
		font-size: 13.5px;
		line-height: 1.5;
		text-wrap: pretty;
	}
	/* Iframely's part of the open line: a little of the page's blue under a hairline of the same blue, with a
	   notch up under the task's box; its words start under the task's */
	.reply {
		position: relative;
		display: block;
		margin-top: 8px;
		padding: 12px 12px 14px 40px;
		border-top: 1px solid color-mix(in srgb, var(--color-rich) 14%, transparent);
		background: color-mix(in srgb, var(--color-rich) 4%, white);
	}
	.reply::before,
	.low::before {
		position: absolute;
		width: 10px;
		height: 10px;
		border: 1px solid transparent;
		background: color-mix(in srgb, var(--color-rich) 4%, white);
		background-clip: padding-box;
		transform: rotate(45deg);
	}
	.reply::before {
		content: '';
		top: -6px;
		left: 15px;
		border-top-color: color-mix(in srgb, var(--color-rich) 14%, transparent);
		border-left-color: color-mix(in srgb, var(--color-rich) 14%, transparent);
	}
	.kick {
		display: block;
		font:
			12px/20px var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-rich);
	}
	.say {
		display: block;
		margin-top: 3px;
		font-weight: 500;
		text-wrap: pretty;
	}
	.facts {
		display: flex;
		flex-wrap: wrap;
		gap: 5px;
		margin-top: 10px;
	}
	.fact {
		padding: 4px 8px;
		border-radius: 6px;
		background: #fff;
		box-shadow: 0 0 0 1px rgb(0 0 0 / 0.07);
		font-size: 12px;
		line-height: 1.2;
		white-space: nowrap;
	}
	/* `wide`, from lg: two columns, the heading's. A task is at the left; what Iframely does is at the right and
	   starts where the block's tagline does (the window's middle + 32px). The open card is split left and right:
	   its blue is the right half, edge to edge, with the notch at its left, toward the task. */
	@media (min-width: 1024px) {
		.wide .open {
			display: grid;
			grid-template-columns: minmax(0, 1fr) calc(50% - 12px);
		}
		.wide .open .top {
			grid-column: 1 / -1;
			grid-template-columns: 16px minmax(0, 1fr) calc(50% - 32px);
		}
		.wide .more.line {
			display: grid;
			grid-row: 1;
			grid-column: 3;
		}
		.wide .ans {
			padding-top: 0;
			font-size: 14px;
			line-height: 1.45;
		}
		.wide .hot .top {
			grid-column: 1;
			grid-template-columns: 16px minmax(0, 1fr);
			padding-right: 20px;
		}
		.wide .hot .more.line {
			display: none;
		}
		.wide .low {
			position: relative;
			grid-row: 1;
			grid-column: 2;
		}
		.wide .low.show {
			border-left: 1px solid color-mix(in srgb, var(--color-rich) 14%, transparent);
			background: color-mix(in srgb, var(--color-rich) 4%, white);
		}
		.wide .low.show::before {
			content: '';
			top: 16px;
			left: -6px;
			border-bottom-color: color-mix(in srgb, var(--color-rich) 14%, transparent);
			border-left-color: color-mix(in srgb, var(--color-rich) 14%, transparent);
		}
		.wide .reply {
			margin-top: 0;
			padding: 11px 12px 14px 20px;
			border-top: 0;
			background: none;
		}
		.wide .reply::before {
			display: none;
		}
		/* Here a card is as tall as the taller of its two halves, so the opening of one and the shutting of
		   another do not add up to one height on the way, and the window jumped. So nothing slides: the next
		   card is open at once, and what is in it fades in. */
		.wide .more {
			transition: none;
		}
		.wide .more.show > .in {
			animation: come 0.2s ease-out;
		}
	}
	@keyframes come {
		from {
			opacity: 0;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.row,
		.tab,
		.open .box,
		.open .box svg,
		.what,
		.more {
			transition: none;
		}
		.open .box svg.clock {
			display: none;
		}
		.wide .more.show > .in {
			animation: none;
		}
		.open .box:has(.clock) {
			border-color: rgb(0 0 0 / 0.28);
		}
	}
</style>

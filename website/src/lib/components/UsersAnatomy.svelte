<script lang="ts">
	// The figure of /preview-api's block 01 ("A picture is worth a thousand words") as one annotated figure, built as
	// /embeds's block 03 (components/ReadersFigure.svelte): a chat window in the middle of the page, with one link
	// that became a card and one that did not, and the block's four texts in the margins as notes, each joined to
	// the part it is about by a thin blue line.
	// Down the window: the card's picture (Teaser), its source and title (Safeguard), its summary and facts
	// (Context), and under the card a second message, whose private link stays a link (Focus).
	// The window and the notes share the window's rows (a subgrid), so a note stands level with its part. A note
	// does not hold its row open (the card's parts are low, and must lie one on another with no gaps): it is
	// centred on its row and may reach past it. Pointing at a note or at its part marks both.
	// Under lg there are no margins: the window, then the notes as a list.
	// What is in the window is made up: two people, a recipe site, "Copper Pot", with a drawn icon, and its recipe.
	// The photograph is a real one, from Unsplash (free to use under the Unsplash License, no credit asked): a bowl
	// of tomato soup, unsplash.com/photos/soup-in-white-ceramic-bowl-S0aApSK9i18 (assets/cards/soup.avif, 900×400).
	// (2026-12-01. Before it: the four texts as a list that took turns beside one card drawn in greys, the part
	// each was about framed in blue; its file, UsersGet.svelte, went on 2026-12-02.)
	import soup from '../assets/cards/soup.avif';

	// items: heading, text, in the copy's order: Context, Safeguard, Teaser, Focus
	let { items }: { items: string[][] } = $props();
	// the order down the window, as indices of items
	const ORDER = [2, 1, 0, 3];
	// a note's place: the left margin or the right one, turn about (the window's first row, its bar and the
	// message's first line, has no note)
	const PLACE = ['lg:col-start-1 lg:row-start-2', 'lg:col-start-3 lg:row-start-3', 'lg:col-start-1 lg:row-start-4', 'lg:col-start-3 lg:row-start-5'];

	let hot = $state(-1);
</script>

<div class="grid gap-y-10 lg:grid-cols-[1fr_minmax(0,460px)_1fr] lg:gap-y-0">
	<div class="fig-win max-lg:mx-auto max-lg:w-full max-lg:max-w-[460px] lg:col-start-2 lg:row-span-5 lg:row-start-1 lg:grid lg:grid-rows-subgrid" aria-hidden="true">
		<!-- the window's bar, and the message the link came in -->
		<div>
			<div class="fig-bar"><span><span class="text-mute">#</span>sunday-dinner</span><span class="ml-auto text-mute">chat</span></div>
			<div class="flex gap-3 px-5 pt-5 pb-2.5">
				<i class="av" style="background:#fde4d4;color:#a3522a">A</i>
				<div class="min-w-0">
					<p class="who">Ana<span>12:40</span></p>
					<p class="say">This one, for Sunday: <span class="url">copperpot.example/tomato-soup</span></p>
				</div>
			</div>
		</div>
		<!-- 0, Teaser: the card's picture -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="z" class:hot={hot === 0} onmouseenter={() => (hot = 0)} onmouseleave={() => (hot = -1)}>
			<div class="piece top"><img class="block aspect-[9/4] w-full object-cover" src={soup} alt="" width="900" height="400" /></div>
		</div>
		<!-- 1, Safeguard: where it is from, and what it is called -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="z" class:hot={hot === 1} onmouseenter={() => (hot = 1)} onmouseleave={() => (hot = -1)}>
			<div class="piece px-4 pt-3.5 pb-1.5">
				<p class="flex items-center gap-1.5 text-[12px] leading-[14px] font-medium text-body">
					<!-- the site's icon: a pot with its lid, white on copper -->
					<svg class="flex-none" width="14" height="14" viewBox="0 0 14 14">
						<rect width="14" height="14" rx="3.500" fill="#b4532a" />
						<path d="M3.500 6.500h7v2.200a2 2 0 0 1-2 2h-3a2 2 0 0 1-2-2z" fill="#fff" />
						<path d="M2.700 5h8.600M7 3.300V5" stroke="#fff" stroke-width="1.200" stroke-linecap="round" />
					</svg>
					Copper Pot
				</p>
				<p class="mt-2 text-[16px] leading-[1.35] font-medium text-fg">Roasted tomato soup for a cold evening</p>
			</div>
		</div>
		<!-- 2, Context: what it is about, and its facts -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="z" class:hot={hot === 2} onmouseenter={() => (hot = 2)} onmouseleave={() => (hot = -1)}>
			<div class="piece foot px-4 pb-4">
				<p class="text-[13px] leading-[1.45] text-pretty text-mute">Ripe tomatoes, a whole head of garlic and an hour in a hot oven. The rest takes ten minutes.</p>
				<p class="mt-3 flex flex-wrap items-center gap-x-2.5 gap-y-1 text-[12px] leading-none text-body">
					<span class="flex items-center gap-1"><svg width="11" height="11" viewBox="0 0 12 12" fill="#e8a317"><path d="m6 .800 1.600 3.300 3.600.500-2.600 2.500.600 3.600L6 9l-3.200 1.700.600-3.600L.800 4.600l3.600-.500z" /></svg><span class="font-medium text-fg">4.8</span><span class="text-mute">(2,140)</span></span>
					<i class="dot"></i><span>1 h 15 min</span><i class="dot"></i><span>Serves 4</span>
				</p>
			</div>
		</div>
		<!-- 3, Focus: a second message, with a link that gets no preview -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="z" class:hot={hot === 3} onmouseenter={() => (hot = 3)} onmouseleave={() => (hot = -1)}>
			<div class="flex gap-3 px-5 pt-5 pb-5">
				<i class="av" style="background:#dbe9f8;color:#2a5a8f">L</i>
				<div class="min-w-0">
					<p class="who">Leo<span>12:42</span></p>
					<p class="say">I'm in. Our list: <span class="url">lists.example/s/4f9k2?edit=1</span></p>
				</div>
			</div>
		</div>
	</div>

	{#each ORDER as k, z (k)}
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="note flex items-center {PLACE[z]} {z % 2 ? 'lg:flex-row-reverse' : ''}" class:hot={hot === z} onmouseenter={() => (hot = z)} onmouseleave={() => (hot = -1)}>
			<div class="lg:w-[72%]">
				<h3 class="text-[18px] leading-[1.35] font-medium text-fg">{items[k][0]}</h3>
				<p class="t-small mt-1.5 text-[15px]! text-pretty text-mute">{items[k][1]}</p>
			</div>
			<span class="lead max-lg:hidden" class:r={z % 2 === 1} aria-hidden="true"></span>
		</div>
	{/each}
</div>

<style>
	/* a part of the window: as wide as the window, so its measure is at the window's edge */
	.z {
		position: relative;
		transition: background-color 0.2s;
	}
	.z.hot {
		background: color-mix(in srgb, var(--color-rich) 4%, white);
	}
	/* the measure: a blue rule at the window's edge, on the side of the part's note (left, right, left, right) */
	.z::before {
		position: absolute;
		top: 6px;
		bottom: 6px;
		left: 0;
		width: 2px;
		background: var(--color-rich);
		content: '';
	}
	.z:nth-child(odd)::before {
		right: 0;
		left: auto;
	}
	/* The card, in three pieces, one in each of three parts: they lie one on another with no gaps, under the
	   message's words (so past its avatar), and share one outline: the sides in each, the top and the foot in the
	   first and the last. */
	.piece {
		margin: 0 20px 0 60px;
		/* (0.1 of black until 2026-12-02: on the window's white the card's edge was nearly not there) */
		border: solid rgb(0 0 0 / 0.2);
		border-width: 0 1px;
		background: #fff;
		transition: background-color 0.2s;
	}
	.piece.top {
		overflow: hidden;
		border-top-width: 1px;
		border-radius: 8px 8px 0 0;
	}
	.piece.foot {
		border-bottom-width: 1px;
		border-radius: 0 0 8px 8px;
	}
	.z.hot .piece {
		background: color-mix(in srgb, var(--color-rich) 4%, white);
	}
	.dot {
		width: 2px;
		height: 2px;
		border-radius: 999px;
		background: var(--color-faint);
	}
	/* the people, as in the hero's windows (components/AppsUnfurl.svelte) */
	.av {
		display: grid;
		flex: none;
		place-items: center;
		width: 28px;
		height: 28px;
		border-radius: 999px;
		font-size: 12px;
		line-height: 1;
		font-weight: 600;
		font-style: normal;
	}
	.who {
		font-size: 13px;
		line-height: 1.2;
		font-weight: 500;
		color: var(--color-fg);
	}
	.who span {
		margin-left: 8px;
		font:
			11px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-soft);
	}
	.say {
		margin-top: 4px;
		font-size: 13px;
		line-height: 1.6;
		color: var(--color-body);
	}
	.url {
		padding: 2px 5px;
		border-radius: 4px;
		background: color-mix(in srgb, var(--color-rich) 8%, transparent);
		font:
			12px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-rich);
		overflow-wrap: anywhere;
		-webkit-box-decoration-break: clone;
		box-decoration-break: clone;
	}
	/* A note: level with its part, and in the middle of it. From lg it does not hold its row open (the row is as
	   tall as the window's part and no taller): its words may reach past the row, above and below. */
	@media (min-width: 1024px) {
		.note {
			contain: size;
		}
	}
	/* the note's line to the window: a dot at the text, then a hairline */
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
		.piece,
		.lead {
			transition: none;
		}
	}
</style>

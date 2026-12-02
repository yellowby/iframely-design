<script lang="ts">
	// The figure of /data-api's block 01 ("Automated processing starts with goodwill"), since the evening of
	// 2026-12-02: the copy's five processing modes as five plain cards in a row, and nothing more: a mode's name,
	// what it is for, and at the card's foot its value in a request, in the mono. Nothing is chosen, nothing moves.
	// (The value at the foot, "mode=assist", is there "for a while", the user's word: they asked for it to go, and
	// then to come back for now. To take it out: the line with class "value" and its two rules.)
	// (Earlier that day: a settings window with the five as radio rows that took turns, a chip for each value and a
	// line of pills at its foot saying what a site is told; the user asked for the original content without the
	// noise, "maybe cards". Before that, a list beside a sequence on grey paper: components/ModesPicker.svelte.)
	// A row of five from lg, three and two from md, two by two from sm, one under another on a phone.
	// items: the modes as [name, the value in a request, what it is for]
	import { onMount } from 'svelte';

	let { items }: { items: string[][] } = $props();

	// Where each card's vanishing point is along its width, in per cent, where the five are one row. The row is
	// drawn as one thing seen from in front of its middle (late on the night of 2026-12-02, the user's: the stacks'
	// directions did not agree from card to card, "can we make it look more natural?"): every stack goes back
	// towards a point under the row's middle, so the first cards' stacks lean to the right, the middle one's goes
	// straight back, the last cards' lean to the left. (Before that each leaned the other way, out from the middle:
	// 8 for the first card up to 92 for the last. For some minutes they leaned after the mouse, and for a minute
	// all one way: tries, taken back.)
	const LEAN = [90, 70, 50, 30, 10];

	// Two more TRIES, the night of 2026-12-02 (ours, at the user's "go"):
	// The stacks differ in depth along the row, the deepest behind the first card and the shallowest behind the
	// last. (The user's order. Ours was the other way for some minutes, read as "few pages to many"; the user turned
	// it over. See below for what an outline is.)
	// And the row comes in when the block comes into view, once: the cards appear one after another along the row,
	// and each one's stack slides out from behind it. (Not with reduced motion: then all is there at once.)
	// The stacks open (later that night, the user's: "on hover expand cards/shadows to show respective content for
	// each card (like excerpts, meta etc)"): an outline is a part of the answer that the mode gets back by default,
	// so a card has as many as its mode gets: the preview data (meta and links), entities, the excerpt, the full
	// text. Pointing at a card moves its outlines down from under it, each far enough to show the part's name at its
	// foot, in the answer's own field names (block 02's); moving off puts them back. On a touch screen a tap opens a
	// card and another tap closes it. Under lg an open card makes room under itself; from lg the room is there.
	// The defaults are the marketing plan's matrix (plans/website/data-api-page-copy.md, "the matrix as it last
	// stood"; taken off the demo page on 2026-11-24). Checked on 2026-12-02 against the docs' own chart
	// (C:\web\publicly, src/lib/assets/docs/content-policy/content-policy.png): the same, mode for mode. So Discover and Search have three outlines each, and the
	// depths are 4, 3, 3, 2, 1 (they were 5 down to 1 for an hour, a plain count along the row).
	const PARTS = ['meta, links', 'entities', 'excerpt', 'fulltext'];
	const GETS = [4, 3, 3, 2, 1]; // how many of the four each mode gets, from the first
	let open = $state(-1);

	let list: HTMLUListElement;
	let seen = $state(false);
	// (the row has come in: from then on the outlines move at once, without the coming-in's delays)
	let ready = $state(false);
	// The coming-in ends by showing what is in a stack (the user's, late on the night of 2026-12-02: "show briefly
	// the content of hover shadows on intro animation", then: draw all the cards the same way, and only when all
	// of them and their outlines are there "briefly simulate the hover to first card"). So: the five come in alike,
	// their outlines to rest; then, where the five are one row, the first card opens as if pointed at, darker
	// hairline and all, stays open for a moment and closes. A real pointer on any card takes over at once.
	// (THAT IS HOW IT WAS UNTIL LATE ON 2026-12-02; how it is now is in the next note.)
	// (Before that the first card's outlines, and at first all five cards', went straight to the open place as
	// they slid out.) Not under lg, where an open stack makes room under its card and would push the page down and
	// back; and not with reduced motion.
	// (That opening was a second movement: the outlines slid out to rest and then, at a moment the user moved
	// earlier five times, from the last card's end to the first card's own, went on down. It never looked natural,
	// and the user's last word on it: "show it instantly on card reveal but slowly". So now it is ONE movement:
	// the first card is open from the moment the row starts to come in, and its outlines slide from under it
	// straight to the open place, slowly, the names and the darker hairline coming up on the way; a short stay,
	// and a slow fold back to rest. The other four come in as before. `intro` is on the row for as long as this
	// lasts: it carries the slow timings, see the style.)
	let demo = false;
	let intro = $state(false);
	onMount(() => {
		const timers: number[] = [];
		const io = new IntersectionObserver(
			(es) => {
				if (!es[0].isIntersecting) return;
				seen = true;
				io.disconnect();
				// (the row is in after about 1.5s: a real pointer's opening and folding are quick from then on)
				timers.push(window.setTimeout(() => (ready = true), 1500));
				if (open !== -1 || !matchMedia('(min-width: 1024px) and (prefers-reduced-motion: no-preference)').matches) return;
				intro = demo = true;
				open = 0;
				// (fully open, names and all, at about 1.3s; folds from 1.7s, and is at rest by 2.6s. It was 1.6s, 2.1s
				// and 3s: "a little bit faster", the user's.)
				timers.push(
					window.setTimeout(() => {
						if (demo && open === 0) open = -1;
						demo = false;
					}, 1700),
					window.setTimeout(() => (intro = false), 2700)
				);
			},
			{ threshold: 0.3 }
		);
		io.observe(list);
		return () => {
			io.disconnect();
			timers.forEach(clearTimeout);
		};
	});
</script>

<ul bind:this={list} class="cards grid gap-x-3 gap-y-5 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5" class:seen class:ready class:intro>
	{#each items as [name, value, text], i (value)}
		<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_noninteractive_element_interactions -->
		<li
			class="slot"
			class:open={open === i}
			style="--i: {i}; --lean: {LEAN[i]}%; --count: {GETS[i]}"
			onpointerenter={(e) => e.pointerType === 'mouse' && ((demo = false), (open = i))}
			onpointerleave={(e) => e.pointerType === 'mouse' && open === i && !demo && (open = -1)}
			onclick={() => matchMedia('(hover: none)').matches && (open = open === i ? -1 : i)}
		>
			<!-- (the furthest outline first, so that a nearer one is over it) -->
			<!-- (For some minutes late on the night of 2026-12-02 the names were not in the outlines but over them, did
			     not move but faded in, and were in the other order, the preview data deepest: three changes made
			     together, and all taken back at the user's word.) -->
			{#each Array.from({ length: GETS[i] }, (_, k) => GETS[i] - k) as n (n)}<i class="echo" style="--n: {n}" aria-hidden="true"><span>{PARTS[n - 1]}</span></i>{/each}
			<div class="card">
				<p class="sr-only">Gets by default: {PARTS.slice(0, GETS[i]).join(', ')}.</p>
				<h3 class="text-[18px] leading-[1.35] font-medium text-fg">{name}</h3>
				<p class="t-small mt-1.5 text-[15px]! text-pretty text-mute">{text}</p>
				<p class="value">mode=<b>{value}</b></p>
			</div>
		</li>
	{/each}
</ul>

<style>
	/* A TRY, the night of 2026-12-02 (the user's: "multiple fading outline shadows to each card, perspective a bit
	   different for each one"): behind each card outlines of it (four for every card at first; see the script), each further back than the one before and
	   fainter, so that their feet show under the card as a fading stack. They are set back in a real perspective,
	   and each card has its own vanishing point, under it and at a different place along its width (--ox: from near
	   its left edge for the first card to near its right for the last), so each stack leans its own way.
	   (The outlines are filled with the page's colour, so one does not show through another.)
	   (For some minutes that night the stacks turned over along the row, under the first cards and over the last,
	   none at the middle one: the user's try, and taken back at their word.) */
	.slot {
		--below: 80px; /* how far under the card its vanishing point is: the further, the more of the stack shows */
		/* (where the cards are one over another, or a few in a row, every stack goes straight back; where the five
		   are one row, towards the row's middle: --lean, see the script) */
		--ox: 50%;
		position: relative;
		display: grid;
		perspective: 800px;
		perspective-origin: var(--ox) calc(100% + var(--below));
	}
	.echo {
		position: absolute;
		inset: 0;
		border-radius: 6px;
		background: var(--color-page);
		/* (up to five of them: the nearest at 0.135, the fifth at 0.035) */
		box-shadow: 0 0 0 1px rgb(0 0 0 / calc(0.16 - var(--n) * 0.025));
		transform: translateZ(calc(var(--n) * -42px));
	}
	/* coming into view: the cards appear one after another, then each one's outlines slide out from behind it, the
	   nearest first */
	/* a part's name, at the foot of its outline: seen only when the stack is open */
	.echo {
		--fall: calc(var(--n) * var(--drop));
	}
	/* (2px over the outline's foot: it was 3px, and the deepest name's top, "fulltext" with its tall letters, was cut
	   by the outline over it) */
	.echo span {
		position: absolute;
		bottom: 2px;
		left: 20px;
		/* Depth in the names too (the user's, late on the night of 2026-12-02: "feel of depth to shadow text size
		   and color"): a name is drawn set back with its outline, so the deeper it is the smaller (12px here comes
		   out at about 11.4px on the nearest outline and 9.9px on the fourth; until then every name was scaled back
		   up to one size, 11px), and the fainter: the text's black at 70% for the nearest, 8% less for each next. */
		font:
			12px/13px var(--ff-mono),
			ui-monospace,
			monospace;
		color: color-mix(in srgb, var(--color-fg) calc(78% - var(--n) * 8%), transparent);
		white-space: nowrap;
		opacity: 0;
	}
	@media (prefers-reduced-motion: no-preference) {
		.slot {
			opacity: 0;
			transition:
				opacity 0.45s ease-out calc(var(--i) * 0.1s),
				margin-bottom 0.4s cubic-bezier(0.2, 0.7, 0.2, 1);
		}
		.cards.seen .slot {
			opacity: 1;
		}
		.echo {
			transform: none;
			transition: transform 0.7s cubic-bezier(0.2, 0.7, 0.2, 1) calc(0.3s + var(--i) * 0.1s + var(--n) * 0.06s);
		}
		.cards.seen .echo {
			transform: translateZ(calc(var(--n) * -42px));
		}
		/* (once the row has come in: opening and folding, the nearest sheet first) */
		.cards.ready .echo {
			transition: transform 0.4s cubic-bezier(0.2, 0.7, 0.2, 1) calc(var(--n) * 0.025s);
		}
		.cards.ready .echo span {
			transition: opacity 0.2s ease-out;
		}
		.cards.ready .slot.open .echo span {
			transition-delay: 0.12s;
		}
	}
	/* An open stack: its outlines move down and nothing else (the user's word, the night of 2026-12-02: no change of
	   direction, size or shape, no white; the first try laid them flat, as wide as the card and white). Each is a
	   step (--drop) lower than the one before, still set back, leaning and fading as at rest, and shows its part's
	   name. (The step is 16px; it was 24px, and the user found the open stacks too big, the first card's most of
	   all, with its four outlines: now that one is about 80px deep where it was 105px.) */
	.slot {
		--drop: 16px;
	}
	.cards .slot.open .echo {
		transform: translateY(var(--fall)) translateZ(calc(var(--n) * -42px));
	}
	/* The open card itself: a darker hairline round it (the user's word), and a little more shadow under it, so it
	   is clear which card the outlines belong to. */
	.slot.open .card {
		box-shadow:
			0 0 0 1px rgb(0 0 0 / 0.26),
			0 2px 6px rgb(0 0 0 / 0.06);
	}
	@media (prefers-reduced-motion: no-preference) {
		.card {
			transition: box-shadow 0.2s ease-out;
		}
	}
	/* (From lg a deeper outline's step is a little smaller, the user's word: 16px for the first, half a pixel less
	   for each next one, so the four go down 16, 31.5, 46.5 and 61px. It was a whole pixel less each, and the
	   deepest name had no room: its top was cut. Not under lg: there an outline shows less of itself at rest, and
	   with a smaller step a deep one's name would not have room.) */
	@media (min-width: 1024px) {
		.echo {
			--fall: calc(var(--n) * (var(--drop) + 0.25px) - var(--n) * var(--n) * 0.25px);
		}
	}
	.cards .slot.open .echo span {
		opacity: 1;
	}
	/* The first card as the row comes in (see the script): open from the start, and slow. Its outlines slide from
	   under the card to the open place in one movement of a second, the nearest first; their names come up on the
	   way, and the card's hairline darkens. Then the fold back, as slow, the deepest one first. (After the rules above,
	   and with more in the selector than theirs: these are the timings while `intro` is on, whatever `ready` says.) */
	@media (min-width: 1024px) and (prefers-reduced-motion: no-preference) {
		/* (a fifth quicker than at first, at the user's word: the opening was 1.1s and the fold 0.9s) */
		.cards.intro .slot:first-child .echo {
			transition: transform 0.75s cubic-bezier(0.45, 0, 0.25, 1) calc((4 - var(--n)) * 0.04s);
		}
		.cards.intro .slot.open:first-child .echo {
			transition: transform 0.9s cubic-bezier(0.3, 0, 0.2, 1) calc(0.15s + var(--n) * 0.07s);
		}
		.cards.intro .slot:first-child .echo span {
			transition: opacity 0.3s ease-out;
		}
		.cards.intro .slot.open:first-child .echo span {
			transition: opacity 0.5s ease-out calc(0.45s + var(--n) * 0.07s);
		}
		.cards.intro .slot:first-child .card {
			transition: box-shadow 0.6s ease-out 0.15s;
		}
	}
	/* (under lg the cards are one over another, or in rows: an open one makes room under itself for its outlines) */
	@media (max-width: 1023.98px) {
		.slot.open {
			margin-bottom: calc(var(--count) * var(--drop));
		}
	}
	/* a card: the figures' window, white with a hairline round it and a little shadow under */
	.card {
		position: relative;
		display: flex;
		flex-direction: column;
		padding: 18px 20px 16px;
		border-radius: 6px;
		background: #fff;
		box-shadow:
			0 0 0 1px rgb(0 0 0 / 0.08),
			0 1px 2px rgb(0 0 0 / 0.04);
	}
	/* A TRY, the evening of 2026-12-02 (the user's: "by small diagonal starting from top left corner"): where the
	   five are one row, each stands a step lower than the one before it, so the row goes down the page from the
	   top left; the list keeps room under it for the last one. The cards stay as tall as each other. */
	@media (min-width: 1024px) {
		.cards {
			--step: 20px;
			padding-bottom: calc(4 * var(--step));
		}
		.slot {
			--below: 130px;
			--ox: var(--lean);
			translate: 0 calc(var(--i) * var(--step));
		}
	}
	/* the mode's value in a request, at the card's foot: the name in grey, the value in the page's blue */
	.value {
		margin-top: auto;
		padding-top: 16px;
		font:
			12px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-soft);
	}
	.value b {
		font-weight: 400;
		color: var(--color-rich);
	}
</style>

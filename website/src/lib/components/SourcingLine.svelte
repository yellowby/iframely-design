<script lang="ts">
	// /data-api's block 03 ("Good guests are welcome back"), the user's choice of three tries on 2026-12-02 (the
	// others: one window in three panes; no figure, the signals as a row of pills): the handshake as a line drawn
	// straight on the page, in the manner of /embeds's timeline (components/UpkeepTimeline.svelte): a blue line with
	// three white tiles on it, the handshake's three steps in their order, and under each its text, then what the
	// step puts on the wire as badges ("+ Signature-Agent" on light blue; the signals, which are the site's and not
	// added by us, as their bare names on white: "robots.txt"; they had a # before them until the user dropped
	// it). No window, no paper. Under md the line stands upright at the left.
	// When the block comes into view the line draws itself from the left and the three come in after it.
	// The header names are /verification's. The values are this figure's own (the user's rule, 2026-12-02: a sample
	// is not used twice): "YourApp" stands for the customer's name (/verification's sample has "ExampleApp"), and
	// the mode is AI-Input (the hero's request is Assist, the record's Search).
	import { onMount } from 'svelte';

	// items: the handshake's three parts as [heading, text]; signals: the names of the signals
	let { items, signals }: { items: string[][]; signals: string[] } = $props();

	// each step's mark and its lines. The marks are the user's own drawings, given on 2026-12-02 (a shield with a
	// tick, an arrow each way, a signal's rings; on a 24px grid), set as /preview-api's block 05 sets its marks
	// (components/TrustPills.svelte): 18px, a 1.8 stroke with square ends. (They were ours: a seal, two arrows, a
	// list, drawn at 18px with a 1.4 round stroke.)
	const STOPS = $derived([
		{
			icon: 'M16.0002 4L12 2L4 6C4 12.6667 6.00012 18.6667 12.0001 22C15.7886 19.8953 17.9824 16.7275 19.085 13M8.5 10.5L12 14L20.5 5.5',
			lines: ['+ Signature-Agent', '+ Signature-Input', '+ Signature']
		},
		{ icon: 'M7.99998 3L4 6.99998L7.99997 11M16 13L20 17L16 21M20 6.99998L5 6.99998M4 17H19', lines: ['+ customer=YourApp', '+ mode=ai-input', '+ Forwarded: for="YourApp"'] },
		{
			icon: 'M4.92893 20.0711C3.11929 18.2614 2 15.7614 2 13C2 7.47715 6.47715 3 12 3C17.5228 3 22 7.47715 22 13C22 15.7614 20.8807 18.2614 19.0711 20.0711M16.2426 17.2426C17.3284 16.1569 18 14.6569 18 13C18 9.68629 15.3137 7 12 7C8.68629 7 6 9.68629 6 13C6 14.6569 6.67157 16.1569 7.75736 17.2426M14 13C14 14.1046 13.1046 15 12 15C10.8954 15 10 14.1046 10 13C10 11.8954 10.8954 11 12 11C13.1046 11 14 11.8954 14 13Z',
			lines: signals
		}
	]);

	let line: HTMLOListElement;
	let seen = $state(false);
	onMount(() => {
		const io = new IntersectionObserver((es) => es[0].isIntersecting && ((seen = true), io.disconnect()), { threshold: 0.3 });
		io.observe(line);
		return () => io.disconnect();
	});
</script>

<ol bind:this={line} class="line" class:seen>
	{#each items as [name, body], i (name)}
		<li class="stop" style="--i: {i}">
			<span class="tile" aria-hidden="true">
				<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="square"><path d={STOPS[i].icon} /></svg>
			</span>
			<h3 class="mt-5 text-[18px] leading-[1.35] font-medium text-fg max-md:mt-0">{name}</h3>
			<!-- (the third text, in the wide column, is balanced over its lines, at the user's word: as "pretty" it filled
			     the first line and left a short second) -->
			<p class="t-small mt-1.5 text-[15px]! text-mute {i === 2 ? 'text-balance!' : 'text-pretty'}">{body}</p>
			<p class="diff" class:two={i === 2} aria-hidden="true">
				{#if i === 2}
					<!-- (the signals in three rows, as the other two steps' badges are three: 2, 3 and the rest of them
					     (2 of the page's seven), rows of about one length; under lg the rows are let go and the badges
					     wrap as they come) -->
					{#each [signals.slice(0, 2), signals.slice(2, 5), signals.slice(5)] as row, r (r)}
						<span class="row">{#each row as l (l)}<span class="fig-chip same">{l}</span>{/each}</span>
					{/each}
				{:else}
					{#each STOPS[i].lines as l (l)}
						<span class="fig-chip add">{l}</span>
					{/each}
				{/if}
			</p>
		</li>
	{/each}
	<!-- Where the line ends, since late on 2026-12-02 (the user's: "maybe we need the last item on timeline, the
	     data?"): where the line stops, what the handshake is for, as two tiles with words in them and no marks,
	     joined into one box of two cells: "Record" and "Data" (block 04, under this one, is the record's). (They
	     stood apart with a plus between them until the user had it dropped: "drop + … or play with it".) The user's choice of the same day, over
	     "Data" alone. Where the line draws itself the two come in white, as the steps' tiles are, and take their
	     blue when the line has reached them. (Before that: "The data" under one tile with an arrow's head before
	     it; a solid blue tile with braces.) -->
	<li class="stop end" style="--i: 3">
		<span class="ends"><span class="tile rec">Record</span><span class="tile">Data</span></span>
	</li>
</ol>

<style>
	/* under md: the line stands upright at the left, the three are a list along it */
	.line {
		position: relative;
		display: grid;
		gap: 36px;
		margin-left: 16px;
		padding-left: 44px;
	}
	.line::before {
		position: absolute;
		top: 0;
		bottom: 0;
		left: 0;
		width: 1px;
		/* (the page's blue; a grey hairline was tried for some minutes late on 2026-12-02 and the user had the blue
		   back) */
		background: var(--color-rich);
		content: '';
	}
	.stop {
		position: relative;
	}
	/* a tile: the timeline's, a white squircle with a hairline round it, its mark in the blue */
	.tile {
		position: absolute;
		top: -4px;
		left: -60px;
		display: grid;
		place-items: center;
		width: 32px;
		height: 32px;
		border-radius: 8px;
		background: #fff;
		box-shadow: 0 0 0 1px rgb(0 0 0 / 0.1);
		color: var(--color-rich);
	}
	@supports (corner-shape: squircle) {
		/* (the steps' tiles only: the end's two are cells of one box, square where they meet) */
		.stop:not(.end) .tile {
			border-radius: 13px;
			corner-shape: squircle;
		}
	}
	/* the line's end (the stop has no words of its own: under md it keeps a line's height, for its tiles to stand
	   in) */
	.end {
		min-height: 28px;
	}
	/* The end's two tiles stand in a row of their own, at the tiles' place on the line: the record and the data,
	   one box of two cells. Each has a word in it and no mark, so it is as wide as the word needs, with a blue
	   hairline round it and the word in the blue; the record is white, the data in the badges' light blue. They
	   are a pixel apart, which the two hairlines fill: the line between the cells. */
	.ends {
		position: absolute;
		top: -4px;
		left: -60px;
		display: flex;
		gap: 1px;
	}
	.end .tile {
		position: static;
		display: flex;
		align-items: center;
		width: auto;
		padding: 0 12px;
		background: color-mix(in srgb, var(--color-rich) 10%, var(--color-page));
		box-shadow: 0 0 0 1px color-mix(in srgb, var(--color-rich) 35%, transparent);
		font-size: 14px;
		line-height: 1;
		font-weight: 500;
		color: var(--color-rich);
		white-space: nowrap;
	}
	.end .tile {
		border-radius: 0 8px 8px 0;
	}
	.end .tile.rec {
		border-radius: 8px 0 0 8px;
		background: #fff;
	}
	/* What a step puts on the wire, as badges (the figures' chip, routes/layout.css), since late on 2026-12-02 at
	   the user's word; they were bare lines of a diff in the mono. What Iframely adds, the lines with a plus: the
	   chip as it is, blue on light blue, one under another as lines are. The signals, the site's own, with no
	   mark: the same chip in white with a hairline round it, in a row that wraps. */
	.diff {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 6px;
		margin-top: 16px;
	}
	/* (rounded, with more room in them and between them than the kit's chip has: "use rounded badges, add a bit of
	   air", the user's) */
	.diff .fig-chip {
		max-width: 100%;
		padding: 6px 10px;
		border-radius: 999px;
		/* (a pixel over the kit's 11px, at the user's word) */
		font-size: 12px;
		overflow: hidden;
		text-overflow: ellipsis;
	}
	.diff .same {
		background: #fff;
		box-shadow: 0 0 0 1px rgb(0 0 0 / 0.1);
		color: var(--color-mute);
	}
	.diff.two {
		flex-flow: row wrap;
		/* (its lines keep together at the top when the row it lies in is taller than they are) */
		align-content: flex-start;
		gap: 8px;
	}
	.row {
		display: contents;
	}
	/* (from lg the third column has room for the widest of the three rows, and the signals are three lines of
	   badges, each beside a line of the other steps' badges: the user's, "make white badges take 3 lines") */
	@media (min-width: 1024px) {
		.diff.two {
			flex-flow: column nowrap;
			gap: 6px;
		}
		.row {
			display: flex;
			gap: 8px;
		}
	}
	@media (min-width: 768px) {
		/* the line lies across the page: three columns, a tile at the start of each, the line through the tiles'
		   middles, the filled tile at its end */
		/* (the last column is about twice as wide as the other two: it has the longest text and the eight signals.
		   It is the page's right half exactly, half the width less half the block head's 64px gap, so that it starts
		   where the block's tagline does over it: the user's, 2026-12-02. As 1fr 1fr 2fr it started 32px to the
		   right of the tagline.) */
		.line {
			grid-template-columns: minmax(0, 1fr) minmax(0, 1fr) calc(50% - 32px);
			gap: 0 64px;
			margin: 0;
			padding: 0;
		}
		.line::before {
			top: 16px;
			right: 0;
			bottom: auto;
			width: auto;
			height: 1px;
			transform-origin: left;
		}
		/* (A step's four parts, its tile, heading, text and badges, lie on rows that the three steps share, so the
		   badges start on one line whatever the number of lines the texts take: the user's, 2026-12-02.) */
		.stop:not(.end) {
			display: grid;
			grid-template-rows: subgrid;
			grid-row: span 4;
			align-content: start;
		}
		/* (the last tile stands at the line's right end, out of the columns; the line runs into it with no arrow's
		   head) */
		.end {
			position: absolute;
			top: 0;
			right: 0;
		}
		.ends {
			position: static;
		}
		.tile {
			position: relative;
			top: 0;
			left: 0;
		}
		/* coming into view: the line draws itself, then the three appear one after another (the timeline's) */
		@media (prefers-reduced-motion: no-preference) {
			.line::before {
				transform: scaleX(0);
				transition: transform 1.2s cubic-bezier(0.3, 0, 0.2, 1);
			}
			.line.seen::before {
				transform: none;
			}
			.stop {
				opacity: 0;
				transition: opacity 0.4s ease-out calc(0.15s + var(--i) * 0.25s);
			}
			.line.seen .stop {
				opacity: 1;
			}
			/* (the end's tiles come in white and grey, as a step's tile, at 0.9s with their stop; the line is drawn
			   by 1.2s, and then they take their blue, the record first and the data a moment after) */
			.end .tile {
				transition:
					background-color 0.5s ease-out 1.4s,
					box-shadow 0.5s ease-out 1.4s,
					color 0.5s ease-out 1.4s;
			}
			.end .tile.rec {
				transition-delay: 1.2s;
			}
			.line:not(.seen) .end .tile {
				background: #fff;
				box-shadow: 0 0 0 1px rgb(0 0 0 / 0.1);
				color: var(--color-mute);
			}
		}
	}
</style>

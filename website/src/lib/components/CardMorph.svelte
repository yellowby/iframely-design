<script lang="ts" module>
	// The looks of each item of the list the card may be the scene of (see `look`, below): a ready-made card; its
	// sizes and themes; two customers' own styles, a newspaper's and a poster (they were one style, light and
	// dark, until 2026-12-01); a video's.
	// (The poster was taken out for a few minutes on 2026-12-01 and put back.)
	// The ready-made card's second look is the same card in a wider place (`wide`): it fills the width it is given,
	// its picture is cut anew for it ("optimized for each screen", the copy) and its words run on. The list's only,
	// as the poster.
	type Look = { dark?: boolean; compact?: boolean; brand?: boolean; poster?: boolean; video?: boolean; wide?: boolean };
	const LOOKS: Look[][] = [
		[{}, { wide: true }],
		[{ compact: true }, { compact: true, dark: true }, { dark: true }],
		[{ brand: true }, { poster: true }],
		[{ video: true }, { video: true, compact: true }]
	];
	// every look is shown as long as any other, STEP ms (it was 2400)
	const STEP = 3000;
	// How long each item of the list has its turn, in seconds: as long as its looks take, once through. So every
	// look of the block is on for the same time, and the list moves on as the item's last look ends, not in the
	// middle of one. (Until 2026-12-01 every item had 9s, whatever its looks: the last one shown was cut short.)
	export const lookTurns = LOOKS.map((l) => (l.length * STEP) / 1000);
</script>

<script lang="ts">
	// The figure of /preview-api's block 04 ("Beautiful by default, yours by design"): ONE card on grey paper, which
	// turns from one of its looks into another: light or dark, large or compact, an article's card or a video's
	// (a play button on its picture), plain or in a customer's own style (its edge, its corners, its type, its
	// play button; black and white, a newspaper's). Nothing is swapped: the same photograph, site and
	// title move and are recoloured, so the change is seen as one card changing.
	// It turns by itself, one thing at a time (every STEP ms: dark, compact, light again, the play button, the
	// brand's style, large again, no button, plain again, and round); not out of view, nor while the pointer is on
	// it, nor with reduced motion.
	// (Until 2026-12-01 one small grey line under it said which look it was: "large · light", "compact · light ·
	// video · your brand". The list beside it says that now.)
	// (For a part of 2026-12-01 it stood straight on the page with no paper, and the brand was a warm one, cream
	// and rust.)
	// What is in the card is made up: a magazine, "Tidewater Journal", with a drawn site icon, and its article. The
	// photograph is a real one, from Unsplash (free to use under the Unsplash License, no credit asked): the Pigeon
	// Point lighthouse in fog, unsplash.com/photos/white-lighthouse-on-rocky-cliff-PZZ31takeSU, cut a little at its
	// top and foot (assets/cards/lighthouse.avif, 960×550).
	// (2026-12-01. Earlier the same day it lay on grey paper, its picture a drawing in flat greys, two grey bars for
	// its description, and under it three switches to press: Dark theme, Compact, Your brand. Before that: a sheet
	// of four samples, components/CardShapes.svelte, and one card under two rows of switches,
	// components/CardWorkbench.svelte; both gone.)
	import { onMount } from 'svelte';
	import photo from '../assets/cards/lighthouse.avif';

	// look: when the card is the scene of a list that takes turns (components/CustomizeList.svelte; /preview-api's
	// Cards block since 2026-12-01), the place of the item shown. The card then does not turn by itself: it plays
	// that item's looks, one every STEP ms, round and round until the next item's turn (it stayed in the last one
	// for an hour). Without it (-1) it turns round and round through all of them, as said above.
	let { look: item = -1 }: { look?: number } = $props();

	let dark = $state(false);
	let compact = $state(false);
	let brand = $state(false);
	let video = $state(false);

	let wide = $state(false);
	let poster = $state(false);
	const wear = (l: Look) => {
		wide = !!l.wide;
		poster = !!l.poster;
		dark = !!l.dark;
		compact = !!l.compact;
		brand = !!l.brand;
		video = !!l.video;
	};
	$effect(() => {
		if (item < 0) return;
		const looks = LOOKS[item] ?? LOOKS[0];
		wear(looks[0]);
		// (not out of view: the list's turn waits there too, so the two start together when the block comes in)
		if (!seen || looks.length < 2 || matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		// round and round within the item, so the card goes on turning while the list is held on it (the pointer on
		// the block stops the list's turns, not the card's)
		let n = 0;
		const t = setInterval(() => wear(looks[(n = (n + 1) % looks.length)]), STEP);
		return () => clearInterval(t);
	});

	const TURNS = [
		() => (dark = true),
		() => (compact = true),
		() => (dark = false),
		() => (video = true),
		() => (brand = true),
		() => (compact = false),
		() => (video = false),
		() => (brand = false)
	];
	let turn = 0;

	// the card is drawn in px, WIDE at its widest (compact); on a narrower paper all of it is scaled down
	const WIDE = 380;
	let box: HTMLDivElement;
	let stage: HTMLDivElement;
	let seen = $state(false);
	let held = $state(false);
	let scale = $state(1);
	onMount(() => {
		const io = new IntersectionObserver((es) => (seen = es[0].isIntersecting), { threshold: 0.35 });
		io.observe(box);
		const ro = new ResizeObserver(() => (scale = Math.min(1, stage.clientWidth / WIDE)));
		ro.observe(stage);
		return () => {
			io.disconnect();
			ro.disconnect();
		};
	});
	$effect(() => {
		if (item >= 0 || !seen || held || matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		const t = setInterval(() => {
			TURNS[turn]();
			turn = (turn + 1) % TURNS.length;
		}, STEP);
		return () => clearInterval(t);
	});
</script>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
	bind:this={box}
	class="fig-paper flex h-full flex-col items-center justify-center p-4 sm:p-6"
	style="--s:{scale}"
	aria-hidden="true"
	onpointerenter={() => (held = true)}
	onpointerleave={() => (held = false)}
>
	<div bind:this={stage} class="stage" class:dark class:compact class:brand class:poster class:video class:wide>
		<div class="card">
			<img class="pic" src={photo} alt="" width="960" height="550" />
			<span class="shade"></span>
			<!-- a video's play button, in the middle of the picture: a white disc, or the brand's colour -->
			<span class="play">
				<svg viewBox="0 0 14 14"><path d="M4.500 2.500v9l7.500-4.500z" /></svg>
			</span>
			<div class="body">
				<p class="site">
					<!-- the site's icon: a wave, white on the sea's dark blue -->
					<svg class="flex-none" width="14" height="14" viewBox="0 0 14 14">
						<rect width="14" height="14" rx="3.500" fill="#1d4f7c" />
						<path d="M2.500 8.200c1.200 0 1.200-2 2.300-2s1.100 2 2.200 2 1.100-2 2.200-2 1.100 2 2.300 2" fill="none" stroke="#fff" stroke-width="1.300" stroke-linecap="round" />
					</svg>
					Tidewater Journal
				</p>
				<!-- (The words run as wide as the card lets them, and break where it makes them: the title is one line in
				     the wide card and two in the others. Until 2026-12-01 the breaks were set, the same lines at every
				     size.) -->
				<p class="title">A keeper's year at the last staffed lighthouse</p>
				<p class="desc">Twelve months of storms, supply boats and silence on a rock six miles offshore.</p>
			</div>
		</div>
	</div>
</div>

<style>
	/* The card's room: as tall as the large card, so nothing about it moves when the card is the compact
	   one. Every measure and colour of the card is a variable set here, so that a look is a set of values and the
	   way from one look to another is eased. Large: the picture over the words. */
	.stage {
		position: relative;
		display: grid;
		place-items: center;
		width: 100%;
		height: calc(300px * var(--s));
		--w: 300px;
		--h: 300px;
		--pw: 300px;
		--ph: 160px;
		--pl: 0px;
		--py: 0px;
		--bx: 0px;
		--by: 160px;
		--px: 16px;
		--pt: 14px;
		--ts: 15px;
		--tm: 10px;
		--r: 8px;
		--bg: #fff;
		--edge: rgb(0 0 0 / 0.1);
		--fg: var(--color-fg);
		--mute: var(--color-mute);
		--site: var(--color-body);
		--pb: 48px;
		--disc: rgb(255 255 255 / 0.94);
		--mark: #171717;
		--move: 0.7s cubic-bezier(0.6, 0, 0.2, 1);
		--tone: 0.45s ease;
	}
	.card {
		position: relative;
		flex: none;
		overflow: hidden;
		width: var(--w);
		height: var(--h);
		border-radius: var(--r);
		background: var(--bg);
		box-shadow:
			0 0 0 1px var(--edge),
			0 8px 24px rgb(0 0 0 / calc(0.06 * var(--drop, 1)));
		scale: var(--s);
		transition:
			width var(--move),
			height var(--move),
			border-radius var(--move),
			background-color var(--tone),
			box-shadow var(--tone);
	}
	/* wide: the large card in a wider place, as wide as the compact one. Its title runs on as one line there, and
	   the line it gives up goes to the picture, 20px taller. The picture is flatter all the same; it is cut nearer
	   its top, to keep the lighthouse's lamp in it. */
	.stage.wide {
		--w: 380px;
		--pw: 380px;
		--ph: 180px;
		--by: 180px;
	}
	.wide .pic {
		object-position: 72% 30%;
	}
	/* compact: the picture as a square at the left, the title beside it, no description */
	/* (for a moment on 2026-12-01 it was wider, 440px, with a 128px picture and a 14px title) */
	.stage.compact {
		--w: 380px;
		--h: 96px;
		--pw: 96px;
		--ph: 96px;
		--bx: 96px;
		--by: 0px;
		--px: 16px;
		--pt: 20px;
		--ts: 13px;
		--tm: 7px;
		--pb: 32px;
	}
	/* dark: a deep grey, not black, and a plain grey (until 2026-12-01 it had a little of the page's blue in it,
	   #23252b) */
	.stage.dark {
		--bg: #262626;
		--edge: rgb(0 0 0 / 0.3);
		--fg: #fff;
		--mute: rgb(255 255 255 / 0.62);
		--site: rgb(255 255 255 / 0.78);
	}
	/* A customer's own style, the first of two: a newspaper's card, black and white only. A thin black line about
	   it and no shadow, square corners, the site's name in small capitals, the title larger and in a serif, the
	   play button black. At the large size the picture stands 12px inside the card, and the words start where it
	   starts.
	   (Until 2026-12-01 the brand shown was ours, the page's blue: a ground with a little of it, the title in the
	   colour, and for an hour the words over the picture. It read as our own card a little off, not as a
	   customer's.) */
	.stage.brand {
		--r: 0px;
		--edge: #111;
		--drop: 0;
		--site: var(--color-fg);
		--disc: #111;
		--mark: #fff;
	}
	.stage.brand:not(.compact) {
		--pl: 12px;
		--py: 12px;
		--pw: 276px;
		--ph: 144px;
		--by: 156px;
		--px: 12px;
		--pt: 12px;
		--ts: 18px;
	}
	.stage.brand.dark {
		--bg: #111;
		--edge: rgb(255 255 255 / 0.8);
		--site: #fff;
		--disc: #fff;
		--mark: #111;
	}
	/* A customer's own style, the second: a poster. The picture is all of the card, the site's name and the title
	   are white on its foot, over a dark fade; no description; round corners. */
	.stage.poster {
		--r: 20px;
		--pw: 300px;
		--ph: 300px;
		--by: 212px;
		--px: 18px;
		--pt: 0px;
		--ts: 17px;
		--tm: 8px;
		--fg: #fff;
		--site: rgb(255 255 255 / 0.88);
	}
	/* the poster's fade: dark at the picture's foot, under the words, gone by its middle */
	.shade {
		position: absolute;
		inset: 0;
		/* (eased, in five stops: with three its upper end showed as a line across the flat grey sky) */
		background: linear-gradient(to top, rgb(0 0 0 / 0.78), rgb(0 0 0 / 0.46) 28%, rgb(0 0 0 / 0.16) 52%, rgb(0 0 0 / 0.04) 68%, rgb(0 0 0 / 0) 84%);
		opacity: 0;
		transition: opacity var(--tone);
	}
	.poster .shade {
		opacity: 1;
	}
	/* (the lighthouse stands right of the photograph's middle: the square of the compact card is cut about it) */
	.pic {
		position: absolute;
		top: var(--py);
		left: var(--pl);
		width: var(--pw);
		height: var(--ph);
		max-width: none;
		object-fit: cover;
		object-position: 72% 50%;
		transition:
			top var(--move),
			left var(--move),
			width var(--move),
			height var(--move),
			object-position var(--move);
	}
	/* the play button: in the middle of the picture, whatever the picture's box is; it comes with a little spring */
	.play {
		position: absolute;
		top: calc(var(--py) + var(--ph) / 2);
		left: calc(var(--pl) + var(--pw) / 2);
		display: grid;
		place-items: center;
		width: var(--pb);
		height: var(--pb);
		border-radius: 999px;
		background: var(--disc);
		box-shadow: 0 2px 10px rgb(0 0 0 / 0.18);
		translate: -50% -50%;
		scale: 0.6;
		opacity: 0;
		transition:
			top var(--move),
			left var(--move),
			width var(--move),
			height var(--move),
			background-color var(--tone),
			opacity 0.3s ease,
			scale 0.4s cubic-bezier(0.3, 1.4, 0.5, 1);
	}
	.video .play {
		scale: 1;
		opacity: 1;
	}
	.play svg {
		width: 42%;
		height: 42%;
		fill: var(--mark);
		transition: fill var(--tone);
	}
	.body {
		position: absolute;
		top: var(--by);
		left: var(--bx);
		/* as wide as the card is, right of the picture if the picture is beside it */
		width: calc(var(--w) - var(--bx));
		padding: var(--pt) var(--px) 0;
		transition:
			top var(--move),
			left var(--move),
			width var(--move),
			padding var(--move);
	}
	.site {
		display: flex;
		align-items: center;
		gap: 7px;
		font-size: 12px;
		line-height: 14px;
		font-weight: 500;
		color: var(--site);
		transition: color var(--tone);
	}
	.title {
		margin-top: var(--tm);
		font-size: var(--ts);
		line-height: 1.35;
		font-weight: 500;
		color: var(--fg);
		text-wrap: pretty;
		transition:
			font-size var(--move),
			margin var(--move),
			color var(--tone);
	}
	.brand .title {
		font-family: ui-serif, Georgia, 'Times New Roman', serif;
		font-weight: 400;
		letter-spacing: -0.01em;
	}
	.brand .site {
		font:
			500 10px/14px var(--ff-mono),
			ui-monospace,
			monospace;
		letter-spacing: 0.08em;
		text-transform: uppercase;
	}
	.desc {
		margin-top: 6px;
		font-size: 13px;
		line-height: 1.45;
		color: var(--mute);
		text-wrap: pretty;
		transition:
			opacity 0.3s ease 0.35s,
			color var(--tone);
	}
	.compact .desc,
	.poster .desc {
		opacity: 0;
		transition-delay: 0s;
	}
	@media (prefers-reduced-motion: reduce) {
		.card,
		.card * {
			transition: none;
		}
	}
</style>

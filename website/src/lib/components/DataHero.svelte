<script lang="ts">
	// The hero scene of /data-api, under the copy and as wide as the page, in the manner of /preview-api's and
	// /embeds's (components/AppsUnfurl.svelte, EmbedWallHero.svelte): windows side by side with what is in them
	// written out, and grey dashed measures in the gaps saying what each is.
	// One shared link, two ways. On the left what a person sees: the link's preview card, alone (the Preview API).
	// On the right what a system receives for the same link (the Data API): the request in the window's bar, with
	// its processing mode, the structured answer and, from lg, the page's full text as Markdown beside it.
	// (Until 2026-12-02 the link stood over the two as a pill, with a forked line down to each and a pulse running
	// to the data: components/TwoWays.svelte. The card was drawn in greys, and the sample was Wikipedia's article
	// on oEmbed.)
	// What is in the windows is made up, and is this scene's own (since the evening of 2026-12-02; the user's rule:
	// a sample is not used twice, on a page or between pages. Until then it was /preview-api's lighthouse article):
	// a magazine, "Parallax", and its article on a town's old observatory, "Aldermoor"; the place, the author and
	// the article's text are made up too. The photograph is a real one, from Unsplash (free to use under the
	// Unsplash License, no credit asked): assets/cards/dome.avif.
	// The answer's field names are the docs' (meta, links, entities, excerpt, fulltext, access); its values are a
	// drawing, shortened, not a captured response.
	// The blue: the request's mode, in the bar and in the answer, and a window's measures while the pointer is on it.
	import Json from './Json.svelte';
	import photo from '../assets/cards/dome.avif';

	// the answer, for the narrow window under lg
	// (written as JSON5, the page's way since 2026-12-02: keys without quotes, but for the one that is not a name)
	// (meta and links have a line each since 2026-12-03, the user's: they were two on one line, the only fields of
	// the six that did not start a line)
	const DATA = `meta: { … },
links: { … },
entities: { article: { … } },
excerpt: { snippet: "The copper dome…" },
fulltext: "# A hundred years…",
access: { decision: { … }, … }`;
	// and with its parts open, from lg
	// (the excerpt is one line since late on 2026-12-02, so that "access" is three lines higher and its first lines
	// are clear of the fade at the window's foot: the user's, "move access a bit higher")
	// (and so that the line links took does not push "access" down again, the article is one line, OURS: its
	// author, and the rest as three dots. It was four lines, with its headline, which the full text's line under it
	// and the Markdown beside it say too. "access" is a line higher than it was.)
	const DATA_WIDE = `meta: { … },
links: { … },
entities: {
  article: { author: "Nora Lindqvist", … }
},
excerpt: { snippet: "The copper dome…", … },
fulltext: "# A hundred years under the…",
access: {
  requested: { modes: [⟪"assist"⟫] },
  signals: { "robots.txt": { … }, … },
  decision: {
    excerpt: { allowed: true, … },
    fulltext: { allowed: true, … }
  }
}`;

	// (⟪…⟫, since 2026-12-03: the mode that was declared is a blue pill, as in block 04's record (Json's marked
	// values); the bar over it has the same word in the blue. It is what the user kept of a try that also had the
	// answer's six fields in the blue, as block 02's, and the two verdicts on a light blue band, as block 04's:
	// "drop it, apply only assist mode badge".)
</script>

<div class="ways" aria-hidden="true">
	<!-- 1, the card a person sees, and no more: as tall as the data's window, its picture taking the room that is
	     left over its words. (For an hour on 2026-12-02 the card stood in a chat's window, under the message the
	     link came in, with a second message asking an assistant about it: the user wanted the card alone.) -->
	<div class="cell">
		<div class="win fig-win flex h-full flex-col">
			<img class="block min-h-44 w-full grow basis-0 bg-[#8d8d8d] object-cover object-[50%_82%]" src={photo} alt="" width="960" height="640" />
			<div class="flex-none px-5 pt-4 pb-5">
				<p class="site">
					<!-- the site's icon: two dots a little apart, a star seen from two places, white on near-black -->
					<svg class="flex-none" width="14" height="14" viewBox="0 0 14 14">
						<rect width="14" height="14" rx="3.500" fill="#1c1c22" />
						<circle cx="5.200" cy="8.300" r="1.900" fill="#fff" />
						<circle cx="9.400" cy="5.300" r="1.100" fill="#fff" opacity="0.7" />
					</svg>
					Parallax
				</p>
				<p class="mt-2.5 text-[16px] leading-[1.35] font-medium text-fg">A hundred years under the Aldermoor dome</p>
				<p class="mt-1.5 text-[13px] leading-[1.45] text-pretty text-mute">The copper dome above the town has opened on almost every clear night since 1926.</p>
			</div>
		</div>
		<!-- (the measures name each block by its API and what it is, since late on 2026-12-02: the user did not want
		     "a person sees · preview card" and "a system receives · data for its mode") -->
		<!-- (all the measures are in lower case, API names and formats too: the user's, and as the other heroes' are) -->
		<!-- (over the card its API only; what it is, "card", is under it since the user moved it there, in place of
		     our "html") -->
		<!-- (and no API's name in a measure, either window's: the user's. "link preview" is OUR WORDING for theirs,
		     "something more neutral, api free"; it was "preview api".) -->
		<div class="dim top"><span>link preview</span></div>
		<!-- Measures under the windows too (the user's, late on 2026-12-02): one under the card, two under the data's
		     window, a pane each. They name the three formats: what the card is made of, and the two panes. (So the
		     panes' own names, in their top corners, went: they would say the same twice.) -->
		<div class="dim bottom"><span>card</span></div>
		<div class="dim right next"><span>same link · two ways</span></div>
	</div>

	<!-- 2, what a system receives: the request with its mode, the answer, the full text -->
	<div class="cell">
		<!-- (from lg the window has a height of its own, 360px, and the row with it: the answer is longer than that,
		     and is cut at the window's foot under a fade, as the full text beside it) -->
		<div class="win fig-win flex h-full flex-col lg:h-[360px]">
			<div class="fig-bar">
				<span class="rounded-sm bg-rich/10 px-1.5 py-[3px] text-[11px] font-semibold text-rich">GET</span>
				<!-- (the link itself is three dots, at the user's word: it was "parallax.example/…", and under lg it pushed
				     the mode out of the bar) -->
				<span class="truncate">iframe.ly/api/data<span class="text-mute">?url=…&amp;mode=</span><b class="font-medium text-rich">assist</b></span>
				<span class="ml-auto flex flex-none items-center gap-1.5 text-mute max-sm:hidden"><i class="size-1.5 rounded-full bg-rich"></i>200 OK</span>
			</div>
			<div class="grid min-h-0 grow lg:grid-cols-2 lg:grid-rows-[minmax(0,1fr)]">
				<!-- the answer's parts -->
				<div class="data min-w-0">
					<Json json5 code={DATA} class="lg:hidden" />
					<!-- (The panes had names in their top corners: "structured data" and "full text, as Markdown", then
					     "JSON" and "Markdown". They are the measures under the window now.) -->
					<Json json5 code={DATA_WIDE} class="max-lg:hidden" />
				</div>
				<!-- the page's full text: it fills the pane and fades out at the foot, and never makes the window taller -->
				<div class="full relative border-l border-black/7 max-lg:hidden">
					<div class="md absolute inset-0">
						<div class="text">
							<p><b># A hundred years under the Aldermoor dome</b></p>
							<p>The copper dome above the town has opened on almost every clear night since 1926.</p>
							<p>The telescope is older than the building. It came by rail in eleven crates, and two of them were lost for a year.</p>
							<p><b>## The log</b></p>
							<p>Every night has a line in the log: the hour, the wind, and who held the key.</p>
							<p>On cloudy nights the line says so, and nothing more.</p>
							<p><b>## The rota</b></p>
							<p>Nine volunteers share the nights now, and the youngest of them is sixteen.</p>
						</div>
					</div>
				</div>
			</div>
		</div>
		<!-- (Over the window, what the answer holds: the page's data and the access decision. The user's direction,
		     "something with data and access decision"; the words are OURS. It was "json and full text" while there
		     were no measures under the window: the formats are named there now. And "data and access decision" for
		     some minutes: "data" twice in one measure, the user's catch.) -->
		<!-- (without "data api ·" before it since a little later: the user's) -->
		<!-- (and then the user's own words for it, in place of our "content and access decision") -->
		<div class="dim top"><span>url data · access decision</span></div>
		<!-- (two under this window from lg, where it has two panes; under lg it has the answer only, and one measure) -->
		<div class="dim bottom one"><span>json</span></div>
		<div class="dim bottom two"><span>markdown</span></div>
	</div>
</div>

<style>
	/* two windows in a row, the data's the wider, with a gap wide enough to carry a measure and the same room over
	   the row */
	.ways {
		display: grid;
		gap: 28px;
		padding: 28px 0;
	}
	@media (min-width: 768px) {
		.ways {
			grid-template-columns: 2fr 3fr;
		}
	}
	@media (min-width: 1024px) {
		.ways {
			grid-template-columns: 1fr 2fr;
		}
	}
	.cell {
		position: relative;
		min-width: 0;
	}
	/* The pointer on a window: its own measures are in the blue, and the other window steps back (as on /embeds and
	   /preview-api). */
	.win {
		transition:
			opacity 0.2s,
			box-shadow 0.2s;
	}
	/* A measure, /embeds's (components/EmbedWallHero.svelte, AppsUnfurl.svelte): 14px thick, in the middle of the 28px
	   over its window. Two dashed lines run from the window's corners to the words, each closed by a tick. */
	.dim {
		--gap: 3px;
		--line: currentColor 0 3px, transparent 3px calc(3px + var(--gap));
		position: absolute;
		right: 0;
		left: 0;
		display: flex;
		align-items: center;
		justify-content: center;
		height: 14px;
		color: #b2b2b7;
		/* (11px, at the user's word: it was 10px, as the other heroes' measures were; they are 11px too now) */
		font:
			11px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		white-space: nowrap;
		pointer-events: none;
		transition:
			color 0.2s,
			opacity 0.2s;
	}
	.dim.top {
		top: -21px;
	}
	.dim::before,
	.dim::after {
		content: '';
		flex: 1;
		height: 8px;
		opacity: 0.45;
		background: repeating-linear-gradient(90deg, var(--line)) center / 100% 1px no-repeat;
	}
	.dim.bottom {
		bottom: -21px;
	}
	.dim.top::before,
	.dim.bottom::before {
		border-left: 1px solid;
	}
	.dim.top::after,
	.dim.bottom::after {
		border-right: 1px solid;
	}
	/* the data's window has two under it from lg, a pane each, with a small gap between them under the line between
	   the panes (the user's: at first they met there, tick on tick) */
	.dim.two {
		display: none;
	}
	@media (min-width: 1024px) {
		.dim.one {
			right: calc(50% + 6px);
		}
		.dim.two {
			left: calc(50% + 6px);
			display: flex;
		}
	}
	.dim span {
		padding: 0 8px;
	}
	/* the measure in the gap between the two windows: it stands, as tall as its window, and reads from the foot up */
	.dim.right {
		top: 0;
		right: -21px;
		bottom: 0;
		left: auto;
		width: 14px;
		height: auto;
		flex-direction: column;
	}
	.dim.right::before,
	.dim.right::after {
		width: 8px;
		height: auto;
		background: repeating-linear-gradient(var(--line)) center / 1px 100% no-repeat;
	}
	.dim.right::before {
		border-top: 1px solid;
	}
	.dim.right::after {
		border-bottom: 1px solid;
	}
	.dim.right span {
		padding: 8px 0;
		writing-mode: vertical-rl;
		rotate: 180deg;
	}
	@media (hover: hover) {
		.cell:hover .dim {
			--gap: 0px;
			color: var(--color-rich);
		}
		.ways:has(.cell:hover) .cell:not(:hover) .win {
			opacity: 0.6;
			box-shadow:
				0 0 0 1px transparent,
				0 8px 24px transparent;
		}
		.ways:has(.cell:hover) .cell:not(:hover) .dim {
			opacity: 0.3;
		}
		/* The two under the data's window are a pane's each (the user's: "highlight respectively"): with the pointer
		   on a pane, the other pane's measure stays grey. On the window's bar, which is both panes', both are blue. */
		.cell:has(.full:hover) .dim.one,
		.cell:has(.data:hover) .dim.two {
			--gap: 3px;
			color: #b2b2b7;
		}
		/* (the measure in the gap is both windows': it is blue with either) */
		.ways .cell:has(+ .cell:hover) .dim.next {
			--gap: 0px;
			color: var(--color-rich);
			opacity: 1;
		}
	}
	/* a phone: the windows one under the other, 12px apart, with no room for measures */
	@media (max-width: 767.98px) {
		.ways {
			gap: 12px;
			padding: 0;
		}
		.dim {
			display: none;
		}
	}
	/* the card's site: its icon and its name */
	.site {
		display: flex;
		align-items: center;
		gap: 7px;
		font-size: 12px;
		line-height: 14px;
		font-weight: 500;
		color: var(--color-mute);
	}
	/* the Markdown: the figures' mono, in the copy's grey, its headings in black; cut at the pane's foot under a fade */
	.md {
		overflow: hidden;
		mask-image: linear-gradient(#000 calc(100% - 72px), #0000 calc(100% - 12px));
	}
	/* (and so is the answer, from lg, where the window has its own height) */
	@media (min-width: 1024px) {
		.data {
			overflow: hidden;
			mask-image: linear-gradient(#000 calc(100% - 72px), #0000 calc(100% - 12px));
		}
	}
	.md .text {
		padding: 16px 16px 0;
		font:
			12px/1.75 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-mute);
	}
	.md .text p:nth-child(n + 2) {
		margin-top: 21px;
	}
	.md b {
		font-weight: 500;
		color: var(--color-fg);
	}
	@media (prefers-reduced-motion: reduce) {
		.win,
		.dim {
			transition: none;
		}
	}
</style>

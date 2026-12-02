<script lang="ts">
	// The hero scene of /data-api, under the copy and as wide as the page (as the wall of embeds is on /embeds): one
	// shared link going two ways. On the left a person sees a preview card (the Preview API); on the right a system
	// receives clean data, labelled with its processing mode (the Data API): the structured answer and, from lg, the
	// page's full text as Markdown beside it.
	// The link is on top, as it was shared; a line forks from it to the two. The Data API's way is the page's: its
	// line is blue, with a pulse running down it, and its window is the larger; the preview's way is grey.
	// The link is the page's own sample (the quick start's request and the answer in "What you get"): Wikipedia's
	// article on oEmbed. The card, the data and the text are drawings of its answer, shortened.
	// (Until 2026-11-30 the scene was a narrow figure in a column beside the copy, without the Markdown.)
	import Json from './Json.svelte';

	// the answer in six lines, for the narrow window under lg
	const DATA = `"meta":     { "title": "oEmbed", … },
"links":    { "thumbnail": [ … ] },
"entities": { "article": { … } },
"excerpt":  { "snippet": "oEmbed is…" },
"fulltext": "# oEmbed\\n\\noEmbed is…",
"access":   { … }`;
	// and with the first of its parts open, from lg
	const DATA_WIDE = `"meta": {
  "title": "oEmbed",
  "site": "Wikipedia", …
},
"links": { "thumbnail": [ … ], … },
"entities": { "article": { … } },
"excerpt": { "snippet": "oEmbed is…" },
"fulltext": "# oEmbed\\n\\noEmbed is…",
"access": { "decision": { … }, … }`;
</script>

<!-- The fork: from the link down to the middle of each column (a and b, in hundredths of the width).
     The pulse is the blue line once more, in full blue, seen through a soft window 6% of the width wide that runs
     from the link to the data's column (--to: where the window's left edge ends, as a mask position).
     (It was a dash running along the line: the drawing is stretched to the scene's width, and a dash's length does
     not stretch with it, so at this width there were three.) -->
{#snippet fork(a: number, b: number, cls: string)}
	<div class="fork {cls}" style="--to:{((b - 3) / 0.94).toFixed(1)}%">
		<svg viewBox="0 0 100 44" preserveAspectRatio="none" fill="none">
			<path class="grey" d="M50 0C50 26 {a} 18 {a} 44" />
			<path class="blue" d="M50 0C50 26 {b} 18 {b} 44" />
		</svg>
		<svg class="pulse" viewBox="0 0 100 44" preserveAspectRatio="none" fill="none">
			<path d="M50 0C50 26 {b} 18 {b} 44" />
		</svg>
	</div>
{/snippet}

<div class="w-full" aria-hidden="true">
	<!-- the link, as it was shared -->
	<p class="link mx-auto"><span class="text-mute">https://</span>en.wikipedia.org/wiki/OEmbed</p>
	<!-- the columns are two fifths and three fifths of the width under lg, a third and two thirds from lg -->
	{@render fork(19.5, 70.8, 'lg:hidden')}
	{@render fork(16.4, 67.1, 'max-lg:hidden')}
	<!-- (the two windows are one height: the shorter one's last part takes the room that is left) -->
	<div class="grid grid-cols-[2fr_3fr] gap-4 lg:grid-cols-[1fr_2fr]">
		<!-- a person sees a card -->
		<div class="flex min-w-0 flex-col">
			<p class="fig-mono mb-2.5 text-center">a person sees</p>
			<div class="fig-win grow">
				<svg class="block aspect-[16/9] w-full bg-[#ededee] lg:aspect-[2/1]" viewBox="0 0 160 100" preserveAspectRatio="xMidYMid slice">
					<!-- a page with an embed set into it: the article's subject -->
					<rect x="44" y="18" width="72" height="92" rx="4" fill="#fff" fill-opacity=".8" />
					<path d="M54 30h36M54 38h52M54 82h52M54 90h30" stroke="#d6d6da" stroke-width="3" stroke-linecap="round" />
					<rect x="54" y="47" width="52" height="27" rx="2" fill="#dcdce0" />
					<path d="M77 55v11l9-5.500z" fill="#fff" />
				</svg>
				<div class="px-3 pt-3 pb-3.5 lg:px-4 lg:pt-4">
					<p class="fig-mono">Wikipedia</p>
					<p class="mt-2 text-[13px] leading-[1.3] font-medium text-fg lg:text-[15px]">oEmbed</p>
					<div class="mt-2 h-1.5 rounded-full bg-black/10"></div>
					<div class="mt-1.5 h-1.5 w-[62%] rounded-full bg-black/10"></div>
				</div>
			</div>
			<p class="fig-mono mt-3 text-center">Preview API</p>
		</div>
		<!-- a system receives data, labelled with its processing mode -->
		<div class="flex min-w-0 flex-col">
			<p class="fig-mono mb-2.5 text-center text-rich!">a system receives</p>
			<div class="fig-win flex grow flex-col">
				<div class="fig-bar">mode<span class="fig-chip">Search</span><span class="ml-auto flex items-center gap-1.5 text-mute max-sm:hidden"><i class="size-1.5 rounded-full bg-rich"></i>200 OK</span></div>
				<div class="grid grow lg:grid-cols-2">
					<!-- the answer's parts -->
					<div class="min-w-0">
						<Json code={DATA} class="lg:hidden" />
						<p class="pane max-lg:hidden">structured data</p>
						<Json code={DATA_WIDE} class="max-lg:hidden pt-2!" />
					</div>
					<!-- the page's full text: it fills the pane and fades out at the foot, and never makes the window taller -->
					<div class="relative border-l border-black/7 max-lg:hidden">
						<div class="md absolute inset-0">
							<p class="pane">full text, as Markdown</p>
							<div class="text">
								<p><b># oEmbed</b></p>
								<p>oEmbed is an open format designed to allow embedding content from a website into another page. This content is of the types photo, video, link or rich.</p>
								<p>An oEmbed exchange occurs between a consumer and a provider. A consumer wishes to show an embedded representation of a third-party resource on their own website, such as a photo or an embedded video.</p>
							</div>
						</div>
					</div>
				</div>
			</div>
			<p class="fig-mono mt-3 text-center text-rich!">Data API</p>
		</div>
	</div>
</div>

<style>
	.link {
		width: fit-content;
		max-width: 100%;
		padding: 9px 14px;
		overflow: hidden;
		border-radius: 999px;
		background: #fff;
		box-shadow:
			0 0 0 1px rgb(0 0 0 / 0.1),
			0 4px 12px rgb(0 0 0 / calc(0.05 * var(--drop, 1)));
		font:
			12px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-fg);
		text-overflow: ellipsis;
		white-space: nowrap;
	}
	.fork {
		position: relative;
		height: 56px;
		margin-bottom: 6px;
	}
	.fork svg {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
	}
	.fork path {
		vector-effect: non-scaling-stroke;
		stroke-width: 1px;
	}
	.fork .grey {
		stroke: rgb(0 0 0 / 0.18);
	}
	.fork .blue {
		stroke: color-mix(in srgb, var(--color-rich) 45%, transparent);
	}
	/* the pulse: a short piece of the blue line, in full blue, running from the link to the data, again and again */
	.fork .pulse {
		mask: linear-gradient(90deg, #0000, #000 50%, #0000) 50% 0 / 6% 100% no-repeat;
		animation: pulse 2.8s cubic-bezier(0.5, 0, 0.5, 1) infinite;
	}
	.fork .pulse path {
		stroke: var(--color-rich);
		stroke-width: 2px;
	}
	@keyframes pulse {
		0% {
			opacity: 0;
		}
		12%,
		85% {
			opacity: 1;
		}
		100% {
			mask-position: var(--to) 0;
			opacity: 0;
		}
	}
	/* a pane's name, over it */
	.pane {
		padding: 14px 16px 0;
		font:
			11px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-soft);
	}
	/* the Markdown: the figures' mono, in the copy's grey, its heading in black; cut at the pane's foot under a fade */
	.md {
		overflow: hidden;
		mask-image: linear-gradient(#000 calc(100% - 72px), #0000 calc(100% - 12px));
	}
	.md .text {
		padding: 8px 16px 0;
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
		.fork .pulse {
			display: none;
		}
	}
</style>

<script lang="ts">
	// The figure of /data-api's block 02 ("The Data API takes the Preview API further"): the four kinds of content as
	// a list on the left, straight on the page, and the shortened answer on the right, in a window on grey paper.
	// The answer is set as a diff of the Preview API's: the lines you know from previews are plain, the lines the
	// Data API adds have a blue + before them. Pointing at a kind (or moving the keyboard's focus to it) lays a light
	// blue band over its lines in the answer.
	// The answer follows the documented shape (iframely.com/docs/data-api, as the marketing demo has it), shortened.
	import Json from './Json.svelte';

	// items: a kind's title and text (the copy's words); KEYS: its fields in the answer, and its group of lines
	let { items }: { items: string[][] } = $props();
	const KEYS = [
		['meta, links', 'preview'],
		['entities', 'entities'],
		['excerpt', 'excerpt'],
		['fulltext', 'fulltext']
	];

	// the answer, and each line's group
	const LINES: [string, string?][] = [
		['{'],
		['  "url": "https://en.wikipedia.org/wiki/OEmbed",'],
		['  "meta": {', 'preview'],
		['    "title": "oEmbed", "site": "Wikipedia", …', 'preview'],
		['  },', 'preview'],
		['  "links": { "thumbnail": [ … ], "icon": [ … ] },', 'preview'],
		['  "entities": {', 'entities'],
		['    "article": { "@type": "Article", … }', 'entities'],
		['  },', 'entities'],
		['  "excerpt": {', 'excerpt'],
		['    "snippet": "oEmbed is an open format…",', 'excerpt'],
		['    "hyperlinks": [ … ]', 'excerpt'],
		['  },', 'excerpt'],
		['  "fulltext": "# oEmbed\\n\\noEmbed is an open…",', 'fulltext'],
		['  "access": { … }'],
		['}']
	];
	const code = LINES.map((l) => l[0]).join('\n');
	const groups = LINES.map((l) => l[1]);

	let hot = $state('');
</script>

<div class="grid gap-x-16 gap-y-8 lg:grid-cols-2">
	<ul class="self-center">
		{#each items as [title, text], i (title)}
			<!-- svelte-ignore a11y_no_noninteractive_tabindex, a11y_no_noninteractive_element_interactions -->
			<li
				class="kind"
				class:hot={hot === KEYS[i][1]}
				tabindex="0"
				onpointerenter={() => (hot = KEYS[i][1])}
				onpointerleave={() => (hot = '')}
				onfocus={() => (hot = KEYS[i][1])}
				onblur={() => (hot = '')}
			>
				<h3 class="flex flex-wrap items-center gap-x-3 gap-y-1 text-[18px] leading-[1.35] font-medium text-fg">
					{title}<span class="fig-chip" class:grey={i === 0}>{i ? '+ ' : ''}{KEYS[i][0]}</span>
				</h3>
				<p class="t-small mt-1.5 text-[15px]! text-pretty text-mute">{text}</p>
			</li>
		{/each}
	</ul>

	<div class="fig-paper p-4 sm:p-6 lg:-ml-6">
		<div class="fig-win">
			<div class="fig-bar">Response (shortened)<span class="ml-auto flex items-center gap-1.5 pl-3 text-mute"><i class="size-1.5 rounded-full bg-rich"></i>200 OK</span></div>
			<Json {code} {groups} {hot} plus={['entities', 'excerpt', 'fulltext']} gutter />
		</div>
	</div>
</div>

<style>
	/* a kind with its text: pointing at it marks its lines in the answer, and the kind itself with a rule at its left */
	.kind {
		position: relative;
		padding: 14px 0 14px 24px;
		outline: none;
	}
	.kind::before {
		position: absolute;
		top: 12px;
		bottom: 12px;
		left: 0;
		width: 2px;
		background: rgb(0 0 0 / 0.07);
		content: '';
		transition: background-color 0.15s;
	}
	.kind.hot::before {
		background: var(--color-rich);
	}
	.kind:focus-visible {
		outline: 2px solid var(--color-rich);
		outline-offset: 2px;
		border-radius: 4px;
	}
</style>

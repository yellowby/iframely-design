<script lang="ts">
	// The figure of /data-api's block 04 ("Every result explains itself"): the record, the answer's `access` object,
	// as a slip to keep: a window on grey paper whose foot is torn off in teeth, as a receipt's.
	// Its three parts each have a note over them in the page's blue, in the text's own words: the processing mode
	// you declared, the signals found for the page, what was allowed and why. The two verdicts lie on a light blue band.
	// The record is the marketing demo's sample (a Search request for Wikipedia's article on oEmbed, shortened): built
	// from the docs' field names, not a captured response.
	import Json from './Json.svelte';

	const LINES: [string, string?][] = [
		['"access": {'],
		['  // the processing mode you declared'],
		['  "requested": { "modes": ["search"], "use": "reference" },'],
		['  // the signals found for the page'],
		['  "signals": {'],
		['    "license": { "common_name": "CC BY-SA 4.0", "type": "CC", … },'],
		['    "robots.txt": { "status": 200, … }'],
		['  },'],
		['  // what was allowed and why'],
		['  "decision": {'],
		['    "excerpt": {'],
		['      "iframely_default": true,'],
		['      "supported_by": ["license"],'],
		['      "allowed": true', 'ok'],
		['    },'],
		['    "fulltext": {'],
		['      "iframely_default": false,'],
		['      "promoted_by": ["license"],'],
		['      "allowed": true', 'ok'],
		['    },'],
		['    …'],
		['  }'],
		['}']
	];
	const code = LINES.map((l) => l[0]).join('\n');
	const groups = LINES.map((l) => l[1]);
</script>

<div class="fig-paper flex h-full flex-col justify-center p-4 sm:p-6">
	<!-- the shadow is the wrapper's (a drop shadow follows the torn edge; the window's own ring would be cut by it) -->
	<div class="slip">
		<div class="sheet">
			<div class="fig-bar"><span class="truncate">The record<span class="max-sm:hidden"> (shortened)</span></span><span class="fig-chip ml-auto flex-none">keep it with the data</span></div>
			<Json {code} {groups} hot="ok" class="pb-7!" />
		</div>
	</div>
</div>

<style>
	.slip {
		filter: drop-shadow(0 0 0.5px rgb(0 0 0 / 0.35)) drop-shadow(0 8px 12px rgb(0 0 0 / calc(0.05 * var(--drop, 1))));
	}
	/* the sheet: white, 6px corners on top; its foot is cut in teeth 12px wide and 6px deep */
	.sheet {
		overflow: hidden;
		border-radius: 6px 6px 0 0;
		background: #fff;
		--teeth: conic-gradient(from -45deg at 50% 100%, #000 0 90deg, #0000 0) bottom / 12px 6px repeat-x;
		-webkit-mask:
			var(--teeth),
			linear-gradient(#000 0 0) top / 100% calc(100% - 6px) no-repeat;
		mask:
			var(--teeth),
			linear-gradient(#000 0 0) top / 100% calc(100% - 6px) no-repeat;
	}
</style>

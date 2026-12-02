<script lang="ts">
	// A piece of JSON (or a request) set as the figures' code: mono, in greys on white, no dark block. Keys are in the
	// headings' black, strings and numbers in the copy's grey, the brackets and commas fainter. A line that starts
	// with // is a note in the page's blue.
	// groups: a name for each line (or none); the lines named `hot` lie on a light blue band, and the lines whose
	// group is in `plus` have a blue + in the gutter, as an added line in a diff. With `gutter` every line keeps
	// room for that mark.
	// json5 (/data-api, since 2026-12-02): the code is JSON5, its keys written without quotes (meta: { … }); a bare
	// word before a colon is then a key too. Off elsewhere, where a request's "https:" would pass for one.
	// tint (/data-api's block 02, since 2026-12-02, the user's "a little syntax highlighting"): the answer's own
	// fields, the keys that start a line with no indent, are in the page's blue and a little heavier; the keys inside
	// them step back to the copy's dark grey, and a note is in the grey. (For an hour the blue was on the strings:
	// "blue make accent on wrong things", the user's. The values are a made-up sample; the field names are what the
	// figure is about.) Blue is the one colour the site's figures have, so there is no second colour. (The Data
	// API's purple from the home page was tried here for a few minutes on 2026-12-02; the user had the blue back.)
	// Badges (the same block, the same day, the user's: "replace ... with things like '3 entries' in rounded
	// badges"): words between ⟦ and ⟧ in the code are set as a small grey pill, for what the drawing leaves out: how
	// many entries a list has.
	// Marked values (block 04's record, late the same day, the user's: "highlight important things like modes
	// 'search' in color badge"): a value between ⟪ and ⟫ is set as it is written, quotes and all, in the blue on a
	// light blue pill: the few values the figure is about.
	// strong (the same record, 2026-12-03, the user's: "render excerpt and fulltext keys in bolder font"): the names
	// of keys set a little heavier, in the headings' black: the ones a figure's notes speak of.
	let {
		code,
		groups = [],
		hot = '',
		plus = [],
		gutter = false,
		json5 = false,
		tint = false,
		strong = [],
		class: cls = ''
	}: {
		code: string;
		groups?: (string | undefined)[];
		hot?: string;
		plus?: string[];
		gutter?: boolean;
		json5?: boolean;
		tint?: boolean;
		strong?: string[];
		class?: string;
	} = $props();

	// a line as its parts: [kind, text], kind k (a key), s (a string), c (a note) or p (the rest)
	const parts = (line: string): [string, string][] => {
		if (line.trim().startsWith('//')) return [['c', line]];
		const out: [string, string][] = [];
		// (⟦…⟧ is a badge: what was left out of the drawing, in words, "3 entries"; see the note on badges above)
		// (and ⟪…⟫ a marked value, `v`: see the note on marked values above)
		const re = json5 ? /[⟦⟪]([^⟧⟫]*)[⟧⟫]|("(?:[^"\\]|\\.)*")(\s*:)?|([A-Za-z_$][\w$]*)(\s*:)?|[^"A-Za-z_$⟦⟪]+/g : /[⟦⟪]([^⟧⟫]*)[⟧⟫]|("(?:[^"\\]|\\.)*")(\s*:)?|[^"⟦⟪]+/g;
		let m: RegExpExecArray | null;
		while ((m = re.exec(line))) {
			if (m[1] !== undefined) out.push([m[0][0] === '⟪' ? 'v' : 'b', m[1]]);
			else if (m[2] && m[3]) out.push(['k', m[2]], ['p', m[3]]);
			else if (m[2]) out.push(['s', m[2]]);
			// (a key at the very start of a line is one of the answer's own fields: `top`, for the tint)
			else if (m[4] && m[5]) out.push([m.index === 0 ? 'k top' : strong.includes(m[4]) ? 'k strong' : 'k', m[4]], ['p', m[5]]);
			// (a bare word that is not a key is a value, true, false or null: in the values' grey, as a string is.
			// Until late on 2026-12-02 it fell in with the brackets and was as faint as they are: "dont make true
			// light grey", the user's, of the record's `allowed: true`.)
			else if (m[4] && /^(true|false|null)$/.test(m[4])) out.push(['s', m[4]]);
			else out.push(['p', m[0]]);
		}
		return out;
	};
	const lines = $derived(code.split('\n'));
</script>

<pre class="json {cls}" class:gutter class:tint>{#each lines as line, i (i)}<span class="ln" class:hot={!!hot && groups[i] === hot} class:plus={plus.includes(groups[i] ?? '')}>{#each parts(line) as [kind, text], n (n)}<span class={kind}>{text}</span>{/each}
</span>{/each}</pre>

<style>
	.json {
		margin: 0;
		padding: 14px 0;
		overflow: hidden;
		font:
			12px/1.75 var(--ff-mono),
			ui-monospace,
			monospace;
		color: #9a9a9a;
		white-space: pre;
	}
	.ln {
		position: relative;
		display: block;
		padding: 0 16px;
		transition: background-color 0.15s;
	}
	.gutter .ln {
		padding-left: 34px;
	}
	.ln.plus::before {
		position: absolute;
		left: 16px;
		color: var(--color-rich);
		content: '+';
	}
	.ln.hot {
		background: color-mix(in srgb, var(--color-rich) 8%, transparent);
	}
	.k {
		color: var(--color-fg);
	}
	.s {
		color: var(--color-mute);
	}
	.c {
		color: var(--color-rich);
	}
	.tint .k {
		color: var(--color-body);
	}
	.tint .top {
		font-weight: 500;
		color: var(--color-rich);
	}
	.k.strong,
	.tint .k.strong {
		font-weight: 500;
		color: var(--color-fg);
	}
	/* a badge: a small grey pill on the line, with its words in the copy's grey */
	.b {
		display: inline-block;
		padding: 0 7px;
		border-radius: 999px;
		background: rgb(0 0 0 / 0.055);
		font-size: 11px;
		line-height: 17px;
		color: var(--color-mute);
		vertical-align: 1px;
	}
	/* a marked value: the code's own letters, in the blue on the chips' light blue, in a pill no taller than the
	   line's letters need (the line keeps its height) */
	.v {
		display: inline-block;
		margin: 0 1px;
		padding: 0 7px;
		border-radius: 999px;
		background: color-mix(in srgb, var(--color-rich) 10%, transparent);
		line-height: 17px;
		color: var(--color-rich);
	}
	.tint .c {
		color: var(--color-soft);
	}
</style>

<script lang="ts">
	// The figure of /preview-api's Trust block ("Safe on your side, welcome on theirs"), chosen on 2026-12-02; the
	// next turn of the try called "E". The pills ON TOP, as one strip
	// across the page that reads from left to right: the grey ones, what
	// stays behind (components/TrustPills.svelte), an arrow, Iframely as a pill of its own with the logo in it, an
	// arrow, the ticked ones, what vouches for the agent. Under the strip the block's two texts (the caller's:
	// `left` and `right`), side by side from md.
	// The strip's ends are the page's edges; the two lines take what is left between the pills. The first is grey
	// and stops short of Iframely with a bar; the second is a blue arrow. Under each of the three a small word
	// says what it is: "never exposed", Iframely's audit, "verified and respectful" ("signed and verified" until
	// late 2026-12-02, when Content Signals came among the ticked pills); a group's word is in the
	// middle of a hairline as wide as its three pills.
	// (E had the pills under the texts, and Iframely as a thin blue line down the gap between them, the logo over
	// it, one short arrow across.)
	// Where the strip has no room for one row (its own box under 1060px), it is a column: the grey pills, an arrow
	// down, Iframely, an arrow down, the ticked pills. Nothing moves.
	import type { Snippet } from 'svelte';
	import TrustPills from '#lib/components/TrustPills.svelte';

	let { left, right }: { left: Snippet; right: Snippet } = $props();
</script>

<div class="box">
	<div class="strip">
		<div class="half">
			<!-- (this small word is for the eye; the pills have the same for screen readers) -->
			<div class="side">
				<small aria-hidden="true">never exposed</small>
				<TrustPills side="yours" cap={false} />
			</div>
			<span class="arrow grey" aria-hidden="true"></span>
		</div>
		<!-- Iframely and its audit, one link to the Trust center (which has no address yet: "#trust", as on the
		     site's other pages) -->
		<a class="hub" href="#trust">
			<span class="pill"><span class="logo"><b>//</b>iframely</span></span>
			<small>SOC 2 Type II</small>
		</a>
		<div class="half">
			<span class="arrow" aria-hidden="true"></span>
			<div class="side end">
				<small><a href="/verification">verified and respectful</a></small>
				<TrustPills side="theirs" cap={false} />
			</div>
		</div>
	</div>
</div>
<div class="mt-12 grid gap-x-16 gap-y-10 md:grid-cols-2">
	<div>{@render left()}</div>
	<div>{@render right()}</div>
</div>

<style>
	.box {
		container-type: inline-size;
	}
	/* a column: pills, an arrow down, Iframely (its audit beside it), an arrow down, pills */
	.strip {
		--blue: color-mix(in srgb, var(--color-rich) 45%, transparent);
		display: grid;
		justify-items: start;
	}
	.half {
		display: contents;
	}
	.hub {
		position: relative;
		display: flex;
		align-items: center;
		gap: 10px;
	}
	/* Iframely's pill: as the others (components/TrustPills.svelte), the logo in it */
	.pill {
		display: inline-flex;
		align-items: center;
		padding: 9px 14px;
		border-radius: 8px;
		background: #fff;
		box-shadow:
			0 0 0 1px rgb(0 0 0 / 0.08),
			0 1px 2px rgb(0 0 0 / 0.04);
	}
	.logo {
		font: 700 14px/1.2 'JetBrains Mono', ui-monospace, monospace;
		color: #000;
	}
	.logo b {
		font-weight: 800;
		color: var(--color-rich);
	}
	/* the small words: what each of the three is (in the column: under the pills, beside Iframely) */
	.strip small {
		font:
			12px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-faint);
		white-space: nowrap;
	}
	/* The block's two links: Iframely's pill and its audit, as one, to the Trust center; "signed and verified" to
	   the page where a site checks the agent ("verified and respectful" now). Nothing marks them (for a moment on 2026-12-02 a small arrow, up and
	   out, stood after each word): under the pointer the word is blue, and the pill's edge. (A little room over
	   and under the word, for a finger.) */
	.hub,
	.strip small a {
		color: inherit;
		text-decoration: none;
	}
	.strip small a {
		display: inline-block;
		margin: -6px 0;
		padding: 6px 0;
	}
	.strip small,
	.strip small a {
		transition: color 0.15s;
	}
	.hub .pill {
		transition: box-shadow 0.15s;
	}
	.hub:hover small,
	.strip small a:hover {
		color: var(--color-rich);
	}
	.hub:hover .pill {
		box-shadow:
			0 0 0 1px color-mix(in srgb, var(--color-rich) 45%, transparent),
			0 1px 2px rgb(0 0 0 / 0.04);
	}
	.hub:focus-visible,
	.strip small a:focus-visible {
		outline: 2px solid var(--color-rich);
		outline-offset: 2px;
		border-radius: 8px;
	}
	@media (prefers-reduced-motion: reduce) {
		.strip small,
		.strip small a,
		.hub .pill {
			transition: none;
		}
	}
	.side {
		position: relative;
		display: grid;
		gap: 9px;
	}
	/* (in the column a group's word is under its pills, as in the row: over them, as it was until 2026-12-02, the
	   blue arrow came down on the word and not on the pills) */
	.side small {
		order: 1;
	}
	/* The two lines between the three; they stand in the column. The second is an arrow, blue: Iframely goes on to
	   the site. The first is grey and ends in a short bar before Iframely: what is yours gets as far as that, and
	   no further (it was an arrow too at first, which said that your servers and addresses go into Iframely). */
	.arrow {
		--ink: var(--blue);
		--head: var(--color-rich);
		position: relative;
		width: 1px;
		height: 20px;
		margin: 8px 0 8px 18px;
		background: var(--ink);
	}
	.arrow.grey {
		--ink: rgb(0 0 0 / 0.2);
		--head: rgb(0 0 0 / 0.4);
	}
	.arrow::after {
		position: absolute;
		bottom: 0;
		left: -3px;
		width: 7px;
		height: 7px;
		border: solid var(--head);
		border-width: 0 1px 1px 0;
		rotate: 45deg;
		content: '';
	}
	.arrow.grey::after {
		left: -5px;
		width: 11px;
		height: 1px;
		border: 0;
		background: var(--head);
		rotate: none;
	}
	/* One row, from the page's edge to its edge: two halves and Iframely between them, in the page's middle, over
	   the gap between the two texts. The arrows lie and take what is left of their halves; the audit is under the
	   pill. */
	@container (min-width: 1060px) {
		.strip {
			grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
			align-items: center;
			justify-items: stretch;
			gap: 10px;
			padding-bottom: 26px;
		}
		.half {
			display: flex;
			align-items: center;
			gap: 10px;
		}
		.side {
			display: block;
			flex: none;
		}
		/* The small words in one line under the strip: under each group of pills, under Iframely. A group's word is
		   in the middle of a hairline as wide as the group, so it is the word of all three pills (at the group's
		   left edge, as it was at first, it was the first pill's; for a moment on 2026-12-02 the hairline's ends
		   were turned up, a bracket, and for another there was no line). */
		.strip small {
			position: absolute;
			top: calc(100% + 14px);
			left: 0;
		}
		/* (the hairline is as wide as what is IN the pills: it starts where the first pill's mark does, 11px in,
		   and ends where the last pill's word does, 14px in; until late 2026-12-02 it ran to the pills' edges) */
		.side small {
			right: 14px;
			left: 11px;
			display: flex;
			align-items: center;
			gap: 8px;
		}
		.side small::before,
		.side small::after {
			flex: 1;
			height: 1px;
			/* a plain hairline, faint (until late 2026-12-02 it was dashed, 3px of line and 3px of none at 24% of
			   black: too loud) */
			background: rgb(0 0 0 / 0.08);
			content: '';
		}
		/* (the room between the pill and its word is the word's own, so the link is one piece under the pointer) */
		.hub small {
			top: 100%;
			left: 50%;
			padding-top: 14px;
			translate: -50% 0;
		}
		.arrow {
			flex: 1;
			width: auto;
			min-width: 24px;
			height: 1px;
			margin: 0;
		}
		.arrow::after {
			top: -3px;
			right: 0;
			bottom: auto;
			left: auto;
			rotate: -45deg;
		}
		.arrow.grey::after {
			top: -5px;
			right: 0;
			bottom: auto;
			left: auto;
			width: 1px;
			height: 11px;
		}
	}
</style>

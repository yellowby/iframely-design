<script lang="ts">
	// The figure of /data-api's block 01 ("Automated processing starts with goodwill"): the five processing modes as
	// a list on the left, straight on the page, and on the right, on grey paper, what choosing one does, as a small
	// sequence between your system, Iframely and the site behind a link: the mode goes out with the request and is
	// passed on to the site; what comes back is shaped by it.
	// The list works as the lists of /embeds's blocks 02 and 05: the mode shown has a blue rule at its left, which
	// fills from the top in TURN seconds, then the next mode is shown, round and round. It stands still while the
	// pointer is over the block, while the keyboard's focus is in it and while the block is out of view. With reduced
	// motion nothing takes turns.
	// The request in the window's bar is the documented one (iframe.ly/api/data with url and mode); how the mode
	// reaches the site (a request header) is the docs' matter and is not named here.
	import { onMount } from 'svelte';

	// items: a mode's name, its value in a request, and what it is for (the copy's words)
	let { items }: { items: string[][] } = $props();
	const TURN = 6;

	let on = $state(0);
	let run = $state(0); // goes up to start the rule again
	let box: HTMLDivElement;
	let seen = $state(false);
	onMount(() => {
		const io = new IntersectionObserver((es) => (seen = es[0].isIntersecting), { threshold: 0.35 });
		io.observe(box);
		return () => io.disconnect();
	});
	const pick = (i: number) => {
		on = i;
		run++;
	};
</script>

<div bind:this={box} class="box grid gap-x-16 gap-y-8 lg:grid-cols-2" class:idle={!seen} style="--turn:{TURN}s">
	<ul class="self-start">
		{#each items as [name, , text], i (name)}
			<li>
				<button type="button" class="mode" class:on={i === on} aria-pressed={i === on} onclick={() => pick(i)}>
					{#if i === on}
						{#key run}<span class="rule" aria-hidden="true"><span onanimationend={() => pick((on + 1) % items.length)}></span></span>{/key}
					{/if}
					<span class="block text-[18px] leading-[1.35] font-medium text-fg">{name}</span>
					<span class="t-small mt-1 block text-[15px]! text-pretty text-mute">{text}</span>
				</button>
			</li>
		{/each}
	</ul>

	<!-- The paper: as tall as the list beside it, the window in its middle. As on /embeds, it reaches 24px (its
	     padding) to the left of its column, so the window starts where the block's tagline starts, above. -->
	<div class="fig-paper flex flex-col justify-center p-4 sm:p-6 lg:-ml-6" aria-hidden="true">
		<div class="fig-win">
			<div class="fig-bar">
				<span class="rounded-sm bg-rich/10 px-1.5 py-[3px] text-[11px] font-semibold text-rich">GET</span>
				<span class="truncate">iframe.ly/api/data<span class="text-mute">?url=…&amp;mode=</span><b class="font-medium text-rich">{items[on][1]}</b></span>
			</div>
			<div class="seq">
				<!-- who is who: three names, each over its own line down the figure -->
				<p class="who"><span>your system</span><span class="text-rich!"><b>//</b>iframely</span><span>the site</span></p>
				{#key on}
					<!-- out: the mode, from your system through Iframely to the site -->
					<div class="lane out">
						<i class="line"></i>
						<span class="fig-chip tag">{items[on][0]}</span>
						<span class="fig-mono note">your mode, passed on</span>
					</div>
					<!-- back: what the site allows for that purpose, and so what you get -->
					<div class="lane back">
						<i class="line"></i>
						<span class="fig-chip grey tag">its signals, applied</span>
						<span class="fig-mono note">what you get back</span>
					</div>
				{/key}
			</div>
		</div>
	</div>
</div>

<style>
	/* a mode with its text: the whole of it is the switch. The one shown has a blue rule at its left. */
	.mode {
		position: relative;
		display: block;
		width: 100%;
		padding: 12px 0 12px 24px;
		text-align: left;
		cursor: pointer;
	}
	.mode::after {
		position: absolute;
		top: 10px;
		bottom: 10px;
		left: 0;
		width: 2px;
		background: rgb(0 0 0 / 0.07);
		content: '';
		opacity: 0;
		transition: opacity 0.15s;
	}
	@media (hover: hover) {
		.mode:not(.on):hover::after {
			opacity: 1;
		}
	}
	.mode:focus-visible {
		outline: 2px solid var(--color-rich);
		outline-offset: 2px;
		border-radius: 4px;
	}
	.rule {
		position: absolute;
		top: 10px;
		bottom: 10px;
		left: 0;
		width: 2px;
		background: color-mix(in srgb, var(--color-rich) 20%, transparent);
	}
	.rule span {
		display: block;
		height: 100%;
		background: var(--color-rich);
		transform-origin: top;
		animation: fill var(--turn) linear forwards;
	}
	@keyframes fill {
		from {
			transform: scaleY(0);
		}
	}
	.box.idle .rule span,
	.box:has(:focus-visible) .rule span {
		animation-play-state: paused;
	}
	@media (hover: hover) {
		.box:hover .rule span {
			animation-play-state: paused;
		}
	}

	/* The sequence: three columns, a faint line down the middle of each; two lanes across them. */
	.seq {
		position: relative;
		padding: 18px 0 22px;
		background:
			linear-gradient(rgb(0 0 0 / 0.08), rgb(0 0 0 / 0.08)) 16.667% 46px / 1px calc(100% - 46px) no-repeat,
			linear-gradient(rgb(0 0 0 / 0.08), rgb(0 0 0 / 0.08)) 50% 46px / 1px calc(100% - 46px) no-repeat,
			linear-gradient(rgb(0 0 0 / 0.08), rgb(0 0 0 / 0.08)) 83.333% 46px / 1px calc(100% - 46px) no-repeat;
	}
	.who {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		margin-bottom: 14px;
		font:
			12px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-fg);
		text-align: center;
	}
	.who b {
		font-weight: 800;
	}
	/* a lane: a line from the first column's middle to the last one's, with an arrow head at its far end, a badge
	   on it over Iframely's column, and a note under it */
	.lane {
		position: relative;
		height: 62px;
	}
	.line {
		position: absolute;
		top: 22px;
		right: 16.667%;
		left: 16.667%;
		height: 1px;
		background: color-mix(in srgb, var(--color-rich) 55%, transparent);
		transform-origin: left;
		animation: draw 0.45s cubic-bezier(0.3, 0.7, 0.3, 1) both;
	}
	/* the dot where the line starts, the head where it ends */
	.line::before,
	.line::after {
		position: absolute;
		content: '';
	}
	.line::before {
		top: -2px;
		left: -2px;
		width: 5px;
		height: 5px;
		border-radius: 999px;
		background: var(--color-rich);
	}
	.line::after {
		top: -3px;
		right: -1px;
		width: 7px;
		height: 7px;
		border-top: 1px solid var(--color-rich);
		border-right: 1px solid var(--color-rich);
		rotate: 45deg;
	}
	.back .line {
		background: rgb(0 0 0 / 0.25);
		transform-origin: right;
		animation-delay: 0.5s;
	}
	.back .line::before {
		right: -2px;
		left: auto;
		background: rgb(0 0 0 / 0.45);
	}
	.back .line::after {
		right: auto;
		left: -1px;
		border-color: rgb(0 0 0 / 0.45);
		rotate: -135deg;
	}
	.tag {
		position: absolute;
		top: 22px;
		left: 50%;
		translate: -50% -50%;
		/* on white, so the lines under it do not show through */
		background: color-mix(in srgb, var(--color-rich) 10%, #fff);
		animation: show 0.25s ease-out 0.25s both;
	}
	.tag.grey {
		background: #f0f0f0;
	}
	.note {
		position: absolute;
		top: 40px;
		left: 50%;
		padding: 2px 6px;
		translate: -50%;
		background: #fff;
		white-space: nowrap;
		animation: show 0.25s ease-out 0.25s both;
	}
	.back .tag,
	.back .note {
		animation-delay: 0.75s;
	}
	@keyframes draw {
		from {
			transform: scaleX(0);
		}
	}
	@keyframes show {
		from {
			opacity: 0;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.rule span,
		.line,
		.tag,
		.note {
			animation: none;
		}
	}
</style>

<script lang="ts">
	// The hero scene of /preview-api, under the copy and as wide as the page (as the wall of embeds is on /embeds):
	// "the apps you use every day" as three windows side by side, a chat, a doc and a task, each with a link pasted
	// into it, and each link ending the way the page says it should. A video is a player in the chat, ready to be
	// played there (YouTube's red button; it does not play by itself), an article is a card in the doc, a product is
	// a compact card with its price in the task, and a login link stays a link.
	// All of it is there when the page opens, as /embeds's wall is: nothing comes in. (Until 2026-12-01 the links came
	// in one by one, each link first and what it unfurls into a moment after, and a window's measures with its
	// result, in the blue.)
	// In /embeds's manner since 2026-12-01:
	//   what each link became is said by measures in the gaps over its window and between the windows (the chat's
	//   at its right, the task's at its left; under the windows too since 2026-12-03, what each link became, and
	//   under the task its second link, the private one, which until then had the measure at the task's left; for an
	//   hour on 2026-12-01 they said other things there: "title, channel and duration", "image sized for this
	//   screen", "login link · stays a link") (dashed grey lines with a
	//   tick at each end and small type between: /embeds's, components/EmbedWallHero.svelte), not by blue badges in
	//   the windows ("plays inline", "card", "compact card", "stays a link"). A window's measures are grey, and blue
	//   while the pointer is on the window, when the other windows step back, as on /embeds;
	//   the pictures are photographs, from Unsplash (free to use under the Unsplash License, no credit asked):
	//     the video's poster, a boat on a fjord in mist: unsplash.com/photos/c4sHywSrPes (assets/cards/fjord.avif);
	//     the article's, a ferry at its pier at dusk: unsplash.com/photos/qze4NBJ39-Y (assets/cards/ferry.avif;
	//     tried and taken back: a lit ferry at night, unsplash.com/photos/tfkCXjZWBms, and a ferry crossing a
	//     fjord under a dark sky, unsplash.com/photos/vRp_RhoGu9s);
	//     the product's, headphones on a white desk: unsplash.com/photos/YDZPdqv3FcA (assets/cards/headphones.avif);
	//   the people, the channel and the two sites are made up (Mia, Jonas; "North Paddle"; "Harbour Post",
	//   "Northwind Audio"), with drawn avatars and site icons, and what they say is written out (it was grey lines).
	// The blue: only while the pointer is on a window. Then its measures, the link pasted into it (blue on a little
	// blue) and a line round what the link became (the player, the card) are in it. Since 2026-12-03, the user's:
	// until then the links were in the blue at all times, and what they became had no line of its own.
	// Under lg the task is left out (two windows in a row from md, one under the other below that, without measures).
	// (Until 2026-11-30 the hero had the chat alone, in a column beside the copy: components/ChatUnfurl.svelte, gone.)
	import fjord from '../assets/cards/fjord.avif';
	import ferry from '../assets/cards/ferry.avif';
	import headphones from '../assets/cards/headphones.avif';

	// The article's date is always a week before today, so the card never looks old ("Nov 24, 2026"). The pages are
	// prerendered, so the date in the HTML is the build's; `fresh` writes the reader's own when the page is alive.
	const weekAgo = () => new Date(Date.now() - 7 * 864e5).toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
	const fresh = (node: HTMLElement) => {
		node.textContent = `· ${weekAgo()}`;
	};
</script>

<!-- a person's avatar: a disc of a soft colour with an initial -->
{#snippet av(letter: string, bg: string, fg: string)}
	<i class="av" style="background:{bg};color:{fg}">{letter}</i>
{/snippet}

<div class="apps" aria-hidden="true">
	<!-- 1, a chat: a video, which plays right in the thread -->
	<div class="cell">
		<div class="win fig-win flex h-full flex-col">
			<!-- (a window's bar names the kind of app, and no more, since 2026-12-01: it had the channel's, the doc's and
			     the task's own names at the left, "#weekend-trip", "Harbour guide", "Studio setup", and the kind in grey
			     at the right, "chat", "doc", "task") -->
			<div class="fig-bar">Chat</div>
			<div class="space-y-5 px-5 pt-5 pb-5">
				<div class="msg">
					{@render av('M', '#e7e1f5', '#5b4a8a')}
					<div class="min-w-0 grow">
						<p class="who">Mia<span>10:02</span></p>
						<p class="say">Saturday's route: <span class="url">youtube.com/watch?v=…</span></p>
						<div class="mt-2.5">
							<div class="embed relative aspect-video overflow-hidden rounded-md bg-[#dfe3e6]">
								<img class="absolute inset-0 size-full object-cover" src={fjord} alt="" width="1120" height="630" />
								<!-- (a shade at the top, for the title in white, as over the film on /embeds) -->
								<div class="absolute inset-x-0 top-0 h-20 bg-linear-to-b from-black/45 to-transparent"></div>
								<div class="absolute top-3 right-3 left-3 flex items-center gap-2">
									<span class="grid size-6 shrink-0 place-items-center rounded-full bg-white text-[8px] leading-none font-bold text-[#1d4f7c]">NP</span>
									<span class="min-w-0 text-[12px] leading-[1.25] font-medium text-white"><span class="block truncate">Rowing the fjords at dawn</span><span class="font-normal text-white/75">North Paddle</span></span>
								</div>
								<!-- YouTube's own play button, in its red: the player is ready in the thread and waits for a press
								     (until 2026-12-01 it was the page's blue and the video was playing, with a line of progress) -->
								<svg class="absolute top-1/2 left-1/2 -translate-1/2" width="54" height="38" viewBox="0 0 68 48">
									<path d="M66.52 7.74c-.78-2.93-2.49-5.41-5.42-6.19C55.79.13 34 0 34 0S12.21.13 6.9 1.55C3.97 2.33 2.27 4.81 1.48 7.74.06 13.05 0 24 0 24s.06 10.95 1.48 16.26c.78 2.93 2.49 5.41 5.42 6.19C12.21 47.87 34 48 34 48s21.79-.13 27.1-1.55c2.93-.78 4.64-3.26 5.42-6.19C67.94 34.95 68 24 68 24s-.06-10.95-1.48-16.26z" fill="#f00" />
									<path d="M45 24 27 14v20z" fill="#fff" />
								</svg>
								<span class="absolute right-2.5 bottom-2.5 rounded-sm bg-black/70 px-1.5 py-1 font-mono text-[11px] leading-none text-white">12:04</span>
							</div>
						</div>
					</div>
				</div>
				<!-- an answer -->
				<div class="msg">
					{@render av('J', '#dcefe2', '#2f6b4a')}
					<div class="min-w-0 grow">
						<p class="who">Jonas<span>10:03</span></p>
						<p class="say">I'm in. Who brings the thermos?</p>
					</div>
				</div>
			</div>
			<!-- (no field for the next message since 2026-12-01: it said "Paste a link", with a blinking caret) -->
		</div>
		<!-- (Measures under the windows too since 2026-12-03, the user's, as /data-api's hero has them: over a window
		     the kind of link that went in, under it what the link became. Until then both were over it, "video link ·
		     plays inline".) -->
		<div class="dim top"><span>video link</span></div>
		<div class="dim bottom"><span>plays inline</span></div>
		<!-- (the two windows' own: it is blue with either of them. It was the chat's: "no player · falls back to a card") -->
		<div class="dim right next"><span>same request · player or card</span></div>
	</div>

	<!-- 2, a doc: an article, which becomes a card: a picture, where it is from, the headline -->
	<div class="cell">
		<div class="win fig-win flex h-full flex-col">
			<div class="fig-bar">Notes</div>
			<div class="flex grow flex-col px-5 pt-5 pb-5">
				<p class="text-[15px] leading-[1.3] font-medium text-fg">Getting around</p>
				<p class="say mt-2!">After midnight the bridge closes to cars. Take the ferry: <span class="url">harbourpost.example/ferry</span></p>
				<div class="card embed mt-4 overflow-hidden rounded-md bg-white">
					<img class="block aspect-[9/4] w-full bg-[#dfe3e6] object-cover object-[50%_42%]" src={ferry} alt="" width="900" height="450" />
					<div class="px-3.5 py-3">
						<p class="site">
							<!-- the paper's icon: lines of print, white on a dark blue -->
							<svg class="flex-none" width="12" height="12" viewBox="0 0 12 12"><rect width="12" height="12" rx="3" fill="#1d4f7c" /><path d="M3 4h6M3 6h6M3 8h3.500" stroke="#fff" stroke-width="1.100" stroke-linecap="round" /></svg>
							Harbour Post<span class="font-normal text-faint" use:fresh>· {weekAgo()}</span>
						</p>
						<p class="mt-2 text-[13px] leading-[1.35] font-medium text-fg">The harbour ferry runs all night again</p>
						<p class="mt-1 truncate text-[12px] leading-[1.4] text-mute">From Friday, a crossing every 30 minutes until 5 am.</p>
					</div>
				</div>
			</div>
		</div>
		<div class="dim top"><span>article link</span></div>
		<!-- ("summary card", the user's word for it, 2026-12-03; it said "card") -->
		<div class="dim bottom"><span>summary card</span></div>
	</div>

	<!-- 3, a task: a product, which becomes a compact card with its price; and a login page, which is left alone -->
	<div class="cell max-lg:hidden">
		<div class="win fig-win flex h-full flex-col">
			<div class="fig-bar">Tasks</div>
			<div class="flex grow flex-col px-5 pt-5 pb-5">
				<!-- the page's title, as the doc's "Getting around", and under it the task (the task was the title) -->
				<p class="text-[15px] leading-[1.3] font-medium text-fg">Studio setup</p>
				<p class="mt-3 flex items-center gap-2 text-[13px] leading-[1.3] font-medium text-fg"><i class="box"></i>Order headphones</p>
				<p class="say mt-2!">Two pairs: <span class="url">northwind.example/headphones</span></p>
				<!-- (a little larger since 2026-12-01: the picture was 84px, the name 13px) -->
				<div class="card embed mt-4 flex overflow-hidden rounded-md bg-white">
					<img class="size-[108px] shrink-0 bg-[#ededee] object-cover" src={headphones} alt="" width="320" height="320" />
					<div class="flex min-w-0 grow flex-col justify-center px-4 py-3">
						<p class="site">
							<!-- the shop's icon: a needle pointing north, white on black -->
							<svg class="flex-none" width="12" height="12" viewBox="0 0 12 12"><rect width="12" height="12" rx="6" fill="#16181d" /><path d="M6 2.500 8.300 8.800 6 7.500 3.700 8.800z" fill="#fff" /></svg>
							Northwind Audio
						</p>
						<p class="mt-2 truncate text-[14px] leading-[1.35] font-medium text-fg">Studio headphones</p>
						<!-- the product's facts, as a shop's card has them: the price in the copy's black, and a green dot for
						     "in stock" (they were two of the figures' blue chips, which read as ours) -->
						<p class="mt-2 flex items-center gap-2.5 text-[13px] leading-none">
							<span class="font-medium text-fg">$129</span>
							<span class="flex items-center gap-1.5 text-[12px] text-mute"><i class="size-1.5 rounded-full bg-[#1f9d55]"></i>In stock</span>
						</p>
					</div>
				</div>
				<!-- a comment under the task, with the link that is better left alone -->
				<!-- (the window is no taller than the other two since 2026-12-01: two lines of the task's own went, and
				     the comment sits closer) -->
				<div class="msg mt-auto border-t border-black/7 pt-4">
					{@render av('M', '#e7e1f5', '#5b4a8a')}
					<div class="min-w-0 grow">
						<p class="who">Mia<span>10:09</span></p>
						<p class="say">Approve it here: <span class="url">app.example/login</span></p>
					</div>
				</div>
			</div>
		</div>
		<!-- (This window has two links, so it has three measures: over it the product's link, in the gap at its left
		     what that link became, and under it, where the login link is, the one that is left alone. The user's,
		     2026-12-03. Until then the private link's measure stood in the gap; for some minutes the window had
		     "product link" over it and "compact card" under it, as the other two, and then both over it.) -->
		<div class="dim top"><span>product link</span></div>
		<div class="dim left"><span>compact card</span></div>
		<!-- (it said "login link": "private" takes in the other links that are left alone too) -->
		<div class="dim bottom"><span>private link · stays a link</span></div>
	</div>
</div>

<style>
	/* three windows in a row, with gaps wide enough to carry a measure, and the same room over the row */
	/* (and under it, since the windows have measures there too) */
	.apps {
		display: grid;
		gap: 28px;
		padding: 28px 0;
	}
	@media (min-width: 768px) {
		.apps {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}
	@media (min-width: 1024px) {
		.apps {
			grid-template-columns: 1.15fr 1fr 1fr;
		}
	}
	.cell {
		position: relative;
		min-width: 0;
	}
	/* The pointer on a window: its own measures are in the blue, and the other windows step back: paler, and without
	   their ring and their shadow, and their measures are barely there (as on /embeds). */
	.win {
		transition:
			opacity 0.2s,
			box-shadow 0.2s;
	}
	/* A measure, /embeds's (components/EmbedWallHero.svelte): 14px thick, in the middle of the 28px over its
	   window. Two dashed lines run from the window's corners to the words, each closed by a tick at its outer end. */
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
		/* (11px since 2026-12-02, as /data-api's hero measures: the user's. It was 10px.) */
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
	.dim span {
		padding: 0 8px;
	}
	/* a measure in the gap between two windows: it stands, as tall as its window, at the window's right or its left,
	   and its words read from the foot up */
	.dim.right,
	.dim.left {
		top: 0;
		bottom: 0;
		width: 14px;
		height: auto;
		flex-direction: column;
	}
	.dim.right {
		right: -21px;
		left: auto;
	}
	.dim.left {
		right: auto;
		left: -21px;
	}
	.dim.right::before,
	.dim.right::after,
	.dim.left::before,
	.dim.left::after {
		width: 8px;
		height: auto;
		background: repeating-linear-gradient(var(--line)) center / 1px 100% no-repeat;
	}
	.dim.right::before,
	.dim.left::before {
		border-top: 1px solid;
	}
	.dim.right::after,
	.dim.left::after {
		border-bottom: 1px solid;
	}
	.dim.right span,
	.dim.left span {
		padding: 8px 0;
		writing-mode: vertical-rl;
		rotate: 180deg;
	}
	@media (hover: hover) {
		.cell:hover .dim {
			--gap: 0px;
			color: var(--color-rich);
		}
		.apps:has(.cell:hover) .cell:not(:hover) .win {
			opacity: 0.6;
			box-shadow:
				0 0 0 1px transparent,
				0 8px 24px transparent;
		}
		.apps:has(.cell:hover) .cell:not(:hover) .dim {
			opacity: 0.3;
		}
		/* a measure that is the next window's too (the chat's and the doc's, in the gap between them) is blue with
		   that window as well */
		.apps .cell:has(+ .cell:hover) .dim.next {
			--gap: 0px;
			color: var(--color-rich);
			opacity: 1;
		}
		/* and in the window itself: the link that was pasted, blue on a little blue, and a blue line round what it
		   became */
		.cell:hover .url {
			background: color-mix(in srgb, var(--color-rich) 8%, transparent);
			color: var(--color-rich);
			text-decoration-color: transparent;
		}
		.cell:hover .embed {
			box-shadow: 0 0 0 1.5px var(--color-rich);
		}
	}
	/* a phone: the windows one under another, 12px apart, with no room for measures */
	@media (max-width: 767.98px) {
		.apps {
			gap: 12px;
			padding: 0;
		}
		.dim {
			display: none;
		}
	}
	.msg {
		display: flex;
		gap: 12px;
	}
	.av {
		display: grid;
		flex: none;
		place-items: center;
		width: 28px;
		height: 28px;
		border-radius: 999px;
		font-size: 12px;
		line-height: 1;
		font-weight: 600;
		font-style: normal;
	}
	.who {
		font-size: 13px;
		line-height: 1.2;
		font-weight: 500;
		color: var(--color-fg);
	}
	.who span {
		margin-left: 8px;
		font:
			11px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-soft);
	}
	/* what people wrote, and the apps' own words */
	.say {
		margin-top: 4px;
		font-size: 13px;
		line-height: 1.45;
		color: var(--color-body);
		text-wrap: pretty;
	}
	/* the task's checkbox, not ticked */
	.box {
		flex: none;
		width: 16px;
		height: 16px;
		border-radius: 4px;
		box-shadow: inset 0 0 0 1.5px rgb(0 0 0 / 0.22);
	}
	/* The link as it was pasted: in the line of the message it came with, in the mono and the message's own colour,
	   with a thin grey underline; a long one goes to the next line whole, and breaks only where it must. With the pointer on
	   its window it is in the page's blue on a little of it (the rule is with the measures', above): it has the room
	   for that ground at all times, 5px at each side, of which 3px are taken back from the words beside it.
	   (Until 2026-12-03 it was blue on blue at all times. Until 2026-12-01 it had a line of its own under the
	   message, underlined, in the copy's black.) */
	.url {
		margin: 0 -3px;
		padding: 2px 5px;
		border-radius: 4px;
		font:
			12px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		overflow-wrap: anywhere;
		-webkit-box-decoration-break: clone;
		box-decoration-break: clone;
		/* (it is still a link to the eye: a thin grey line under it, as the copy's links have; the line goes when
		   the blue comes. The user's, a few minutes after the blue went: "make not hovered links look like a link,
		   maybe with subtle underline".) */
		text-decoration: underline 1px rgb(0 0 0 / 0.22);
		text-underline-offset: 3px;
		transition:
			background-color 0.2s,
			color 0.2s,
			text-decoration-color 0.2s;
	}
	.card {
		box-shadow: 0 0 0 1px rgb(0 0 0 / 0.1);
	}
	/* what a link became, the player or the card: a blue line round it with the pointer on its window */
	.embed {
		transition: box-shadow 0.2s;
	}
	/* a card's site: its icon and its name */
	.site {
		display: flex;
		align-items: center;
		gap: 6px;
		font-size: 11px;
		line-height: 12px;
		font-weight: 500;
		color: var(--color-mute);
	}
	@media (prefers-reduced-motion: reduce) {
		.win,
		.dim,
		.url,
		.embed {
			transition: none;
		}
	}
</style>

<script lang="ts">
	import Hero from '#lib/components/Hero.svelte';
	import Button from '#lib/components/Button.svelte';
	import PageMeta from '#lib/components/PageMeta.svelte';
	import BlockHead from '#lib/components/BlockHead.svelte';
	import LogoWall from '#lib/components/LogoWall.svelte';
	import CtaWindow from '#lib/components/CtaWindow.svelte';
	import AskStrip from '#lib/components/AskStrip.svelte';
	import AppsUnfurl from '#lib/components/AppsUnfurl.svelte';
	import UsersAnatomy from '#lib/components/UsersAnatomy.svelte';
	import InfraTodoNext from '#lib/components/InfraTodoNext.svelte';
	import TrustStrip from '#lib/components/TrustStrip.svelte';
	import ProviderWall from '#lib/components/ProviderWall.svelte';
	import CardMorph, { lookTurns } from '#lib/components/CardMorph.svelte';
	import CustomizeList from '#lib/components/CustomizeList.svelte';

	// The Preview API page, rebuilt 2026-11-30.
	// Copy: the iframely-marketing demo site as of 2026-11-24 (demos/website, /preview-api; plans/website/
	// preview-api-page-copy.md), word for word and in its order: the hero and the sections. The demo's internal notes
	// are not here.
	// Design: /embeds's language (a numbered tag, the heading on the left and the tagline on the right, a figure on
	// pale grey paper, the closing blue block), with this page's own figures, one drawn idea for each block
	// (components/AppsUnfurl, UsersAnatomy, InfraTodoNext, TrustStrip, CardMorph). Block 05 is /embeds's sheet of
	// providers (components/ProviderWall.svelte); the customers' logos are the site's shared wall
	// (components/LogoWall.svelte). No scene from the home page.
	// (The blocks' numbers in the notes of 2026-11-30 below are those of that day: Users 01, Developers 02, Trust 03,
	// Cards 04, Rich Media 05. Since 2026-12-01 the order is the customers' logos, Users 01, Developers 02, Rich Media 03,
	// Cards 04, Trust 05.)
	// What is ours and not the demo's: the tag of the Trust block (the demo has none there), and the words inside the
	// figures, which are drafts.
	// Changed the same day, on review:
	//   the hero's buttons are /embeds's ("Get an API key", "Try a link"; the demo's second was "Check a URL");
	//   block 01 is built as /embeds's block 02, a list that takes turns beside its scene (it was three cards in a
	//   row over four columns of text);
	//   the Rich Media block is the last one, 05, after the customers' logos (the demo has it before "Cards"), and
	//   has /embeds's sheet of providers under its own heading and tagline (it was a strip of nine kinds
	//   of media, three logos each, with the demo's two buttons under it, "See Rich Media" and "Supported
	//   providers": the way to /embeds is now a link in the tagline, the way to the list the sheet's last sticker);
	//   the demo's "Connect once, and every feature comes through the same endpoint" block (ours 06, "API", with the
	//   way on to the Data API) is dropped;
	//   the customers' logos stand under the small line alone, "Here for the long run" (it was the block's heading,
	//   under "In good company");
	//   the closing block is the home page's, under this page's heading (it had the demo's text and three buttons:
	//   "Get an API key", "See pricing", "Ask for a quote").
	// And in a second round, the same day (each figure's file says what it replaced):
	//   the hero's heading is balanced over its two lines, and its text ends before the demo's "Atlassian, Notion
	//   and GitBook already do.";
	//   01: no "Your users get:" over the list; the tagline is one sentence (the demo's was four); the scene is one
	//   preview in which the part each heading is about is marked, and its paper is never taller than the list;
	//   02: a new figure, an iceberg; the tagline reworded a little (the demo: "Fetching a single URL is the easy
	//   part. Then there's everything around it:"); the block's two buttons, "API docs" and "Check a URL", are gone;
	//   03: a new layout, the request a site receives with the two texts at its two sides;
	//   04: a new figure, the cards as a sheet of samples;
	//   05: the tagline is one sentence of two lines (the demo's was two sentences, three lines, and listed nine
	//   kinds of media: "Videos, music, podcasts, maps, charts, slides, documents, design files and forms").
	// The blocks' tags, 2026-12-01: one word each, the block's subject, as on /embeds ("Developers", "Security"):
	// Users, Developers, Trust, Cards, and the product's two, Rich Media. They were the demo's "For your users" and
	// "For your developers", and our "Security and trust"; the comments below still call the first two by those.

	// "For your users": the four things a preview gives them (the demo's run-in headings, without their full stops)
	const users = [
		['Context', 'Previews amplify why a link was shared, and save a click, so people stay longer in your app.'],
		['Safeguard', 'Previews show the real title and source, so people know where a link takes them.'],
		['Teaser', 'Recirculate your own content and increase engagement, or earn a referral where it matters.'],
		['Focus', "Private links behind a login and other technical URLs are ignored, so they never get in your users' way."]
	];
	// "Cards": the rest of the copy under the block's opening line, as four headings with their texts, each with a
	// look of the figure's card (components/CardMorph.svelte: LOOKS, in this order). The texts are the copy's
	// sentences, dealt out among the four; the headings are ours
	// (drafts, 2026-12-01).
	const cards = [
		['Ready out of the box', 'Card images are optimized for each screen and served from our own servers, so they load quickly and reliably.'],
		['Any size, any theme', "Large or compact, light, dark or matching each user's theme: we've got it covered."],
		['In your own style', 'Start from a preset, shape it in our editor, or ask us for a hand.'],
		['A stand-in for players', "When a player can't play, a card takes its place."]
	];
	// "For your developers": everything around fetching one URL, the open items of the figure's to-do list
	// (components/InfraTodoNext.svelte). `text` is the copy's, word for word but for the fifth. `tag`, the task's label, `note`, what
	// the job really is, and `done`, what Iframely does about it, are ours (drafts); "6.5B requests a month" is the site's own figure
	// (components/LogoWall.svelte). `facts`, the small ticked pills under Iframely's line, are ours too; "Serving
	// since 2012", "6.5B requests a month" and "99.99% uptime" are the site's own (LogoWall), "1,900 providers" the
	// copy's.
	// (For a part of 2026-12-02 the six were rewritten as tasks, a verb first, for the figure as code: "Render
	// pages that look empty until a browser runs them", and so on.)
	const chores = [
		{
			text: 'Pages that describe themselves differently, or not at all',
			tag: 'parsing',
			note: 'Open Graph, Twitter Cards, oEmbed, JSON-LD and microformats each say it their own way. Some pages say nothing, and you read the page itself.',
			done: 'Every format read and merged into one answer.',
			facts: ['Open Graph', 'Twitter Cards', 'oEmbed', 'JSON-LD', 'microformats']
		},
		{
			text: 'Pages that look empty until a browser runs them',
			tag: 'rendering',
			note: 'Single-page apps send an empty shell. You run a headless browser, wait for the content, and pay for every second of it.',
			done: 'Rendered in a real browser when a page needs it.',
			facts: ['Headless browser', 'JavaScript run', 'Only when needed']
		},
		{
			text: "Sites wary of bots they don't recognize",
			tag: 'access',
			note: 'An unknown agent gets a captcha, a block or an empty page. Getting let in takes a verified identity and a good name with every network.',
			done: 'Fetched by an agent that sites already know and verify.',
			// (the Trust block's ticked pills as they were until late 2026-12-02, components/TrustPills.svelte;
			// there "Content Signals" is now in AWS's place, which is not about who fetches)
			facts: ['Web Bot Auth', 'Cloudflare', 'AWS']
		},
		{
			text: 'Links that are better left alone',
			tag: 'safety',
			note: 'Logins, private documents, one-time and unsubscribe links. Fetching them is useless at best; at worst it clicks something for your user.',
			done: 'Recognized and skipped, so they never get a card.',
			facts: ['Logins', 'Private documents', 'One-time links']
		},
		{
			// (the copy: "Players and media for 1,900 providers, kept current as platforms change"; shorter, and
			// without the number, since 2026-12-02)
			text: 'Players and media, kept current as platforms change',
			tag: 'embeds',
			note: 'Every platform has its own embed code, sizes and options, and changes them without notice. Keeping up is a job with no last day.',
			done: 'Kept current by us, every time a platform changes.',
			facts: ['1,900 providers', 'Serving since 2012']
		},
		{
			text: 'Scaling up when your users do',
			tag: 'scale',
			note: 'Caches, queues, timeouts and retries, for every link anyone pastes. What works for a hundred links a day falls over at a million.',
			done: 'Cached, queued and scaled for you.',
			facts: ['6.5B requests a month', '99.99% uptime']
		}
	];
</script>

<PageMeta
	title="Preview API: link previews, cards and metadata for any URL | Iframely"
	description="Iframely sees the web just the way Google, Facebook and X do: titles, images, rich media and ready-made cards for every link your users share. Free to start."
/>

<!-- The hero, built as /embeds's (the rule for the product pages, 2026-11-30): no tag over the heading; heading,
     text and buttons in one column; the scene under them, as wide as the page. The scene is what the demo asks for,
     pasted links ending as they should, in three everyday apps: a video plays inline, an article and a product show
     as cards, and a login link stays plain (components/AppsUnfurl.svelte). -->
<Hero
	product
	balance
	endpoint="iframe.ly/api/iframely"
	title="The link previews behind the apps you use every day"
	sub="Iframely lets you see the web just the way Google, Facebook and X do. Send us a URL and you'll get a ready-made card, or the data to build your own."
>
	<Button href="#signup">Get an API key</Button>
	<Button href="/try" variant="secondary">Try a link</Button>
	{#snippet below()}<AppsUnfurl />{/snippet}
</Hero>

<!-- (the sheet of providers in the Rich Media block is drawn on squared paper by its component; here, as on /embeds, every
     figure lies on the one flat pale grey: the styles below) -->
<div class="plainpaper">
<!-- The page's rhythm is /embeds's: 128px between any two blocks (each block's own 64px above and below); the hero
     ends with room of its own, so the first block has 48px above. -->
<!-- The order, since 2026-12-01: the customers' logos, Users, Developers, Rich Media, Cards, Trust. (Earlier that
     day Cards and Developers were in each other's places: what the users see first, Users, Cards, Rich Media,
     then what the builders ask about, Developers, Trust. Before: Users, Developers, Trust, Cards, the logos, Rich
     Media.) -->

<!-- Proof, right under the hero, whose heading speaks of "the apps you use every day": these are they. The site's
     trust block (components/LogoWall.svelte: the customers' logos taking turns, and the strip of figures,
     beginning with the year we started) under one small line, this page's own. No tag or heading. (It was a strip
     between Cards and Rich Media.) -->
<section id="proof" class="wrap scroll-mt-[calc(var(--header-h)+24px)] pt-12 pb-16">
	<p class="t-label mb-4 text-faint">Here for the long run</p>
	<LogoWall auto since />
</section>

<!-- 01, "For your users", as /embeds's block 03: one annotated figure (components/UsersAnatomy.svelte): a chat
     window in the middle with one link that became a card and one that did not, and the four things users get
     in the margins, each joined to the part it is about. The tagline is ours, the demo's four sentences as one.
     (Until 2026-12-01 it was built as /embeds's block 02: the four as a list that took turns beside one preview
     drawn in greys; its file went on 2026-12-02.) -->
<section id="why" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="01" tag="Users" title="A picture is worth a thousand words">
		<p class="t-body text-tagline">
			But your users need more: a video's duration and views, an article's author and date, a product's price and
			reviews.
		</p>
	</BlockHead>
	<div class="mt-14"><UsersAnatomy items={users} /></div>
</section>

<!-- 02, "For your developers": the copy as a to-do list (components/InfraTodoNext.svelte), a product scene: one
     narrow window in the page's middle, a small list app. "Fetching one URL" ticked ("the easy part"), the copy's
     six open; the picked task's line is a card open in two parts, the task and its note over Iframely's part
     on a little of the blue.
     (The files of every earlier turn named below went late on 2026-12-02, at the user's word; none is in git.)
     (For most of 2026-12-02 the window was wide, the list at its left and the picked task in a pane at its
     right. Tried beside it that day: the pane's halves named, a switch, one button "Assign all to //iframely",
     a handover, a board, a pane and rows.)
     (For a part of 2026-12-02 the list was plain type with no window; it read as a wireframe.)
     The tagline is the copy's opening sentence and its closing paragraph, whole, joined by "For the hard part,"
     (ours), kept to three lines at desktop width (the paragraph was under the figure for a part of 2026-12-02).
     Not on the page: the copy's second sentence ("The hard part is everything around it.", in the tagline for a
     part of that day; the joining words stand for it) and the sentence
     after the list ("It quickly adds up and turns into a daunting, never-ending job."; its end was the list's
     last line, under a rule, for a part of that day). No buttons.
     (Until 2026-12-02 the figure was a before and an after as code: one
     window, a function with the six as "// TODO:" lines and one call of the API; the tagline then ran the
     opening line and the closing sentence together, with "Iframely is the URL engine that does all of it."
     Tried beside the list on 2026-12-02: a plan over time whose bars never end.
     Earlier on 2026-12-01: a table, a split diff, its file gone; before that two windows, and before that
     a plain numbered list beside one window.)
     (Until 2026-12-01 the two halves were two columns of text under the figure, and the window lay on grey paper.)
     (Until 2026-12-01 the six were six small drawn scenes, each turning from the trouble into how it is with
     Iframely, over the one request: too busy. Before that, an iceberg.) -->
<section id="developers" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="02" tag="Developers" balance title="Building previews is fun. Building infrastructure isn't.">
		<p class="t-body text-tagline">
			Fetching one URL is the easy part. For the hard part, we give you our proven APIs, so you can do what you
			love instead: your product. We happen to love ours.
		</p>
	</BlockHead>
	<!-- The figure, try G of 2026-12-02, the one the user kept: the narrow window, named "To do",
	     with no sign before the name and no foot; the tasks take turns by themselves, and two tabs in the bar,
	     "Assigned to: Me / //iframely", hand them all to Iframely and back. (Beside it that day, and off the
	     page since: the figure before it, its file gone; the same component `wide`, on the heading's two
	     columns, H; and with `laps`, no button, each task ticked at the end of its turn, I.) -->
	<div class="mt-14"><InfraTodoNext items={chores} name="To do" sign={false} foot={false} /></div>
</section>

<!-- 03, Rich Media (for a part of 2026-12-01 it had no number): between Developers and Cards. A teaser for
     /embeds, with /embeds's own first block under this block's heading and tagline: the providers as stickers on a
     sheet of grey paper (components/ProviderWall.svelte, as it is there: the stickers are links to the providers'
     pages, the last one to the full list). No buttons, as there: the way to /embeds is the tagline's link.
     (It was 05, the page's last block before the closing call to action; and before 2026-11-30 it was 04, between
     "Security and trust" and "Cards", where the demo has it.) -->
<section id="rich-media" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="03" tag="Rich Media" title="Keep your users in your app">
		<p class="t-body text-tagline">
			Keep <a href="/embeds">Rich Media</a> on, and videos, music, maps, slides and forms from 1,900 providers open
			right where the link was shared.
		</p>
	</BlockHead>
	<!-- (orbit, 2026-12-01: as on /embeds, a glow goes round the paper's edge, one quick lap when the block first
	     comes into view and slowly after that) -->
	<div class="mt-14"><ProviderWall links tame bare orbit /></div>
</section>

<!-- 04, Cards, with the page's block head: the tag, then the heading on the left and a short opening on the right.
     Under it two halves, /embeds's block 02 itself (components/CustomizeList.svelte, with this block's scene in
     it): the rest of the copy on the left, as four headings with their texts that take turns (the headings are
     ours, drafts), and on the right one card that turns into the look of the heading shown: ready-made; compact
     and dark; branded; a video's (components/CardMorph.svelte). The paper starts 24px left of its column, as there.
     (Earlier on 2026-12-01 the text was two headings with their texts, and the card turned from look to look by
     itself, with nothing to say which look went with which words.)
     (Until 2026-12-01 the block was two halves from its top, as /embeds's last block: tag, heading and all of the
     copy on the left, the card on the right.) -->
<section id="cards" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="04" tag="Cards" title="Beautiful by default, yours by design">
		<p class="t-body text-tagline">
			Rather not build a preview yourself? Every link gets a ready-made card out of the box.
		</p>
	</BlockHead>
	<div class="mt-14">
		<CustomizeList items={cards} turns={lookTurns}>
			{#snippet figure(i: number)}<CardMorph look={i} />{/snippet}
		</CustomizeList>
	</div>
</section>

<!-- 05, security and trust in one block, the last before the closing call to action, a side each: your app's and
     the publishers'. One strip of pills across the page (components/TrustStrip.svelte, TrustPills.svelte): the
     grey ones, what stays behind, an arrow, Iframely as a pill with its logo, an arrow, the ticked ones, what
     vouches for the agent; and under the strip the two texts side by side, shortened: a heading and one
     paragraph (their links, "Trust center" and "Verify our agents", went on 2026-12-01). The two texts are
     snippets of the section (the tries had them in turn). The facts the strip
     shows (SOC 2 Type II; Web Bot Auth; Cloudflare, AWS and DataDome) are out of the prose; since late
     2026-12-02 the ticked pills are Web Bot Auth, Content Signals, Cloudflare (the user's: no AWS). The head's tagline
     and the shortened texts are ours (drafts, 2026-12-01); the sides' texts have no labels over them
     (they were "Security" and "Trust", the second the block's own tag, and for an hour "Your side" and "Their
     side").
     (Until 2026-12-02 the figure was two windows, "Your app" and Iframely, an arrow between them, the texts under
     them. The strip was chosen out of ten tries of 2026-12-01 and 02: what crosses a line, the texts with marks
     under them, a site's access log, a mirror of lanes, a line between the texts with the pills under them (the
     strip's own first turn), the pills over the texts, one lane, and three that made a firewall of it: two with
     a drawn wall of bricks, too literal, and one as a list of rules. Their files, and the two windows', went on
     2026-12-02.)
     (Until 2026-12-01: the request a site receives, as its headers, in a window between the two texts, three
     paragraphs each; its file went on 2026-12-02.) -->
<section id="security" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="05" tag="Trust" title="Safe on your side, welcome on theirs">
		<p class="t-body text-tagline">
			Iframely stands between your app and the open web: it shields your side and introduces itself on theirs.
		</p>
	</BlockHead>
	<!-- the block's two texts, a side each -->
	{#snippet trustLeft()}
		<h3 class="text-[18px] leading-[1.35] font-medium text-fg">Your proxy to the wild wild web</h3>
		<div class="t-small mt-1.5 space-y-3 text-[15px]! text-pretty text-mute">
			<p>
				People paste all sorts of links. Some are traps that log who fetches them, and some probe your own network.
				Iframely fetches every link for you, so the site behind it sees Iframely and nothing of yours.
			</p>
		</div>
	{/snippet}
	{#snippet trustRight()}
		<h3 class="text-[18px] leading-[1.35] font-medium text-fg">A good guest on any site</h3>
		<div class="t-small mt-1.5 space-y-3 text-[15px]! text-pretty text-mute">
			<p>
				Iframely's preview agent opens a link only when a real person shares it. It never crawls and is never used
				for AI, and it signs every request, so publishers know exactly who's knocking.
			</p>
		</div>
	{/snippet}
	<div class="mt-14"><TrustStrip left={trustLeft} right={trustRight} /></div>
</section>

</div>

<!-- The closing call to action: the home page's blue block as it is there (components/CtaWindow.svelte, plain and
     stacked: its text, its two buttons, the AI assistants to ask about Iframely at its right), under this page's
     own heading. -->
<div class="wrap mt-16 mb-16">
	<CtaWindow
		plain
		stack
		title="Unfurl your first link today"
		text="Get a free key and try your first URL in a minute, or check a link without signing up."
		buttons={[
			['Get API key', '#signup'],
			['Check URL', '/try']
		]}
	>
		{#snippet aside()}<AskStrip />{/snippet}
	</CtaWindow>
</div>

<style>
	/* One ground under every figure of the page, as on /embeds: a flat pale grey. The sheet of providers draws squared
	   paper of its own (for /embeds-2); here its marks are switched off. */
	.plainpaper :global(.paper),
	.plainpaper :global(.squared) {
		background-color: #f4f4f5 !important;
		background-image: none !important;
		box-shadow: none !important;
	}
</style>

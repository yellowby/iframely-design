<script lang="ts">
	import Hero from '#lib/components/Hero.svelte';
	import Button from '#lib/components/Button.svelte';
	import PageMeta from '#lib/components/PageMeta.svelte';
	import BlockHead from '#lib/components/BlockHead.svelte';
	import CtaWindow from '#lib/components/CtaWindow.svelte';
	import AskStrip from '#lib/components/AskStrip.svelte';
	import Faq from '#lib/components/Faq.svelte';
	import DataHero from '#lib/components/DataHero.svelte';
	import ModeCards from '#lib/components/ModeCards.svelte';
	import ResponseFigure from '#lib/components/ResponseFigure.svelte';
	import SourcingLine from '#lib/components/SourcingLine.svelte';
	import RecordFigure from '#lib/components/RecordFigure.svelte';

	// The Data API page, rebuilt 2026-11-30, and redrawn on 2026-12-02 at the user's word.
	// Copy: the iframely-marketing demo site as of 2026-11-24 (demos/website, /data-api; plans/website/
	// data-api-page-copy.md, draft 1), word for word and in its order: the hero and four sections. The demo's
	// internal notes are not here.
	// Design: /embeds's and /preview-api's language (a numbered tag, the heading on the left and the tagline on the
	// right, then one drawn idea for each block), with this page's own figures (components/DataHero, ModeCards,
	// ResponseFigure, SourcingLine, RecordFigure). No scene from the home page, and no customers' logos: there is no
	// social proof for the Data API yet (the demo's note).
	// The words inside the figures that are not the demo's are drafts.
	// The redraw of 2026-12-02:
	//   the hero's heading is balanced over its two lines; its text ends before the demo's "Same price, same API
	//   key as previews."; its scene has no link with a forked line over it, and is drawn as the other two product
	//   pages' are (windows with what is in them written out, measures in the gaps); the person's side is the
	//   preview card alone, with no chat round it;
	//   01: the five modes as five plain cards (it was a list beside a sequence on grey paper, and for some hours
	//   a settings window with the modes taking turns);
	//   02: one annotated figure, as /embeds's block 03: the answer in the page's middle, the four texts in the
	//   margins as notes (it was a list beside the answer's JSON, and for an hour a line across the page);
	//   03: a line with the handshake's three steps on it, as /embeds's timeline (it was a visitor's badge and a
	//   sheet of signals on grey paper, and for an hour a strip of pills); its three texts have no numbers, and
	//   its three links are gone;
	//   04: the record as it comes, in JSON5 in a plain window (it was JSON on a torn slip on grey paper, and for
	//   an hour read out in rows); its link to the docs is gone;
	//   the demo's quick start (ours 05: three steps beside the first request) is gone; its FAQ ("Good to know",
	//   three questions, under the call to action) is drawn as /pricing's;
	//   the closing block is the home page's as it is there (it was this page's own, which carried the price: "Same
	//   price as previews", "One hit per URL per hour, 2,000 free every month, and you don't pay when a site turns
	//   us away.", with "Get an API key" and "See pricing").
	// The figures of 2026-11-30 are kept in their files, off the page: components/TwoWays, ModesPicker, ResponseMap,
	// GuestBadge, RecordSlip, RequestWindow.
	// The blocks' tags, 2026-12-01: one word each, the block's subject, as on /embeds and /preview-api: Modes,
	// Response, Sourcing, Record. They were the demo's "What does your system do?", "What you get", "Responsibly
	// sourced" and "The record"; the comments below still call the blocks by those.

	// The processing modes, named as in the docs: name, the value in a request, what it is for.
	const modes = [
		['Assist', 'assist', 'An assistant helps a person with a link they shared.'],
		['Discover', 'discover', 'A feed recommends links to other people.'],
		// (DRAFT, 2026-12-02: ours, so that it takes two lines in its card as the other four do; the demo's is "An
		// index finds pages later.")
		['Search', 'search', 'An index stores pages so people can find them later.'],
		['AI-Input', 'ai-input', 'An AI model reads a page to answer a live question.'],
		['AI-Train', 'ai-train', 'A model trains on pages, where sites opt in.']
	];
	// "What you get": the four kinds of content, in the order of the answer's fields
	const content = [
		['Preview data', 'Meta and links: titles, descriptions, images, authors, site names and media links, in every processing mode.'],
		['Entities', 'The facts a page declares about itself, such as an article, a product, an event, a person or a recipe.'],
		['An excerpt', 'A short snippet of the page, with the links it contains.'],
		// (OUR WORDING, at the user's word: the copy's has Markdown twice, "…or the publisher's own Markdown when they
		// offer it.")
		['Full text', "The whole page as clean Markdown, or the publisher's own version when they offer one."]
	];
	// "Responsibly sourced": the handshake's three parts, and the signals
	const handshake = [
		['Web Bot Auth', 'Cryptographic signatures confirm each request comes from Iframely.'],
		// (OUR WORDING, 2026-12-02, at the user's word ("truncate a little second block's tagline"): cut so that it
		// takes two lines at 1440, as the other two texts do. The copy's: "Your app is introduced to the site, along
		// with the processing mode you declared.")
		['Transitive trust', 'Your app and its processing mode are introduced to the site.'],
		["The site's content and signals", 'Iframely listens to de facto standard use signals. Publishers can also set rules for Iframely or individual apps.']
	];
	// (the Publisher Console first, then Content Signals before robots.txt, at the user's word, 2026-12-02; the
	// Console was the last and robots.txt the first; and one "License" where the copy has "Creative Commons" and "RSL", the same day: seven signals, not eight)
	const signals = ['Iframely Publisher Console', 'Content Signals', 'robots.txt', 'Robots meta tags', 'License', 'llms.txt', 'Paywall markers'];
	// "Good to know": the demo's three questions
	const faq = [
		{
			q: 'Does "allowed" mean I can use the content for anything?',
			a: "No. It means Iframely allows that content for the processing mode you declared. Another purpose needs another mode, and the site's terms still apply: Iframely is a technical intermediary and grants no rights to third-party content."
		},
		{ q: 'Can you crawl my list of sites?', a: "No. The Data API fetches only the URLs you send, one per request. It doesn't follow links or map sites." },
		{ q: 'What about training?', a: "Training has its own processing mode and its own agent. Beyond preview data, it needs the site's opt-in." }
	];
</script>

<PageMeta
	title="Data API: structured URL data, responsibly sourced | Iframely"
	description="URL data for automated systems and AI: titles, images, entities, excerpts and up to full Markdown, fetched by an agent that respects publishers. Same price as previews."
/>

<!-- The hero, built as /embeds's (the rule for the product pages, 2026-11-30): no tag over the heading; heading,
     text and buttons in one column; the scene under them, as wide as the page. The scene is the figure the demo
     asks for: one shared link going two ways, a preview card for a person and labelled data for a system
     (components/DataHero.svelte). -->
<Hero
	product
	balance
	endpoint="iframe.ly/api/data"
	title="Structured URL data, responsibly sourced"
	sub="For your automated systems, Iframely fetches each link with a dedicated agent that respects publishers. You get titles and preview images, entities and excerpts, up to full Markdown, plus a record of what you can use as a good web citizen."
>
	<Button href="#signup">Get an API key</Button>
	<!-- the hero's buttons are /embeds's on every product page (2026-11-30; the demo's second was "Which API do I
	     need?", to block 01, #which-api) -->
	<Button href="/try" variant="secondary">Try a link</Button>
	{#snippet below()}<DataHero />{/snippet}
</Hero>

<!-- The page's rhythm is /embeds's: 128px between any two blocks; the first block has 48px above. -->

<!-- 01, preview or processing: the section's text beside the heading, then the copy's five processing modes as
     five plain cards in a row: name, what it is for, its value in a request (components/ModeCards.svelte). -->
<section id="which-api" class="wrap scroll-mt-[calc(var(--header-h)+24px)] pt-12 pb-16">
	<BlockHead num="01" tag="Modes" title="Automated processing starts with goodwill. It costs you nothing.">
		<!-- (one paragraph since the evening of 2026-12-02, at the user's word: the copy's two run together. Twice
		     that evening its last sentence was tried as a small note under the cards, and twice it came back here.
		     That sentence was the copy's "Your mode also shapes what you get back: we apply each site's signals for
		     that purpose."; the user asked for it to fit one line, so it is cut short: OUR WORDING.) -->
		<!-- ("processing modes" is a link to the docs' page of that name, /docs/processing-modes, at the user's word) -->
		<p class="t-body text-tagline">
			Previews are for people. Everything else is automated processing, and sites need to know what kind. Iframely
			makes that easy with <a href="/docs/processing-modes">processing modes</a>. Choose the one that fits, once in your settings or with each request,
			and we pass it on to the site behind each link. Your mode also shapes what you get back from each site.
		</p>
	</BlockHead>
	<!-- (from lg the cards start 52px higher than a block's figure does elsewhere, 4px under the text's foot and not
	     56px: the row goes down from the top left, so its first cards are under the short heading, far from it,
	     and only the last ones are under the text, the third 44px under it) -->
	<!-- (five explorations of the cards were tried under them that evening, and all dropped at the user's word: a
	     line along the steps, a mark for each mode, two levels, each mode's defaults as ticks, no cards) -->
	<div class="mt-14 lg:mt-1"><ModeCards items={modes} /></div>
</section>

<!-- 02, what you get: the answer as a tall window in the page's middle, and the four kinds of content in the
     margins as notes, each joined to its part of the answer; the first part is the Preview API's, in grey, the
     other three the Data API's, in blue (components/ResponseFigure.svelte). -->
<section id="what-you-get" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="02" tag="Response" title="The Data API takes the Preview API further">
		<p class="t-body text-tagline">
			Every processing mode starts with the data you know from <a href="/preview-api">previews</a>. Depending on what your software does and
			what the site allows, the Data API adds the rest.
		</p>
	</BlockHead>
	<div class="mt-14"><ResponseFigure items={content} /></div>
</section>

<!-- 03, responsibly sourced: the handshake as a line across the page with its three steps on it, in the manner of
     /embeds's timeline (components/SourcingLine.svelte): under each step its text, then what it puts on the wire;
     the signals are the third step's lines. The user's choice of three tries, 2026-12-02 (the other two: one
     window in three panes; no figure, the signals as a row of pills). The section's three links are gone, at the
     user's word ("Verify our agents", "See how we compare", "See the defaults for each processing mode"), and so
     is the copy's line over the signals ("Signals that Iframely respects and passes on to you:"). -->
<section id="good-citizen" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="03" tag="Sourcing" title="Good guests are welcome back">
		<p class="t-body text-tagline">
			Iframely's Data API agents are well-behaved, never use brute force, and always lead with a handshake:
		</p>
	</BlockHead>
	<div class="mt-14"><SourcingLine items={handshake} {signals} /></div>
	<!-- (Six more tries stood under the figure on 2026-12-02 and went, at the user's word: A, an exchange between two
	     rails; B, wraps round the request; C, a guest book, all "too busy and complicated"; D, plain columns; E, one
	     card of three rows; F, the line stripped to dots. The figure above was kept and iterated on instead: badges,
	     the last column under the tagline, and at the line's end "Record + Data", which was try G and took the
	     figure's place: "keep G only".) -->
</section>

<!-- 04, the record: the block as block 02 is, its head across the page and under it an annotated figure
     (components/RecordFigure.svelte): the record in the page's middle, its three parts named in the left margin, and
     in the right margin the verdicts it gives, each joined to its line. It was try E of 2026-12-02 ("reimplement
     like 02 but with some new twist", the user's) and took the block: "keep only E".
     Before it, the same day: two halves, the text on the left and the record on the right in a plain window, with
     notes in the code (RecordCode, itself the choice of three tries: three rows across the page; the records kept,
     as a table); under it three tries that were not code and went ("don't like any explorations": a question and
     its answer in a sentence; the decision as a grid; the record as a sum of three tiles) and a fourth, the same
     window with its field names in the blue.
     The copy's small line, "Publishers can generate the same record to verify access to their pages.", is gone at
     the user's word (it stood under the text, then under the tagline, then under the figure as its caption); so is
     the section's link, "How the record works", to /docs/data-api. -->
<section id="record" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<BlockHead num="04" tag="Record" title="Every result explains itself">
		<p class="t-body text-tagline">
			Each response comes with a short record: the processing mode you declared, the signals found for the page,
			and what was allowed and why. Keep it with the data. When someone asks whether you were allowed to use it,
			you have the answer.
		</p>
	</BlockHead>
	<div class="mt-14"><RecordFigure /></div>
</section>

<!-- The demo's FAQ ("Good to know", three questions), built as /pricing's: the heading in the left column, the
     questions as a list that opens in the right (components/Faq.svelte). Over the call to action since late on
     2026-12-02, at the user's word ("move faq"): the last doubts first, and the page ends on the blue block, as
     /embeds and /preview-api do. (It was under the call to action, as in the demo, and off the page for an hour.) -->
<section id="faq" class="wrap scroll-mt-[calc(var(--header-h)+24px)] py-16">
	<div class="grid gap-x-16 gap-y-8 lg:grid-cols-[1fr_1.5fr]">
		<div>
			<h2 class="t-h2 text-fg">Good to know</h2>
			<!-- DRAFT, 2026-12-02: ours, not the demo's (its FAQ has a heading only). Set as the blocks' taglines are,
			     and its link as theirs (black over a light grey underline; routes/layout.css), at the user's word; it was
			     /pricing's smaller grey note with a blue link. -->
			<p class="t-body mt-5 text-pretty text-tagline">
				What the Data API will and won't do with the links you send. Something else on your mind?
				<a href="/help#contact">Ask our team</a>.
			</p>
		</div>
		<Faq items={faq} />
	</div>
</section>

<!-- The closing call to action: the home page's blue block as it is there (components/CtaWindow.svelte, plain and
     stacked: its heading, its text, its two buttons, the AI assistants to ask about Iframely at its right). -->
<div class="wrap mt-16 mb-16">
	<CtaWindow
		plain
		stack
		title="Start with one URL"
		text="Get a free key and try your first URL in a minute, or check a link without signing up."
		buttons={[
			['Get API key', '#signup'],
			['Check URL', '/try']
		]}
	>
		{#snippet aside()}<AskStrip />{/snippet}
	</CtaWindow>
</div>
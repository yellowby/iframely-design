<script lang="ts">
	import Hero from '#lib/components/Hero.svelte';
	import Section from '#lib/components/Section.svelte';
	import Button from '#lib/components/Button.svelte';
	import Placeholder from '#lib/components/Placeholder.svelte';
	import Stats from '#lib/components/Stats.svelte';
	import Cta from '#lib/components/Cta.svelte';
	import PageMeta from '#lib/components/PageMeta.svelte';
	import Scene from '#lib/components/Scene.svelte';

	// The Publisher Console page, content refreshed 2026-12-02.
	// Copy: the iframely-marketing demo site as of 2026-12-02 (demos/website, /publishers; plans/website/
	// publishers-page-copy.md, ready 2026-11-30), word for word and in its order: the hero, What Iframely does,
	// Iframely activity, Content policy and rules, Help and resources, In good hands, and "Let's work together".
	// The demo's internal notes are not here.
	// Design: this page's own, as it was before the refresh (Section, white cards, Placeholder figures, Stats, the
	// closing Cta band); the hero keeps the home page's Console scene in place of the demo's placeholder.
	// Gone with the old copy, on the copy's own decision ("Left out on purpose"): the three agents' table, the
	// robots.txt / Content Signals generator, the verification cards, the FAQ, and the blue call to action under
	// the hero. The previous page is in git.

	const card = 'rounded-xl border border-ink-100 bg-white p-5';

	// "What Iframely does": the Console's four views of one URL
	const views = [
		['Debug view', 'See what Iframely sees: source data and signals.'],
		['Card preview', 'Check how your preview looks for all developers by default.'],
		['Rich media', 'Test your players, demos, forms and other interactives.'],
		['Data API', 'Verify how automated systems receive your data.']
	];
	// "Iframely activity"
	const activity = [
		['Over time and in real time', 'See how often our agents fetch your pages and for which apps, with a live view of individual URLs.'],
		['Web Bot Auth and transitive trust', 'Every request is signed and names its agent, mode and app, so your logs and bot rules can tell them apart.'],
		['Tell us what changed', "After a redesign, mark your whole site or a section as changed, and we'll fetch each page fresh the next time an app asks."]
	];
	// "Content policy and rules": the signals a site publishes in its code, as names only
	const signals = ['robots.txt', 'Content Signals', 'Robots meta tags', 'Creative Commons', 'RSL', 'llms.txt', 'Paywall markers'];
	// "Help and resources": three columns, each with its links ([label, href])
	const resources = [
		{
			title: 'Check your site',
			text: 'Understand how Iframely sees your content and what we show to end-users by default.',
			links: [
				['Preview your card', '/try'],
				['Debug what our agent gets', '/tools/url-debugger'],
				['Optimise your website for previews', '/docs/webmasters']
			]
		},
		{
			title: 'Rich media',
			text: 'Embed your interactives on Iframely. Get your iframes or HTML discovered and recognised.',
			links: [
				['Iframely protocol for publishing', '/docs/publish'],
				['See if you are already supported', '/domains'],
				['Request a review to get listed', '/qa/request']
			]
		},
		{
			title: 'Troubleshoot',
			text: 'Make sure Iframely can reach your content reliably — and get in touch if needed.',
			links: [
				['Allow Iframely on your network', '/docs/allowlisting'],
				['See the technical checklist', '/docs/webmasters#troubleshoot-iframely-robots-access'],
				['Report abuse, or ask for help', '/help#contact']
			]
		}
	];
</script>

<PageMeta
	title="Publisher Console: mission control for your website on Iframely | Iframely"
	description="If you have URLs, they will be shared through Iframely, if not already. The free Publisher Console lets you verify how your site is represented on Iframely, and shape how it's used and by whom."
/>

<Hero
	eyebrow="Publisher Console"
	product
	title="Mission control for your website on Iframely"
	sub="If you have URLs, they will be shared through Iframely, if not already. The free Publisher Console lets you verify how your site is represented on Iframely, and shape how it's used and by whom."
>
	<Button href="#signup-publisher">Sign up as a publisher</Button>
	<Button href="/help#contact" variant="quiet">Just ask us for help →</Button>
	<!-- the home page's Console scene, under the copy, as the wall of embeds on /embeds (the demo asks for the
	     Console for one domain here: a page as Iframely represents it, recent requests, the content policy) -->
	{#snippet below()}<Scene scene="pub" class="min-h-[480px]" />{/snippet}
</Hero>

<!-- What Iframely does (the hero's "verify"): the four views as cards on the left, the URL checker on the right -->
<Section
	id="how-it-works"
	tone="muted"
	eyebrow="What Iframely does"
	title="It all starts with a URL. See what developers get."
	intro="Iframely powers thousands of apps with link previews, rich media or web data. People share your links with other people or systems, and we deliver your URLs around the world."
>
	<div class="grid gap-10 lg:grid-cols-[1fr_1.1fr] lg:items-start">
		<ul class="grid gap-4">
			{#each views as [t, x] (t)}
				<li class={card}>
					<h3 class="font-semibold">{t}</h3>
					<p class="mt-2 text-[15px] text-ink-600">{x}</p>
				</li>
			{/each}
		</ul>
		<Placeholder
			label="Publisher Console URL checker: one of your URLs in the debug view (where each piece of data comes from, with its signals and permissions), and tabs for the card preview, rich media and the Data API under each use"
			class="aspect-[4/3]"
		/>
	</div>
	<div class="mt-8 flex flex-wrap items-center gap-x-6 gap-y-3">
		<Button href="#signup-publisher">See your pages in the Console</Button>
		<p class="text-ink-700">
			Rather not create an account? Try the public <a href="/tools/url-debugger" class="text-brand-700 underline">URL debugger</a>
			and <a href="/try" class="text-brand-700 underline">preview tool</a>.
		</p>
	</div>
</Section>

<!-- Iframely activity (the hero's "by whom"): the section above, mirrored, the figure on the left -->
<Section
	id="activity"
	eyebrow="Iframely activity"
	title="Always know when Iframely visits"
	intro="Follow our visits, tell our requests apart in your own logs, and let us know when your site changes."
>
	<div class="grid gap-10 lg:grid-cols-[1.1fr_1fr] lg:items-start">
		<ul class="grid gap-4 lg:order-last">
			{#each activity as [t, x] (t)}
				<li class={card}>
					<h3 class="font-semibold">{t}</h3>
					<p class="mt-2 text-[15px] text-ink-600">{x}</p>
				</li>
			{/each}
		</ul>
		<Placeholder
			label="Publisher Console activity for one domain: an overview of requests over time by app, the live view of URLs as they're fetched, and marking the whole site or a section as changed"
			class="aspect-[4/3]"
		/>
	</div>
	<p class="mt-8 text-lg font-semibold">One URL at a time, never a crawl.</p>
	<p class="mt-4 flex flex-wrap gap-x-6 gap-y-2 text-sm font-medium">
		<a href="/verification" class="text-brand-700">Verify our agents →</a>
		<a href="/docs/publishers" class="text-brand-700">About our agents →</a>
	</p>
</Section>

<!-- Content policy and rules (the hero's "shape"): what a site says in its code, then what the Console changes
     with no code; the default access matrix on the right -->
<Section
	id="settings"
	tone="muted"
	eyebrow="Content policy and rules"
	title="Your content, your controls. Code or no code."
	intro="Iframely follows the signals you already publish in your code. In the Console, change what each processing mode gets, and how we fetch your pages, with no code."
>
	<div class="grid gap-10 lg:grid-cols-[1fr_1.1fr] lg:items-start">
		<div class="grid gap-4">
			<p class="t-label text-faint">In your code</p>
			<div class={card}>
				<h3 class="font-semibold">Signals</h3>
				<ul class="mt-3 flex flex-wrap gap-2 text-[15px] text-ink-700">
					{#each signals as s (s)}
						<li class="rounded-md bg-ink-50 px-3 py-1.5">{s}</li>
					{/each}
				</ul>
				<p class="mt-4 flex flex-wrap gap-x-5 gap-y-1 text-sm font-medium">
					<a href="/docs/content-policy" class="text-brand-700">How each signal is applied →</a>
					<a href="#automated-processing" class="text-brand-700">Automated Processing Terms →</a>
				</p>
			</div>
			<p class="t-label mt-4 text-faint">In the Console</p>
			<div class={card}>
				<h3 class="font-semibold">Content policy</h3>
				<p class="mt-2 text-[15px] text-ink-600">Open up more, or ask for less, for any processing mode, section of your site or app.</p>
			</div>
			<div class={card}>
				<h3 class="font-semibold">Robot configuration</h3>
				<p class="mt-2 text-[15px] text-ink-600">
					Have our agents render JavaScript, include microformats and send a header of your choice. Block or allow
					access, for a specific app or entirely, without changing your robots.txt (coming soon).
				</p>
			</div>
		</div>
		<Placeholder
			label="Default access matrix: the five processing modes (Assist, Discover, Search, AI-Input, Training) against metadata, links, structured data, excerpt and full text, with the documented defaults (AI-Input gets no excerpt; Training gets metadata and links only), and one cell changed by a rule for a section or an app"
			class="aspect-[4/3]"
		/>
	</div>
	<div class="mt-8 flex flex-wrap items-center gap-x-6 gap-y-3">
		<Button href="#signup-publisher">Claim your domain</Button>
		<p class="text-sm text-ink-500">Verify it through DNS, or get read-only access with an email address at your domain.</p>
	</div>
</Section>

<!-- Help and resources: the Console is optional; three columns of tools and docs, and one button to a person -->
<Section
	id="resources"
	eyebrow="Help and resources"
	title="The Console is optional. We're here to help."
	intro="Prefer a human touch? Our team can do everything the Console does, for you. The tools and documentation below are yours to share with your team."
>
	<ul class="grid gap-6 md:grid-cols-3">
		{#each resources as c (c.title)}
			<li class="{card} flex flex-col">
				<h3 class="font-semibold">{c.title}</h3>
				<p class="mt-2 text-[15px] text-ink-600">{c.text}</p>
				<p class="mt-auto flex flex-col gap-1 pt-4 text-sm font-medium">
					{#each c.links as [label, href] (label)}<a {href} class="text-brand-700">{label} →</a>{/each}
				</p>
			</li>
		{/each}
	</ul>
	<div class="mt-8">
		<Button href="/help#contact">Talk to our team</Button>
	</div>
</Section>

<!-- In good hands: trust on three sides as cards, then today's figures. (One dark band in the demo, with "Let's
     work together" inside it; here the page's light ground and its own closing band, components/Cta.svelte.) -->
<Section
	id="proof"
	tone="muted"
	eyebrow="In good hands"
	title="Part of the web since 2012"
	intro="Behind Iframely is a team you can talk to, helping publishers, networks and apps person to person. Over the years, that has earned us trust on all sides."
>
	<div class="grid gap-4 md:grid-cols-3">
		<div class={card}>
			<h3 class="font-semibold">Publishers let us in</h3>
			<p class="mt-2 text-ink-600">
				<a href="https://www.wsj.com/robots.txt" class="text-brand-700 underline">WSJ</a> and
				<a href="https://www.reuters.com/robots.txt" class="text-brand-700 underline">Reuters</a> name us in their robots.txt.
			</p>
		</div>
		<div class={card}>
			<h3 class="font-semibold">Networks know us</h3>
			<p class="mt-2 text-ink-600">Cloudflare, Akamai, AWS and DataDome list our Preview Agent as a verified bot.</p>
		</div>
		<div class={card}>
			<h3 class="font-semibold">Apps credit us</h3>
			<p class="mt-2 text-ink-600">Notion and GitBook name Iframely as the source of their embeds.</p>
		</div>
	</div>
	<div class="mt-10">
		<Stats
			items={[
				{ value: '6,000+', label: 'Products use Iframely' },
				{ value: '6.5B', label: 'Requests a month' },
				{ value: '1,900', label: 'Providers' }
			]}
		/>
	</div>
</Section>

<Cta
	title="Let's work together"
	text="We love to connect with publishers about shaping how their content is represented on Iframely."
>
	<Button href="#signup-publisher">Claim your domain</Button>
	<Button href="/try" variant="secondary">Check your URLs</Button>
</Cta>

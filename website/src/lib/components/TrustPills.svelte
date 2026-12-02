<script lang="ts">
	// A row of pills for the figure of /preview-api's Trust block (components/TrustStrip.svelte, which uses the
	// first two sets; the third was for tries of 2026-12-01 that went), one of three sets:
	//   yours   what stays behind Iframely: quiet grey pills, a mark at each (a lock, a shield, a cloud)
	//   theirs  what vouches for Iframely's agent at a site: white pills, a blue tick at each
	//   audit   Iframely's own audit: one white pill, a blue shield
	// Before the pills a word in the mono says what they are; with `cap` off it is only for screen readers.
	// `end` puts the row at its box's right end from md (for a row that leans on a line at its right).
	// The pills are words; they are not the companies' logos. The names are the copy's, "never exposed" is ours.
	type Side = 'yours' | 'theirs' | 'audit';
	let { side, cap = true, end = false }: { side: Side; cap?: boolean; end?: boolean } = $props();

	// The marks, the designer's own set of 2026-12-02 (24px drawings, a 1.5 line with square ends; here at 18px, the line 1.8).
	// Seven came; the grey pills use three, one each. The other four are the same lock with a keyhole, the same
	// shield with a tick, the same cloud with a tick (the first try for the network) and a lower, flatter cloud
	// (the second), kept here to swap in by name.
	const ICONS = {
		lock: 'M8 8.5V6.5C8 3 9.79086 2 12 2C14.2091 2 16 3 16 6.5V8.5M9 9H15C19 9 20 10 20 14V17C20 21 19 22 15 22H9C5 22 4 21 4 17V14C4 10 5 9 9 9Z',
		lockKey:
			'M12 14V17M8 8.5V6.5C8 3 9.79086 2 12 2C14.2091 2 16 3 16 6.5V8.5M9 9H15C19 9 20 10 20 14V17C20 21 19 22 15 22H9C5 22 4 21 4 17V14C4 10 5 9 9 9Z',
		shield: 'M20.0004 6L12 2L4 6C4 12.6667 6.00012 18.6667 12.0001 22C18.0002 18.6667 20.0004 12.6667 20.0004 6Z',
		shieldCheck:
			'M16.0002 4L12 2L4 6C4 12.6667 6.00012 18.6667 12.0001 22C15.7886 19.8953 17.9824 16.7275 19.085 13M8.5 10.5L12 14L20.5 5.5',
		cloud:
			'M6.00081 10.0999C3.71817 10.5628 2 12.5808 2 15C2 17.7614 4.23858 20 7 20H16C19.3137 20 22 17.3137 22 14C22 11.2925 20.2066 9.0038 17.7429 8.25707C16.9962 5.79338 14.7075 4 12 4C8.69107 4 5.94684 6.79257 6.00081 10.0999Z',
		cloudLow:
			'M2 12C2 15.866 5.13401 19 9 19H18C20.2091 19 22 17.2091 22 15C22 12.7909 20.2091 11 18 11C17.3833 11 16.7992 11.1396 16.2776 11.3888L15.958 11.229C15.5742 7.72578 12.6054 5 9 5C5.13401 5 2 8.13401 2 12Z',
		cloudCheck:
			'M9.5 13.6176L11.42 15.5L15.5 11.5M2 15C2 12.5808 3.71817 10.5628 6.00081 10.0999C5.94684 6.79257 8.69107 4 12 4C14.7075 4 16.9962 5.79338 17.7429 8.25707C20.2066 9.0038 22 11.2925 22 14C22 17.3137 19.3137 20 16 20H7C4.23858 20 2 17.7614 2 15Z'
	};
	type Icon = keyof typeof ICONS;

	// (a name, and its mark; the ticked pills have a tick and no mark)
	const SETS: Record<Side, { cap: string; names: [string, Icon?][] }> = {
		yours: {
			cap: 'never exposed',
			names: [
				['Your servers', 'lock'],
				["Your users' IPs", 'shield'],
				['Your network', 'cloud']
			]
		},
		// (DataDome was the fourth until 2026-12-02; the copy names it with the other two. Until late 2026-12-02
		// the three were Web Bot Auth, Cloudflare, AWS: the user put "Content Signals" in AWS's place, and
		// Cloudflare at the end. For a moment it was "Content Signals & modes", for the processing modes.)
		theirs: { cap: 'verified and respectful', names: [['Web Bot Auth'], ['Content Signals'], ['Cloudflare']] },
		audit: { cap: 'audited', names: [['SOC 2 Type II', 'shield']] }
	};
	const set = $derived(SETS[side]);
</script>

<p class="pills" class:end>
	<span class:cap class:sr-only={!cap}>{set.cap}</span>
	{#each set.names as [name, icon] (name)}
		<span class="pill" class:quiet={side === 'yours'}>
			{#if side === 'theirs'}
				<span class="tick"><svg width="8" height="8" viewBox="0 0 10 10" fill="none"><path d="M2 5.200 4.200 7.400 8 3" stroke="#fff" stroke-width="1.700" stroke-linecap="round" stroke-linejoin="round" /></svg></span>
			{:else if icon}
				<svg class="shield" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="square"><path d={ICONS[icon]} /></svg>
			{/if}
			{name}
		</span>
	{/each}
</p>

<style>
	.pills {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 10px;
	}
	@media (min-width: 768px) {
		.pills.end {
			justify-content: flex-end;
		}
	}
	.cap {
		margin-right: 4px;
		font:
			11px/1 var(--ff-mono),
			ui-monospace,
			monospace;
		color: var(--color-faint);
	}
	/* (a size up on 2026-12-02: they were 13px, with 6px over and under the word and 14px marks) */
	.pill {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		padding: 9px 14px 9px 11px;
		border-radius: 8px;
		background: #fff;
		box-shadow:
			0 0 0 1px rgb(0 0 0 / 0.08),
			0 1px 2px rgb(0 0 0 / 0.04);
		font-size: 14px;
		line-height: 1.2;
		font-weight: 500;
		color: var(--color-fg);
		white-space: nowrap;
	}
	/* a mark: 18px, its line 1.8 of the drawing's 24 (about 1.35px; 16px and 1px at first). A pixel of it hangs
	   over the line at the top and at the bottom, so the pill is as tall as the ones with a tick. */
	.shield {
		flex: none;
		margin: -1px 0;
		color: var(--color-rich);
	}
	/* what stays behind: no white, no shadow, grey words */
	.pill.quiet {
		background: rgb(0 0 0 / 0.045);
		box-shadow: none;
		color: var(--color-mute);
	}
	.pill.quiet .shield {
		color: var(--color-faint);
	}
	.tick {
		display: grid;
		flex: none;
		place-items: center;
		width: 16px;
		height: 16px;
		border-radius: 999px;
		background: var(--color-rich);
	}
</style>

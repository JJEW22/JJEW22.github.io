<!-- src/routes/WealthlessWizards/+page.svelte -->
<!--
	Wealthless Wizards: the prequel to the Wealthy Wizards board game. A first
	draft of its rules, pulled together from the "Dunegeon run" half of the design
	notes. Hidden: nothing links here except /WealthyWizards, and it asks not to
	be indexed.

	Some details come from the older (2021–22) prequel design docs. Where those
	disagree with the notes, the notes win and the older version is shown as an
	"Earlier draft" option.

	Almost all of this is still ideas, not decisions. Where the notes give more
	than one option they're listed side by side as "Options", and anything with
	no answer yet is tagged "Open".

	Each tab's content is its own component in $lib/wizards/wealthless/; this
	page only owns the tab bar and which tab is showing. Tabs that cross-link
	get pickTab as a prop.

	The Notes tab is the Wealthless half of $lib/wizards/notes.txt, as written.
	The styles live in $lib/wizards/wizards.css, shared with /WealthyWizards.
-->
<script lang="ts">
	import { onMount } from 'svelte';
	import { resolve } from '$app/paths';
	import '../../app.css';
	import '$lib/wizards/wizards.css';
	import NotesView from '$lib/wizards/NotesView.svelte';
	import { wealthlessNotes } from '$lib/wizards/notes';
	import OverviewTab from '$lib/wizards/wealthless/OverviewTab.svelte';
	import GameplayTab from '$lib/wizards/wealthless/GameplayTab.svelte';
	import RulesTab from '$lib/wizards/wealthless/RulesTab.svelte';
	import FateTab from '$lib/wizards/wealthless/FateTab.svelte';
	import SpellsTab from '$lib/wizards/wealthless/SpellsTab.svelte';
	import EpithetsTab from '$lib/wizards/wealthless/EpithetsTab.svelte';
	import WizardsTab from '$lib/wizards/wealthless/WizardsTab.svelte';
	import UnitsTab from '$lib/wizards/wealthless/UnitsTab.svelte';
	import TraitsTab from '$lib/wizards/wealthless/TraitsTab.svelte';
	import ItemsTab from '$lib/wizards/wealthless/ItemsTab.svelte';
	import WorldTab from '$lib/wizards/wealthless/WorldTab.svelte';
	import MonstersTab from '$lib/wizards/wealthless/MonstersTab.svelte';

	// overview | gameplay | rules | fate | spells | wizards | units | epithets | traits | items | world | monsters | notes. Kept in the URL hash so
	// a reload stays on the same tab.
	const TABS = [
		{ id: 'overview', label: 'Overview' },
		{ id: 'gameplay', label: 'Gameplay' },
		{ id: 'rules', label: 'Rules draft' },
		{ id: 'fate', label: 'Fate & religion' },
		{ id: 'spells', label: 'Spells' },
		{ id: 'wizards', label: 'Wizards' },
		{ id: 'units', label: 'Units' },
		{ id: 'epithets', label: 'Epithets' },
		{ id: 'traits', label: 'Traits' },
		{ id: 'items', label: 'Items' },
		{ id: 'world', label: 'World & legends' },
		{ id: 'monsters', label: 'Monsters' },
		{ id: 'notes', label: 'Notes' }
	];
	let tab = 'overview';

	onMount(() => {
		const hash = location.hash.slice(1);
		if (TABS.some((t) => t.id === hash)) tab = hash;
	});

	function pickTab(t: string) {
		tab = t;
		history.replaceState(history.state, '', t === 'overview' ? location.pathname : `#${t}`);
	}
</script>

<svelte:head>
	<title>Wealthless Wizards</title>
	<meta name="robots" content="noindex" />
</svelte:head>

<div class="wizards">
	<div class="container">
		<main>
			<header class="hero">
				<p class="eyebrow">A video game · draft</p>
				<h1>Wealthless Wizards</h1>
				<p class="tagline">
					The journey to the City of Gold, and a discussion of who we hurt along the way.
				</p>
			</header>

			<div class="tabs" role="tablist">
				{#each TABS as t (t.id)}
					<button
						type="button"
						role="tab"
						class="tab"
						class:active={tab === t.id}
						aria-selected={tab === t.id}
						on:click={() => pickTab(t.id)}
					>
						{t.label}
					</button>
				{/each}
			</div>

			{#if tab === 'overview'}
				<OverviewTab />
			{:else if tab === 'gameplay'}
				<GameplayTab {pickTab} />
			{:else if tab === 'rules'}
				<RulesTab {pickTab} />
			{:else if tab === 'fate'}
				<FateTab {pickTab} />
			{:else if tab === 'spells'}
				<SpellsTab {pickTab} />
			{:else if tab === 'epithets'}
				<EpithetsTab />
			{:else if tab === 'wizards'}
				<WizardsTab {pickTab} />
			{:else if tab === 'units'}
				<UnitsTab {pickTab} />
			{:else if tab === 'traits'}
				<TraitsTab {pickTab} />
			{:else if tab === 'items'}
				<ItemsTab {pickTab} />
			{:else if tab === 'world'}
				<WorldTab {pickTab} />
			{:else if tab === 'monsters'}
				<MonstersTab {pickTab} />
			{:else}
				<NotesView blocks={wealthlessNotes}>
					<p class="intro">
						Every Wealthless Wizards note, as written. The board game's notes are on the
						<a href={resolve('/WealthyWizards')}>Wealthy Wizards page</a>.
					</p>
				</NotesView>
			{/if}
		</main>
	</div>
</div>

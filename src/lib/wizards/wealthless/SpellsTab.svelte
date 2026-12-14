<!-- src/lib/wizards/wealthless/SpellsTab.svelte -->
<!-- The "Spells" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article class="rules">
	<p class="intro">
		The spell schools, and individual spells as they get designed. How spells are learned is in the <button
			type="button"
			class="link"
			on:click={() => pickTab('rules')}>rules draft</button
		>.
	</p>

	<section>
		<h2>Spell schools</h2>
		<div class="table-wrap">
			<table>
				<thead><tr><th>School</th><th>Focus</th></tr></thead>
				<tbody>
					<tr
						><td><b>Fire</b></td><td
							>Damage and destruction, and forging. Pylion is better with it.</td
						></tr
					>
					<tr><td><b>Ice</b></td><td>Protection and slowing.</td></tr>
					<tr
						><td><b>Water</b></td><td>Crowd control. <span class="open">Open</span> The details.</td
						></tr
					>
					<tr>
						<td><b>Nature</b></td>
						<td>Map interaction and control. Pantheism's tenets lean nature.</td>
					</tr>
					<tr>
						<td><b>Holy</b></td>
						<td>
							Mutual benefit and equality (think paladin): bringing fate up and onto your side,
							though equality can also mean bringing people down to your level. One of the two most
							religious schools.
						</td>
					</tr>
					<tr>
						<td><b>Dark</b></td>
						<td>
							Chaos, anti-fate and stolen power: high power, at a cost other than mana. The other
							most religious school.
						</td>
					</tr>
					<tr><td><b>Arcane</b></td><td>All-round. Bex is better with it.</td></tr>
				</tbody>
			</table>
		</div>
		<p class="aside">
			Most religious tenets are holy or dark (see
			<button type="button" class="link" on:click={() => pickTab('fate')}>Fate & religion</button>).
			<span class="open">Open</span> Which schools are opposites.
		</p>
	</section>

	<section>
		<h2>Keywords</h2>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Keyword</th><th>Effect</th></tr></thead>
				<tbody>
					<tr>
						<td><b>Forceful</b></td>
						<td>
							Your strength is added to it. It can go on any spell or attack, and most weapon
							strikes have it. It replaces the old physical spell school.
						</td>
					</tr>
					<tr>
						<td><b>Fleeting</b></td>
						<td>
							Discarded at the end of the turn if you haven't played it.
							<span class="open">Open</span> The name, and whether it's the same as ethereal.
						</td>
					</tr>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Spells</h2>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Spell</th><th>Rarity</th><th>Effect</th></tr></thead>
				<tbody>
					<tr>
						<td><b>Resurrection</b></td>
						<td>Mythical</td>
						<td>
							Played automatically when you die. You come back to life at half health, and 1 of your
							prosperity flips to doom.
						</td>
					</tr>
					<tr>
						<td><b>Repent</b></td>
						<td><span class="open">Open</span></td>
						<td>Costs mana. Convert 1 doom to prosperity. Exhaust.</td>
					</tr>
				</tbody>
			</table>
		</div>
		<p class="aside">
			Resurrection is the only way back from death (see
			<button type="button" class="link" on:click={() => pickTab('fate')}>Fate</button>).
			<span class="open">Open</span> Whether it has to be in your hand or just in your deck, whether
			it exhausts, and what happens if you have no prosperity to flip.
		</p>
	</section>
</article>

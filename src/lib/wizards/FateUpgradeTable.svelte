<!-- src/lib/wizards/FateUpgradeTable.svelte -->
<!--
	The faith cost of each fate upgrade, for the Fate tab on /WealthlessWizards.
	Upgrading to level x costs BASE + C × x × (x − 1), where your level is your
	prosperity + doom. BASE and C start at 50 and 10, and are inputs here so the
	curve can be tried out.
-->
<script lang="ts">
	export let base = 50;
	export let c = 10;
	export let levels = 10;

	$: rows = Array.from({ length: levels }, (_, i) => {
		const x = i + 1;
		return { x, cost: upgradeCost(x, base, c) };
	}).map((row, i, all) => ({
		...row,
		total: all.slice(0, i + 1).reduce((sum, r) => sum + r.cost, 0)
	}));

	function upgradeCost(x: number, b: number, k: number) {
		return (Number(b) || 0) + (Number(k) || 0) * x * (x - 1);
	}
</script>

<div class="fate-calc">
	<label>
		BASE
		<input type="number" min="0" bind:value={base} />
	</label>
	<label>
		C
		<input type="number" min="0" bind:value={c} />
	</label>
	<span class="small">Starts at 50 and 10. Change them to see how the curve moves.</span>
</div>
<div class="table-wrap">
	<table>
		<thead>
			<tr>
				<th>Upgrading to level</th>
				<th>Faith cost (and faith cap before it)</th>
				<th>Total faith from level 0</th>
			</tr>
		</thead>
		<tbody>
			{#each rows as row (row.x)}
				<tr>
					<td>{row.x}</td>
					<td>{row.cost}</td>
					<td>{row.total}</td>
				</tr>
			{/each}
		</tbody>
	</table>
</div>

<style>
	.fate-calc {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.75rem 1rem;
		margin-bottom: 0.75rem;
	}

	label {
		display: flex;
		align-items: center;
		gap: 0.4rem;
		font-weight: 600;
	}

	input {
		width: 4.5rem;
		padding: 0.35rem 0.5rem;
		border: 1px solid #e0d2b4;
		border-radius: 6px;
		font: inherit;
		background: #fff;
	}
</style>

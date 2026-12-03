<!-- src/lib/wizards/wealthless/TraitsTab.svelte -->
<!-- The "Traits" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article class="rules">
	<p class="intro">
		Every trait so far. Wizards and units both have traits. They can be temporary or permanent, and
		how strong a trait is gets rolled, so the same trait can turn out good or bad. Gaining a trait
		makes similar, rarer ones more likely.
	</p>

	<section>
		<h2>Trait lines</h2>
		<p>
			These are what used to be units' specialties. Wizards and units both have them. Units learn
			them by doing the work, at a school, from someone on their tile who has the trait, or by
			paying a teacher (see the
			<button type="button" class="link" on:click={() => pickTab('units')}>Units</button> tab).
		</p>
		<h3>Basic traits</h3>
		<p>
			The first trait in each line. <b>Everyone has access to every basic trait's actions</b>: a
			basic trait works like being trained in a skill in D&D. Without it you can still do everything
			it covers, you just aren't very effective at it. Once you get the basic trait, you're trained.
		</p>
		<ul>
			<li>
				<b>Wizards start trained in 3.</b> It's another way they're stronger than units. Every wizard
				except Bobby Business has spellcaster as one of the 3.
			</li>
			<li>
				<b>Units start trained in at least 1</b>, and very rarely in a second one or with an
				upgrade.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> How much less effective an untrained character is.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Trait</th><th>Effect</th></tr></thead>
				<tbody>
					<tr><td><b>Farmer</b></td><td>+1 food while working a farm</td></tr>
					<tr
						><td><b>Teacher</b></td><td
							>+1 knowledge to everyone studying at their school. Might be dropped so that any unit
							can teach</td
						></tr
					>
					<tr><td><b>Builder</b></td><td>Construction goes faster</td></tr>
					<tr><td><b>Miner</b></td><td>+1 ME while working a mine</td></tr>
					<tr
						><td><b>Craftsman</b></td><td
							>Exchanges goods, like at a blacksmith. <span class="open">Open</span> Its exact effect</td
						></tr
					>
					<tr
						><td><b>Explorer</b></td><td
							>+10 movement. Wanders the map and looks after itself, with some military uses</td
						></tr
					>
					<tr><td><b>Archer</b></td><td>+1 range, and ranged attacks cost less fate</td></tr>
					<tr><td><b>Swordsman</b></td><td>+1 melee damage</td></tr>
					<tr><td><b>Defender</b></td><td>Fortifying takes 4 hours instead of 4.5</td></tr>
					<tr
						><td><b>Spellcaster</b></td><td
							>Trained in casting, and gets a bolt spell. Every wizard starts with it except Bobby
							Business, who can never get it</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<h3>Trait upgrades</h3>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Upgrade</th><th>From</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Horticulture</b></td><td>Farmer</td><td
							>Spend farming knowledge to make a resource type give +1 silver, ME or food everywhere</td
						></tr
					>
					<tr
						><td><b>Planter</b></td><td>Farmer</td><td
							>A chance to collect seed from a farmed resource and plant it somewhere new</td
						></tr
					>
					<tr
						><td><b>Programmer</b></td><td>Farmer and craftsman</td><td
							>Production carries on at night. Maybe counts as two workers</td
						></tr
					>
					<tr
						><td><b>Architect</b></td><td>Builder</td><td
							>Can start constructions and discover blueprints</td
						></tr
					>
					<tr
						><td><b>Rapid fire</b></td><td>Archer</td><td
							>Fires faster: +1 copy of their weapon and +1 draw</td
						></tr
					>
					<tr
						><td><b>Expanded learning</b></td><td>Teacher</td><td
							>Their school reaches 1 more tile</td
						></tr
					>
					<tr
						><td><b>Classroom experience</b></td><td>Teacher</td><td
							>Teaches 1 more student at a time</td
						></tr
					>
					<tr
						><td><b>Religious leader</b></td><td>Spellcaster</td><td
							>Can build holy sites: better outposts that help morale and healing, maybe with
							miracles</td
						></tr
					>
					<tr
						><td><b>Religious advancement</b></td><td>Religious leader</td><td
							>Can set up beliefs</td
						></tr
					>
					<tr
						><td><b>Elementalist</b></td><td>Spellcaster</td><td
							>Upgrades each element separately</td
						></tr
					>
					<tr><td><b>Witch</b></td><td>Spellcaster</td><td>Comes with the witch expansion</td></tr>
					<tr><td><b>Survivalist</b></td><td>Explorer</td><td>Needs 1 less food a turn</td></tr>
					<tr
						><td><b>Climber</b></td><td>Explorer</td><td
							>Uphill costs only 2, and can climb cliffs at twice the uphill cost</td
						></tr
					>
					<tr
						><td><b>Trader</b></td><td>Craftsman</td><td
							>Runs trade between places in range: moves resources between yours, or sells what you
							don't want in another city. Earns on the road, but can be attacked</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Character traits</h2>
		<p>Personal traits any wizard or unit can have, often picked up during a run.</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Trait</th><th>Effect</th><th>How you get it</th></tr></thead>
				<tbody>
					<tr
						><td><b>Scavenger</b></td><td
							>More food from traveling and from killing animals (like a deer). Often temporary</td
						><td>Picked up during a run</td></tr
					>
					<tr
						><td><b>Desert tummy</b></td><td>Raises your maximum food. Often temporary</td><td
							>Picked up during a run</td
						></tr
					>
					<tr
						><td><b>Foodie</b></td><td
							>Gains some morale from eating, doubled when the meal has spice</td
						><td><span class="open">Open</span></td></tr
					>
					<tr
						><td><b>Chef</b></td><td
							>Everyone in their group gains some morale from eating (less than a foodie), doubled
							with spice</td
						><td><span class="open">Open</span></td></tr
					>
					<tr
						><td><b>Heavy sleeper</b></td><td
							>Isn't woken by night attacks while resting, and rests a set percentage better</td
						><td><span class="open">Open</span></td></tr
					>
					<tr
						><td><b>Sluggish</b></td><td>Starts every combat with a fatigue card</td><td
							><span class="open">Open</span></td
						></tr
					>
					<tr
						><td><b>Greed</b></td><td
							>A morale boost from gaining money, with diminishing returns. Fall short of a
							threshold and it lowers morale instead</td
						><td>Bobby starts with it</td></tr
					>
					<tr
						><td><b>Adaptive learning</b></td><td
							>The first spell you cast each turn costs 1 less, until you rest</td
						><td><span class="open">Open</span></td></tr
					>
					<tr
						><td><b>Fearless</b></td><td
							>Removes the movement penalty for revealing new terrain (or reduces it for a whole
							group), but can't flee, or has to wait longer to</td
						><td><span class="open">Open</span></td></tr
					>
					<tr
						><td><b>Unnamed</b></td><td
							>Once you go through your whole deck in a fight, +1 mana (and maybe a draw) for the
							rest of it</td
						><td><span class="open">Open</span> Could be a passive instead</td></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Promotions and roles</h2>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Trait</th><th>Effect</th><th>How you get it</th></tr></thead>
				<tbody>
					<tr
						><td><b>Commander</b></td><td
							>Can give a few orders to its own corps, so you need fewer of yours</td
						><td>A promotion</td></tr
					>
					<tr
						><td><b>General</b></td><td
							>Like a commander, it can give a few orders to its own group</td
						><td>A promotion</td></tr
					>
					<tr
						><td><b>Trailblazer</b></td><td
							>Leading a corps in "follow the leader" mode, the units behind travel faster</td
						><td>A promotion</td></tr
					>
					<tr
						><td><b>Researcher</b></td><td
							>Working a library makes a book or scroll every 6 parts of day instead of 8, and they
							are 10% better</td
						><td>Earlier draft: a specialty</td></tr
					>
					<tr
						><td><b>Librarian</b></td><td
							>Works a library like the Library of Alexandria for knowledge and research, and makes
							money trading books</td
						><td><span class="open">Open</span> May be the same as researcher</td></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Unique traits</h2>
		<p>Traits from a particular wizard, place or difficulty.</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Trait</th><th>Effect</th><th>How you get it</th></tr></thead>
				<tbody>
					<tr
						><td><b>Nomad</b></td><td
							>Frank can't start or help with buildings, but pitches a tent wherever he sleeps and
							farms that tile overnight</td
						><td>Frank learns the lifestyle from traders and salesmen</td></tr
					>
					<tr
						><td><b>Super</b></td><td>+3 strength and speed during the day</td><td
							>The first wizard to reach the Fortress of Solitude</td
						></tr
					>
					<tr
						><td><b>Demigod</b></td><td>A gift from one of the 12 gods, chosen from 3</td><td
							>The first summit of Mount Olympus, for one of your party</td
						></tr
					>
					<tr
						><td><b>Sinner</b></td><td>+3 wisdom, and a penalty</td><td
							>Both wizards, once the Garden of Eden reaches 15 temptation</td
						></tr
					>
					<tr
						><td><b>Curse</b></td><td>A negative trait</td><td
							>Every wizard starts with one at the curse difficulty</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<p class="aside">
			Wisdom isn't one of the seven stats any more, so what sinner's +3 wisdom becomes is
			<span class="open">Open</span>.
		</p>
	</section>

	<section>
		<h2>Action traits</h2>
		<p>
			Actions can have traits too. The only one so far is <b>rest</b>: actions with it (like
			reading) don't drain energy.
		</p>
	</section>
</article>

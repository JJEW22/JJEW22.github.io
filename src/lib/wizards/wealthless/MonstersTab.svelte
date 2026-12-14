<!-- src/lib/wizards/wealthless/MonstersTab.svelte -->
<!-- The "Monsters" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article class="rules">
	<p class="intro">
		Every monster so far, and how they work. Monsters grow stronger as a run goes on, and the world
		is more dangerous the closer you get to the City of Gold.
	</p>

	<section>
		<h2>How monsters work</h2>
		<h3>Where they appear</h3>
		<ul>
			<li>
				<b>Unexplored land is dangerous.</b> Monsters live out in the wild. The more unexplored land
				around you, and the more dangerous it is, the more likely they are to find you.
			</li>
			<li><b>Buildings push them back.</b> Monsters spawn less near your buildings.</li>
			<li>
				<b>Biomes decide what lives there.</b> The harsh biomes near the City of Gold have their own
				(ice monsters in the arctic, stronger animals in the enchanted forest), and locations of legend
				have their own guardians.
			</li>
			<li>
				<b>They scale up.</b> Monster strength grows exponentially over a run, so a run that drags on
				gets harder.
			</li>
		</ul>
		<h3>How they attack</h3>
		<ul>
			<li>
				<b>At night</b> your units and buildings can be attacked. The odds depend on how much unexplored
				land is nearby and how dangerous it is.
			</li>
			<li>
				<b>Defending:</b> defenders get a bonus from the building they're in, and units woken up by
				an attack are <b>startled</b>. Heavy sleepers aren't woken.
			</li>
			<li>
				<b>By day</b> whoever starts a fight attacks, and it opens in attack mode, so you can go after
				monsters yourself.
			</li>
			<li>
				Fights use the normal combat rules (see
				<button type="button" class="link" on:click={() => pickTab('rules')}>Combat</button>
				in the rules draft): units stacked in corps, where the units in front protect the ones behind,
				and flanking gets past that.
			</li>
		</ul>
		<h3>What they drop</h3>
		<ul>
			<li>
				Winning a fight gives wizards knowledge and units combat experience. Monsters drop artifacts
				and silver; animals drop food.
			</li>
			<li>Killing an enemy boosts the killer's morale, and winning boosts everyone's.</li>
			<li>
				Killing a monster can change how nearby towns see you: thankful if it terrorized them, angry
				if they worshipped it.
			</li>
		</ul>
		<h3>Difficulty</h3>
		<ul>
			<li>Each difficulty level makes monsters grow 5% faster (up to 50%).</li>
			<li>
				<b>Fighting forest:</b> monsters are 10% more aggressive, and passive animals are rarer.
			</li>
			<li><b>Mother's guidance:</b> monsters start working together.</li>
			<li><b>Multiple protectors:</b> a second boss, and 5% more monsters.</li>
		</ul>
	</section>

	<section>
		<h2>Kinds</h2>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Kind</th><th>Who</th><th>Behavior</th></tr></thead>
				<tbody>
					<tr><td><b>Passive</b></td><td>Animals</td><td>Never attack. Hunted for food</td></tr>
					<tr
						><td><b>Neutral</b></td><td>Humans</td><td
							>Only attack when provoked, or when they severely dislike you</td
						></tr
					>
					<tr
						><td><b>Hostile</b></td><td>Monsters</td><td
							>Attack your units and bases, mostly at night</td
						></tr
					>
					<tr
						><td><b>Enemies of legend</b></td><td>Mini-bosses</td><td
							>Guard a place, like Slay the Spire's elites</td
						></tr
					>
					<tr
						><td><b>Final bosses</b></td><td>Guardians of the City of Gold</td><td
							>The last fight of a run</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Passive: animals</h2>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Animal</th><th>Where</th><th>Notes</th></tr></thead>
				<tbody>
					<tr
						><td><b>Deer and other game</b></td><td>Everywhere; smaller game in forests</td><td
							>Hunted for meat. Scavengers get more food from them</td
						></tr
					>
					<tr><td><b>Cattle</b></td><td>Farms and plains</td><td>Twice as much meat</td></tr>
					<tr><td><b>Sheep</b></td><td>Farms and plains</td><td>Killed for meat</td></tr>
					<tr
						><td><b>Horses</b></td><td>Wandering the plains</td><td
							>Can be ridden or work a farm, and give meat when they die</td
						></tr
					>
					<tr
						><td><b>Fish</b></td><td>Rivers and oceans</td><td
							>Maybe an endless supply. <span class="open">Open</span></td
						></tr
					>
					<tr
						><td><b>Stronger animals</b></td><td>The enchanted forest</td><td
							>Souped-up versions of normal animals</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<p>
			Some animals can join you as inhuman units instead: a dragon, a dog, or a bird that flies out
			and scouts.
		</p>
	</section>

	<section>
		<h2>Neutral: humans</h2>
		<p>
			People won't attack you unless you provoke them, or they severely dislike you. Your notoriety,
			your evil deeds and how you've treated them all count: a city that hates you on sight, or has
			a reward out for your arrest, can come after you.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Who</th><th>Where</th><th>Notes</th></tr></thead>
				<tbody>
					<tr
						><td><b>Towns and cities</b></td><td>Settlements across the map</td><td
							>Trade, quests and help. They can turn on you if you kill a monster they worshipped</td
						></tr
					>
					<tr
						><td><b>Traveling salesmen and traders</b></td><td>On the road</td><td
							>Sell rare artifacts and blueprints, then move on</td
						></tr
					>
					<tr
						><td><b>Other wizard groups</b></td><td>Brought by the king's ship</td><td
							>Settlers who may become friends or enemies</td
						></tr
					>
					<tr
						><td><b>Fur tradesmen</b></td><td>On the road</td><td
							>Travel and take pelts from slain animals</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Hostile: monsters</h2>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Monster</th><th>Where</th><th>Notes</th></tr></thead>
				<tbody>
					<tr><td><b>Fire monsters</b></td><td>Muspelheim</td><td>From Norse legend</td></tr>
					<tr
						><td><b>Ice monsters and yetis</b></td><td>The ice arctic</td><td>From Inuit legend</td
						></tr
					>
					<tr
						><td><b>Lesser beasts</b></td><td>The labyrinth</td><td
							>Roam the shifting maze with the Minotaur</td
						></tr
					>
					<tr
						><td><b>Basilisk</b></td><td>Spawned by Tom Riddle's diary</td><td
							>One of the journals you can find</td
						></tr
					>
					<tr
						><td><b>Whomping Willow monster</b></td><td>Forests</td><td
							>A tree that fights back. <span class="open">Open</span></td
						></tr
					>
					<tr
						><td><b>The Lorax</b></td><td>Forests</td><td>Comes for anyone clearing a forest</td
						></tr
					>
					<tr
						><td><b>Trolls and ghosts</b></td><td>Iceland</td><td
							>From the folk tales on the World &amp; legends tab</td
						></tr
					>
					<tr
						><td><b>Spartoi</b></td><td><span class="open">Open</span></td><td
							>Greek legend: armed warriors that spring up from sown dragon's teeth</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Enemies of legend</h2>
		<p>Mini-bosses, like Slay the Spire's elites.</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Enemy</th><th>Where</th><th>Notes</th></tr></thead>
				<tbody>
					<tr
						><td><b>The Minotaur</b></td><td>The labyrinth</td><td>Killing it gives you its horn</td
						></tr
					>
					<tr
						><td><b>The Kraken</b></td><td>The sea, maybe on the pirate quest</td><td
							>Killing it can win over the towns it was terrorizing</td
						></tr
					>
					<tr
						><td><b>The devil</b></td><td>Scholomance</td><td
							>A unique battle there. Also a final boss with the witch expansion</td
						></tr
					>
					<tr
						><td><b>Talos</b></td><td><span class="open">Open</span></td><td
							>Greek legend: the bronze giant that guarded Crete. A possible boss</td
						></tr
					>
					<tr
						><td><b>The leprechaun</b></td><td><span class="open">Open</span></td><td
							>Carries a pot of gold and is very hard to catch. Could grant a wish, with an LLM
							deciding how the wish plays out</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Final bosses</h2>
		<p>
			The City of Gold is guarded by a legendary boss, with more added in expansions. The multiple
			protectors difficulty adds a second one.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Boss</th><th>Where</th><th>Notes</th></tr></thead>
				<tbody>
					<tr><td><b>Cerberus</b></td><td>The City of Gold</td><td>A legendary guardian</td></tr>
					<tr><td><b>A dragon</b></td><td>The City of Gold</td><td>A legendary guardian</td></tr>
					<tr
						><td><b>The devil</b></td><td>The City of Gold</td><td
							>Added with Wyla's witch expansion</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Fantastic beasts of Iceland</h2>
		<p>
			From the poster in the Iceland photos. <span class="open">Open</span> Which kind each one is.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Beast</th><th>English name</th></tr></thead>
				<tbody>
					<tr><td><b>Sækýr</b></td><td>Sea cow</td></tr>
					<tr><td><b>Fjörulalli</b></td><td>Beach walker</td></tr>
					<tr><td><b>Bjarndýrakóngur</b></td><td>King of the bears</td></tr>
					<tr><td><b>Nykur</b></td><td>Water-horse</td></tr>
					<tr><td><b>Hrosshvalur</b></td><td>Horse-whale</td></tr>
					<tr><td><b>Vatnaormur</b></td><td>Water serpent</td></tr>
					<tr><td><b>Skötumóðir</b></td><td>Skate mother</td></tr>
					<tr><td><b>Selamóðir</b></td><td>Seal mother</td></tr>
					<tr><td><b>Rauðkembingur</b></td><td>Red-crest</td></tr>
					<tr><td><b>Urðarköttur</b></td><td>Ghoul cat</td></tr>
					<tr><td><b>Skeljungur</b></td><td>Shell whale</td></tr>
					<tr><td><b>Skuggabaldur</b></td><td>Shadow Baldur</td></tr>
					<tr><td><b>Öfuguggi</b></td><td>Reverse-fin trout</td></tr>
					<tr><td><b>Eiturgedda</b></td><td>Poisonous pike</td></tr>
					<tr><td><b>Múshveli</b></td><td>Mouse-whale</td></tr>
				</tbody>
			</table>
		</div>
	</section>
</article>

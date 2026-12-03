<!-- src/lib/wizards/wealthless/ItemsTab.svelte -->
<!-- The "Items" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article>
	<section>
		<h2>Artifacts</h2>
		<p>
			Found, bought, made at a blacksmith or dropped by enemies. Legendary ones whose home didn't
			spawn can still turn up with traveling salesmen.
		</p>
		<h3>Weapons</h3>
		<p>
			Each unit and wizard can have one weapon equipped. Every weapon also sets the time and fate
			cost of its <button type="button" class="link" on:click={() => pickTab('gameplay')}
				>basic strike</button
			>.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Weapon</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Elemental sword</b></td><td
							>Takes on the school of the last spell cast. Fire: +1 damage. Holy: heal every
							friendly unit 1. Ice: gain 3 shielding</td
						></tr
					>
					<tr
						><td><b>Silver rod</b></td><td>Gain a silver every time this character casts a spell</td
						></tr
					>
					<tr
						><td><b>Pickaxe</b></td><td
							>A weak weapon, but mining is 10% faster even when it isn't equipped</td
						></tr
					>
					<tr
						><td><b>Axe</b></td><td
							>A better weapon than the pickaxe, and more wood from working a forest</td
						></tr
					>
					<tr><td><b>Ballista</b></td><td>Good against cities. Heavy</td></tr>
					<tr
						><td><b>The First Wand (legendary)</b></td><td
							>In combat your spells cost no base fate (higher tiers and repeats still cost fate),
							+2 mana and +1 draw</td
						></tr
					>
					<tr
						><td><b>Golden Rod (legendary)</b></td><td
							>The first spell you cast each battle permanently becomes its golden version, and you
							find gold more often. Heavier than most</td
						></tr
					>
					<tr
						><td><b>Wand++ (legendary)</b></td><td
							>Every number in combat is 1 higher. Might be hard to build</td
						></tr
					>
					<tr><td><b>Wand of Light (legendary)</b></td><td><span class="open">Open</span></td></tr>
				</tbody>
			</table>
		</div>
		<h3>Wearables</h3>
		<p>
			Each unit and wizard can wear one or two. They give protection (knight's armor: 1 universal),
			which only applies while fortified, a unique ability (sticky gloves) or a passive (more mana,
			more damage of a type, cheaper spells, more speed).
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Wearable</th><th>Effect</th></tr></thead>
				<tbody>
					<tr><td><b>Knight's armor</b></td><td>Provides 1 universal protection</td></tr>
					<tr
						><td><b>Sticky gloves</b></td><td>A unique ability. <span class="open">Open</span></td
						></tr
					>
					<tr><td><b>Swift boots</b></td><td>+2 speed, +3 movement and +1 draw in combat</td></tr>
					<tr
						><td><b>Wings</b></td><td
							>+3 speed. Going downhill is free, and you can go down cliffs</td
						></tr
					>
					<tr><td><b>Nerd frames</b></td><td>+8 wisdom, −2 speed, −2 strength</td></tr>
					<tr
						><td><b>Wizard's hat</b></td><td
							>+1 mana in combat, and civilian spells cost 10% less</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<h3>Collectables</h3>
		<p>Carry as many as your carrying capacity allows.</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Collectable</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Journal</b></td><td
							>Quietly stores 5–50% of its holder's knowledge and research, up to about 5–40 parts
							of day's worth. Passing it to the other wizard drains it and uses a charge (1–10, or
							unlimited). Lose a run with a full journal and it can be found later</td
						></tr
					>
					<tr><td><b>Scroll</b></td><td>Read instantly for knowledge, research or a spell</td></tr>
					<tr
						><td><b>Book</b></td><td
							>Read over time (an active rest) for knowledge, research or spells. 1–5 charges, more
							than a scroll, with a better chance of rare spells and of teaching traits</td
						></tr
					>
					<tr
						><td><b>Daedalus' Journal (legendary)</b></td><td
							>Only found in the labyrinth. A book that hugely boosts knowledge and gives the
							moving-building upgrade</td
						></tr
					>
					<tr><td><b>Pillow</b></td><td>A small boost to sleep and naps. Light</td></tr>
					<tr
						><td><b>Mattress</b></td><td
							>A bigger boost to sleep and naps. Heavy, and can be left at a building</td
						></tr
					>
					<tr
						><td><b>Energy drink</b></td><td
							>+15 energy this turn, then −6 energy for each of the next 3 turns</td
						></tr
					>
					<tr
						><td><b>Lyre</b></td><td
							>An active rest that boosts the whole party's morale while taking up only one
							character</td
						></tr
					>
					<tr
						><td><b>Phone</b></td><td
							>While a wizard holds it, every place you've found that has a phone is visible</td
						></tr
					>
					<tr
						><td><b>Ender chest</b></td><td
							>Holds 150, shared between every chest. The first comes as a pair, like phones; single
							ones turn up later</td
						></tr
					>
					<tr><td><b>Backpack</b></td><td>+25 carrying capacity</td></tr>
					<tr><td><b>Plow</b></td><td>Working for food is 15% faster</td></tr>
					<tr><td><b>Hammer</b></td><td>+25% while working on a construction</td></tr>
					<tr
						><td><b>Computer</b></td><td
							>Left at a workplace, it works like a worker. Held in combat, it shows more
							information. <span class="open">Open</span> Which: expected damage, odds, a suggested move,
							your deck</td
						></tr
					>
					<tr><td><b>Aimbot</b></td><td>Spells and critical hits cost less fate</td></tr>
					<tr
						><td><b>Cauldron</b></td><td
							>Lets its carrier brew. At a brewery, brewing costs 10% less</td
						></tr
					>
					<tr><td><b>Perpetual machine (epic)</b></td><td>An endless battery</td></tr>
					<tr
						><td><b>Coupon book (legendary)</b></td><td>A sale every time you walk into a shop?</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<h3>Treasures and other items</h3>
		<p>
			Everything else the notes mention. Each wizard's own treasures (Ol' Trusty, the super compass,
			the battery and the rest) are on their cards on the Wizards tab, and the Four Treasures are on
			the World tab.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Item</th><th>Where from</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Cupid's arrow</b></td><td><span class="open">Open</span></td><td
							>Shoot it in combat (it's exhausted, and comes back after a recall effect), or use it
							out of combat to bring two people closer</td
						></tr
					>
					<tr
						><td><b>Love letter</b></td><td><span class="open">Open</span></td><td
							>Improves morale. The letter is "reigning truth"</td
						></tr
					>
					<tr
						><td><b>Cornucopia</b></td><td><span class="open">Open</span></td><td
							>Goes in any food slot for free. In the misc slot it might offer a choice, or scale up
							everything else</td
						></tr
					>
					<tr
						><td><b>Tom Riddle's diary</b></td><td>A journal you pick up</td><td
							>Spawns a basilisk</td
						></tr
					>
					<tr
						><td><b>Other people's journals</b></td><td>Found on the map</td><td
							>Finding one makes its writer more famous</td
						></tr
					>
					<tr
						><td><b>Santa's sack</b></td><td>Santa's workshop</td><td
							><span class="open">Open</span></td
						></tr
					>
					<tr
						><td><b>The Minotaur's horn</b></td><td>Kill the Minotaur in the labyrinth</td><td
							><span class="open">Open</span></td
						></tr
					>
					<tr
						><td><b>Endless wine bottle</b></td><td>Dionysus, at Olympus</td><td
							>Throw a party while resting: morale, hunger and a little rest</td
						></tr
					>
					<tr
						><td><b>Fountain of Youth water</b></td><td
							>The Fountain of Youth, once industrialized</td
						><td>Sells high. Boosts morale, or makes potions stronger</td></tr
					>
					<tr
						><td><b>Whistle</b></td><td>The General</td><td
							>Orders take less time and reach further</td
						></tr
					>
					<tr
						><td><b>Time stone</b></td><td>Thomas</td><td
							>Costs mana to use and builds up its own magic each turn, adding fast-forward and
							rewind cards</td
						></tr
					>
					<tr
						><td><b>Origin flag</b></td><td>A difficulty twist</td><td
							>Must be carried to the City of Gold. Weighs 10, and is a useless card in combat</td
						></tr
					>
					<tr
						><td><b>Crutch</b></td><td><span class="open">Open</span></td><td
							>A healing aid that speeds up passive healing</td
						></tr
					>
					<tr
						><td><b>Shields</b></td><td><span class="open">Open</span></td><td
							>Works like a weapon: powers your basic block cards, or adds a special card of its own
							based on the shield. No direction to pick</td
						></tr
					>
					<tr
						><td><b>Arrows</b></td><td><span class="open">Open</span></td><td
							>Bows might need them, and special arrows could exist</td
						></tr
					>
					<tr
						><td><b>Candles, wood and bulbs</b></td><td><span class="open">Open</span></td><td
							>Light sources that give bonuses at night</td
						></tr
					>
					<tr
						><td><b>Alcohol</b></td><td><span class="open">Open</span></td><td
							>Boosts morale, but slows learning</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Potions</h2>
		<p>
			One-use bottles, some for combat and some for outside it. Brewed from ME (better at a
			brewery), bought, or found.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Potion</th><th>Rarity</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Bomb (or FrF)</b></td><td>Common</td><td
							>10 damage to one enemy and 5 to those next to it</td
						></tr
					>
					<tr
						><td><b>Poison</b></td><td>Common / epic</td><td
							>Minor (common): 1 damage over 5 turns. Major (epic): 3 damage a turn until the enemy
							dies</td
						></tr
					>
					<tr><td><b>Carrot juice</b></td><td>Common</td><td>Permanently see 1 tile further</td></tr
					>
					<tr
						><td><b>Invisibility</b></td><td>Rare</td><td
							>Invisible to enemies for a day (5 turns)</td
						></tr
					>
					<tr><td><b>Bottle of roids</b></td><td>Rare</td><td>+1 strength, permanently</td></tr>
					<tr
						><td><b>Love potion</b></td><td>Rare</td><td
							>Instantly improves how two friendly characters get on, or how a city or trader sees
							your team</td
						></tr
					>
					<tr
						><td><b>Teleportation</b></td><td>Rare</td><td>Go anywhere you've already found</td></tr
					>
					<tr><td><b>Flight</b></td><td>Rare–epic</td><td>Five random common potion effects</td></tr
					>
					<tr><td><b>1UP</b></td><td>Epic</td><td>Revives a character the moment they die</td></tr>
					<tr><td><b>Lightning in a bottle</b></td><td>Epic</td><td>25 damage to one enemy</td></tr>
					<tr
						><td><b>Oracle juice</b></td><td>Legendary</td><td
							>Reveals the City of Gold and every tile around it</td
						></tr
					>
					<tr
						><td><b>The Big Kahuna</b></td><td>Legendary</td><td
							>Wipe out a city, or 50 damage to every enemy in a fight</td
						></tr
					>
					<tr
						><td><b>Mirror dimension</b></td><td>Legendary</td><td
							>Sends your whole group to the mirror dimension? <span class="open">Open</span></td
						></tr
					>
					<tr
						><td><b>Liquid luck</b></td><td><span class="open">Open</span></td><td
							>Everything this character does for a day has the best outcome</td
						></tr
					>
					<tr
						><td><b>Liquid mana</b></td><td><span class="open">Open</span></td><td
							>Gives 1 mana. Brew it to store mana beyond your carry-over max</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>
</article>

<!-- src/lib/wizards/wealthless/WorldTab.svelte -->
<!-- The "World & legends" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article>
	<section>
		<h2>Locations of legend</h2>
		<p>
			Places from myth and history, hidden in the fog as rumors. Finding one makes its stories grow,
			and it gets richer for later expeditions.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Location</th><th>What it does</th></tr></thead>
				<tbody>
					<tr><td><b>Sierra de la Plata</b></td><td>The mountain of silver</td></tr>
					<tr><td><b>Norumbega</b></td><td>A city of riches</td></tr>
					<tr><td><b>Paititi</b></td><td>Another city of riches</td></tr>
					<tr><td><b>Camelot</b></td><td>Still to be worked out</td></tr>
					<tr><td><b>Mount Meru</b></td><td>Still to be worked out</td></tr>
					<tr><td><b>Atlantis</b></td><td>Still to be worked out</td></tr>
					<tr
						><td><b>Muspelheim</b></td><td
							>Fire monsters, as a place or as the monsters themselves</td
						></tr
					>
					<tr
						><td><b>Niflheim</b></td><td
							>Muspelheim's frozen partner. There should be an ice biome too</td
						></tr
					>
					<tr><td><b>Ryūgū-jō</b></td><td>The undersea palace of the Japanese dragon</td></tr>
					<tr
						><td><b>Mount Olympus</b></td><td
							>For real. A mountain that, the first time you summit it, gives one of your party a
							demigod trait (see Olympus below)</td
						></tr
					>
					<tr
						><td><b>The Labyrinth</b></td><td
							>Anywhere. A constantly shifting maze with the Minotaur and lesser beasts inside, so
							getting out isn't easy. Kill the Minotaur for its horn. Escape for an epithet, or lose
							the run inside and become the Lost. Spend long enough in it to find Daedalus' Journal
							and the moving-building blueprint</td
						></tr
					>
					<tr
						><td><b>Library of Alexandria</b></td><td
							>Found in deserts, more often near rivers. Holds 5 random books or scrolls (room for
							10), and keeps what you leave. A unit working it makes a book or scroll every 8 parts
							of day (6 for a researcher, and 10% better). A wizard who can see it gets 1 research a
							turn. A librarian also makes money trading books</td
						></tr
					>
					<tr
						><td><b>Fountain of Youth</b></td><td
							>People heal faster nearby, and units within 3 tiles get 3 rest a part of day. Units
							may work non-stop. Once industrialized it's walled off, bottled and sold</td
						></tr
					>
					<tr
						><td><b>Garden of Eden</b></td><td
							>Any green area. Makes 5 food, gives +1 food to every tile around it, and can't be
							built on. Each time a wizard comes within 3 tiles it gains a temptation (the wizard
							gains 3 knowledge, maybe 1 research). At 15, both wizards become sinners: +3 wisdom,
							and a penalty</td
						></tr
					>
					<tr
						><td><b>Scholomance</b></td><td
							>Dark and devil spells cost less to learn for each part of a day spent there. A battle
							with the devil. Might clash with the witch expansion</td
						></tr
					>
					<tr
						><td><b>Hogwarts</b></td><td
							>Helps you learn. Choose a house for a bonus, with a tree that protects it</td
						></tr
					>
					<tr
						><td><b>Santa's workshop</b></td><td
							>Makes toys (money and morale). Get an elf, and Santa's sack</td
						></tr
					>
					<tr
						><td><b>Baba Yaga's house</b></td><td
							>Wanders around a forest. Meeting it can go well or badly</td
						></tr
					>
					<tr
						><td><b>Fortress of Solitude</b></td><td
							>In frozen biomes. Nobody there can be attacked. The first wizard to arrive gets the
							"super" trait: +3 strength and speed during the day</td
						></tr
					>
					<tr
						><td><b>The four Irish islands</b></td><td
							>The Four Treasures of the Tuatha Dé Danann: four cities, each with a treasure (see
							below)</td
						></tr
					>
					<tr
						><td><b>The beanstalk</b></td><td
							>Plant beans near something magical and a stalk may grow. Climb it if you can</td
						></tr
					>
					<tr
						><td><b>The Aerie</b></td><td>On top of a plateau; the trick is getting up there</td
						></tr
					>
					<tr
						><td><b>El Capitan</b></td><td
							>Climb it for the first time to earn the Captain epithet</td
						></tr
					>
					<tr><td><b>Rainbows and pots of gold</b></td><td>Still to be worked out</td></tr>
					<tr
						><td><b>Roanoke</b></td><td
							>The colony's sudden disappearance can be part of the world</td
						></tr
					>
					<tr
						><td><b>The gates of hell</b></td><td
							>An alternate ending, not necessarily a violent one</td
						></tr
					>
					<tr
						><td><b>The edge of the world</b></td><td
							>Makes finding the map's edge a reward instead of just a wall</td
						></tr
					>
					<tr
						><td><b>The Golden Circle</b></td><td
							>In Iceland. A location of legend, or at least something with more around it</td
						></tr
					>
					<tr
						><td><b>Bárður's legend</b></td><td
							>"The legend of Bordur" from the notes: probably Bárður Snæfellsás, the half-troll
							guardian of Snæfellsjökull. <span class="open">Open</span></td
						></tr
					>
					<tr
						><td><b>Þorri</b></td><td
							>The Icelandic winter god (Iceland has only winter and spring), and his midwinter
							feast, Þorrablót</td
						></tr
					>
					<tr
						><td><b>Iceland's legends</b></td><td
							>How its land masses formed, its fantastic beasts, and the folk tales below</td
						></tr
					>
				</tbody>
			</table>
		</div>

		<p class="aside">
			Legendary artifacts whose location didn't spawn can still turn up with traveling salesmen.
		</p>
		<h3>Olympus</h3>
		<p>Pick who in your party receives the gift, then choose from 3 of the 12 gods.</p>
		<div class="options">
			<h4>Options: how the gods choose</h4>
			<ul>
				<li>
					Which god bestows something on you is limited by their bias: only gods who favor you will
					offer a gift.
				</li>
				<li>
					The gods still give you the choice, but you may have to complete a quest before the reward
					arrives. How hard it is depends on how that god sees you.
				</li>
			</ul>
		</div>
		<div class="table-wrap">
			<table>
				<thead><tr><th>God</th><th>Gift</th></tr></thead>
				<tbody>
					<tr><td><b>Zeus</b></td><td>Learn a lightning spell: a powerful lobbed attack</td></tr>
					<tr
						><td><b>Hera</b></td><td
							>Marries your two wizards: their relationship goes to max, they lose 5% less morale
							while together, and either can cast the other's spells in combat.
							<b>What's mine is yours:</b> the two share one inventory</td
						></tr
					>
					<tr
						><td><b>Poseidon</b></td><td
							>Learn tsunami: a crashing wave that weakens the further back it goes</td
						></tr
					>
					<tr
						><td><b>Demeter</b></td><td
							>A farm blessing that permanently gives +1 food, and 4 more food when this character
							works a tile</td
						></tr
					>
					<tr><td><b>Athena</b></td><td>+10 wisdom, and 5% more knowledge from combat</td></tr>
					<tr><td><b>Apollo</b></td><td>A bonus during the day</td></tr>
					<tr
						><td><b>Artemis</b></td><td
							>A bonus at night, more food from hunting, and two quick shots</td
						></tr
					>
					<tr
						><td><b>Ares</b></td><td
							>+5 strength, and every unit within 2 tiles gets +1 to all military traits</td
						></tr
					>
					<tr
						><td><b>Hephaestus</b></td><td>+1 armor, and craftsmen need 10% fewer resources</td></tr
					>
					<tr><td><b>Aphrodite</b></td><td>+10 swagger</td></tr>
					<tr><td><b>Hermes</b></td><td>+10 speed</td></tr>
					<tr
						><td><b>Dionysus</b></td><td
							>+3 swagger, and an endless wine bottle to throw a party while resting: morale, hunger
							and a little rest</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<h3>The Four Treasures of the Tuatha Dé Danann</h3>
		<p>
			Four cities, each holding a unique artifact. Each spawns in a set direction from the City of
			Gold, so finding one hints at where it is.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>City</th><th>Direction</th><th>Treasure</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Falias</b></td><td>North</td><td>Stone of Fál (Lia Fáil)</td><td
							>Stays put. It can cry out for one of your wizards, making them a king who can found a
							nation. The stronger you are when you find it, the better the odds it accepts you. The
							Hill of Tara spawns next to it</td
						></tr
					>
					<tr
						><td><b>Gorias</b></td><td>East</td><td>Spear of Lugh</td><td
							>A weapon. All its holder's attacks count as lobbed and ignore armor, and it adds a
							unique spell to the deck</td
						></tr
					>
					<tr
						><td><b>Findias</b></td><td>South</td><td>Sword of Light (Núada's)</td><td
							>A weapon. In legend no one escaped it once drawn, and no one could resist it. <span
								class="open">Open</span
							></td
						></tr
					>
					<tr
						><td><b>Murias</b></td><td>West</td><td>Cauldron of the Dagda</td><td
							>Its holder no longer needs food</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<p class="aside">
			Unlike the legend, gathering all four does nothing special, besides making you very strong.
		</p>
		<h3>Iceland</h3>
		<p>
			Folk tales from the Iceland photos. Any of them could become a location, an encounter or an
			item. <span class="open">Open</span> Which ones, and what they do.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Legend</th><th>Where</th><th>The story</th></tr></thead>
				<tbody>
					<tr
						><td><b>Þrasi's chest of gold</b></td><td>Skógafoss</td><td
							>A settler hid a chest of gold behind the waterfall. Three men tried to pull it out
							with a hook in its iron ring, but the ring came loose; it now hangs on the church door
							at Skógar. "Rewards the one who ventures there with endless riches, great and small"</td
						></tr
					>
					<tr
						><td><b>The Fálki well</b></td><td>Öndverðarnes</td><td
							>An ancient well with three sources: fresh water, holy water (very healthy) and ale.
							Drawing from it after sundown brings bad luck</td
						></tr
					>
					<tr
						><td><b>The seal skin</b></td><td>Reynisfjara</td><td
							>Once a year seals come ashore and shed their skins to dance. A man hid one skin and
							married the seal-woman; years later she found the key and returned to the sea ("seven
							children in the sea, and seven on land"), and ever after brought him fish and luck</td
						></tr
					>
					<tr
						><td><b>The merman of Vogar</b></td><td>Vogar (Heifer Bays)</td><td
							>A farmer caught a merman, who told him where buried gold was. Released, it sent him a
							herd of grey sea-cows, the best milk cows in Iceland</td
						></tr
					>
					<tr
						><td><b>Sæmundur the Wise</b></td><td>Oddi</td><td
							>Studied at the Black School, which taught magic. He tricked the Devil into carrying
							him home as a seal, then hit it with his Psalter just before land</td
						></tr
					>
					<tr
						><td><b>Egill's treasure</b></td><td>Mosfell</td><td
							>The saga hero Egill Skallagrímsson buried two chests of English silver there</td
						></tr
					>
					<tr
						><td><b>Rauðhöfði (Redhead)</b></td><td>Hvalfjörður</td><td
							>A man who refused to own his child by an elven woman was cursed into a red-headed
							whale that drowned many. A pastor with magic led it up the Glymur waterfall to Whale
							Lake, where it died; its bones are still there</td
						></tr
					>
					<tr
						><td><b>The Serpent of Skorradalur</b></td><td>Skorradalur Lake</td><td
							>A slug kept on a gold ring grew into a monstrous serpent, put down by a hymn-writer's
							incantations. Monsters were also said to live in Baulárvellir Lake, and sea-cows in
							Haukadalur Lake</td
						></tr
					>
					<tr
						><td><b>The trolls of the west</b></td><td>Kerlingarskarð, Hítardalur</td><td
							>Trolls who prank travelers. Hít held great feasts for giants, and one trollwife was
							turned to stone by the rising sun</td
						></tr
					>
					<tr
						><td><b>Hruni</b></td><td>Hruni church</td><td
							>A pastor's Christmas-night dance got so scandalous that the Devil dragged everyone
							into Hell, church and all</td
						></tr
					>
					<tr
						><td><b>The Fróðá wonders</b></td><td>Fróðá</td><td
							>Strange deaths, blood raining down, and drowned sailors by the hearth, until 16
							ghosts were exorcised</td
						></tr
					>
					<tr
						><td><b>Kampholtsmóri</b></td><td>Kampholt</td><td
							>The ghost of a boy turned out to die in the Haze Famine. He haunts the farmer's
							descendants, and vehicles stall nearby</td
						></tr
					>
					<tr
						><td><b>Móri of Írafell</b></td><td>Möðruvellir</td><td
							>A ghost who crouched on a rafter waiting to be served food like the rest of the
							household</td
						></tr
					>
					<tr
						><td><b>Krosslaug</b></td><td>Lundarreykjadalur</td><td
							>A warm spring where westerners were baptized around 1000 AD, said to heal</td
						></tr
					>
					<tr
						><td><b>Skúli's Run</b></td><td>Kaldidalur</td><td
							>A man condemned to death fled on his horse Sörli, which outran eight pursuers and
							carried him home before dying of exhaustion</td
						></tr
					>
					<tr
						><td><b>The sorcerer burnings</b></td><td>Þingvellir</td><td
							>In the 17th century, alleged sorcerers were burned at the stake in the Fire Gorge</td
						></tr
					>
					<tr
						><td><b>Elf stones</b></td><td>Anywhere</td><td
							>Some rocks are home to elves and shouldn't be moved</td
						></tr
					>
					<tr
						><td><b>The Black Death</b></td><td>Maríuhöfn</td><td
							>Arrived by ship in 1402 and killed about half of Iceland</td
						></tr
					>
				</tbody>
			</table>
		</div>
	</section>

	<section>
		<h2>Monsters</h2>
		<p>
			Every monster, beast and boss is on the
			<button type="button" class="link" on:click={() => pickTab('monsters')}>Monsters</button>
			tab.
		</p>
	</section>

	<section>
		<h2>Quests and towns</h2>
		<p>Every item now lives on the Items tab.</p>
		<ul>
			<li>
				<b>The pirate quest:</b> cursed treasure, maybe the Kraken, and the Pirate epithet. Pirates sail
				better and can raid the king's trade, at the cost of receiving none.
			</li>
			<li>
				<b>Towns and buildings:</b> hotels in permanent cities for a night's rest, schools that earn
				money teaching outsiders, wineries, fur traders who take pelts from slain animals. Cities upgrade
				themselves by producing useful things.
			</li>
		</ul>
	</section>
</article>

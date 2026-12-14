<!-- src/lib/wizards/wealthless/WizardsTab.svelte -->
<!-- The "Wizards" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article>
	<p class="intro">
		The characters so far. Each should have their own way of earning knowledge and, ideally, their
		own mechanic. Some can be found out in the world instead of picked at the start.
	</p>
	<p>
		Each wizard also has three <b>treasures</b>: one they start with, one unlocked at a certain
		level, and one discovered out on the map. Their epithet comes once they reach the City of Gold.
	</p>
	<p>
		Every wizard starts <b>trained in 3 basic traits</b>, and for every wizard except Bobby Business
		one of them is <b>spellcaster</b>. The basic traits are on the
		<button type="button" class="link" on:click={() => pickTab('traits')}>Traits</button> tab.
	</p>
	<div class="cards-2">
		<div class="card">
			<h3>Merlin the Magnificent</h3>
			<p class="small">Magic ability, swagger, intelligence · low fortitude</p>
			<p>One of the two wizards you start with.</p>
			<p>All-round spells. <b>Established wizard:</b> starts at research level 1.</p>
		</div>
		<div class="card">
			<h3>Knick the Knight</h3>
			<p class="small">Fortitude, strength, endurance · low speed</p>
			<p>Gives a defensive bonus to everyone in his corps.</p>
			<p>
				<b>Chivalry never dies:</b> instead of dying, Knick revives at half health and gains 1
				<button type="button" class="link" on:click={() => pickTab('gameplay')}>moral weight</button
				>, a permanent morale penalty that gets harsher with each death.
			</p>
			<p class="small">
				Earlier idea for chivalry never dies: blocking damage for someone else improves their
				relationship.
			</p>
			<ul>
				<li><b>Ol' Trusty</b> (start): a weapon that gives about +5 strength.</li>
				<li>
					<b>Squire</b> (unlocked): a starting unit who must stay with Knick until they become a knight.
					Can learn two trait lines, and starts with the swordsman trait and a sword.
				</li>
				<li>
					<b>Horse</b> (found wandering the plains): +10 carrying and +5 speed, and eats 1 food a turn.
				</li>
			</ul>
			<p class="small">Called "Knoble" in the earlier draft, and tank-themed.</p>
		</div>
		<div class="card">
			<h3>Bobby Business</h3>
			<p class="small">Swagger, strength, fortitude · low magic ability</p>
			<ul>
				<li>
					Prints counterfeit money, a percentage of his real money (not compounding). It always
					spends, but the more he uses, the more people dislike him later.
				</li>
				<li>His trading hub launders fake money into real money when it sells.</li>
				<li>Starts with the greed trait, and can partly fund himself.</li>
				<li>
					<b>Not truly a wizard</b> (passive): he can never get the spellcaster trait.
				</li>
				<li>
					Investment banking (2 mana): gain 1 mana for the next 3 turns. Flip side: spend 50 silver
					to gain 25 a turn for 3 turns.
				</li>
			</ul>
			<p class="small">Earlier draft: money and corruption</p>
			<ul>
				<li><b>Well funded:</b> your party starts with twice the silver.</li>
				<li>
					<b>Salesman:</b> 25% more silver when he sells, and everything that costs silver is 10% cheaper.
				</li>
				<li>
					<b>Magicless:</b> spells cost more fate, cost more to buy and turn up rarer.
				</li>
				<li>
					<b>Franchising:</b> make a building part of Bobby's business. Outposts within 5 tiles draw
					5% more units and turn 25% of what they make into silver, plus 1 silver.
				</li>
			</ul>
		</div>
		<div class="card">
			<h3>Bex the Bright</h3>
			<p class="small">Intelligence, magic ability · low strength</p>
			<ul>
				<li>Combo and spell damage, and good with arcane.</li>
				<li>Learns by teaching units, and her study session works out of combat too.</li>
				<li>
					<b>Teacher specialization:</b> besides teaching, it passively boosts units' knowledge
					bias, so they learn faster and pick up a wider variety of traits.
					<span class="open">Open</span> Which units, and by how much.
				</li>
				<li>Chaos: an adaptive random spell each turn, which helps her learn faster.</li>
				<li>
					<b>Thorough cast</b> (card idea): lower a card's mana cost by 0.1 and raise its time by 0.25.
					A more general card could go the other way (faster, but costs more mana).
				</li>
			</ul>
			<ul>
				<li>
					<b>Endless book</b> (start): a book that never runs out, but gives less than a normal one.
				</li>
				<li>
					<b>Elbow pads</b> (unlocked): everyone within 2 hexes of Bex gets +1 knowledge a part of day.
				</li>
				<li>(discovered) <span class="open">Open</span></li>
			</ul>
		</div>
		<div class="card">
			<h3>Frank the Founder</h3>
			<p class="small">Endurance, speed, swagger · nothing low</p>
			<p>
				Reveals all the basic resources on a tile; others need a surveying spell. Learns by
				surveying interesting tiles. Leans towards fast play. Found on the map after cartography,
				and joins once befriended.
			</p>
			<ul>
				<li><b>Super compass</b> (start): see 3 extra tiles.</li>
				<li>
					<b>Nomad trait</b> (discovered, by learning the lifestyle from traders and salesmen): he can't
					start or help with buildings, but pitches a tent wherever he sleeps, for protection and better
					sleep, and farms that tile overnight. It could be boosted to harvest more, or half as much
					with a 2 in 3 chance of leaving the resource.
				</li>
			</ul>
		</div>
		<div class="card">
			<h3>Gladys, the General</h3>
			<p class="small">
				Goes by Gladys until she earns her epithet; after that, only "the General"
			</p>
			<ul>
				<li>Units with her gain more XP, and armies are slowed less.</li>
				<li>Learns by leading units in combat.</li>
				<li>
					A whistle makes orders cheaper and longer range. Rally cry (2 mana): 1 neutral mana and
					remove a fatigue; upgraded, it also draws.
				</li>
				<li>"Each unit draws a card." Gives neutral mana to the party.</li>
				<li>
					<b>Banner:</b> every unit within 3 tiles rolls a die one size larger (a d6 instead of a d4),
					and the other wizard rolls a d22 instead of a d20.
				</li>
				<li>Joins after you recruit enough units from the armory.</li>
			</ul>
		</div>
		<div class="card">
			<h3>Candice the Contractor</h3>
			<p>
				Blueprints are cards; "draw plans" draws one. Buildings she helps build for others cost 5%
				less, and she keeps 5% of the materials.
			</p>
		</div>
		<div class="card">
			<h3>Archie the Architect</h3>
			<p>Buildings he designs yield 5% more. Leans towards slow play.</p>
			<ul>
				<li>
					<b>Battery</b> (start): stored at a building, it makes 1 ME a part of day for 5 days, and gets
					lighter as it's used.
				</li>
			</ul>
		</div>
		<div class="card">
			<h3>Pylion the Pyromancer</h3>
			<p>Fire. Arrives with temperature and weather.</p>
		</div>
		<div class="card">
			<h3>Thomas the Timeturner</h3>
			<p>
				A time stone that costs mana to use and builds up its own magic each turn, adding
				fast-forward and rewind cards. Has a mulligan, or draws the cards played last turn.
			</p>
		</div>
		<div class="card">
			<h3>Wyla the Witch</h3>
			<p>
				Her first choice decides which witchcraft she explores (spiritual, satanic and more), each
				with an alignment and an item. She can spend faith in combat and makes faith in her own
				ways. A possible expansion, with the devil as a new boss.
			</p>
			<p>
				<b>Her starting choice sets her fate.</b> Her first starting choice gives her 1 prosperity and
				1 doom. Two more starting choices, unlocked later, give her 2 prosperity or 2 doom instead. All
				three are fate level 2.
			</p>
		</div>
		<div class="card">
			<h3>Sid the Sly</h3>
			<p>The first time his deck cycles, he ignores the exhaustion card.</p>
			<ul>
				<li>A spell that removes an exhaustion from your hand. It's an exhaust card itself.</li>
				<li>
					<b>Special weapon strike:</b> applies a 1/1 dark ailment (1 damage, 1 turn, no extra effect)
					on top of the strike. One of his 3 starting choices could instead make every strike apply a
					1/1 dark ailment, with the special strike giving the dark ailment already on the target +1
					damage and +1 duration.
				</li>
				<li>
					<b>Stolen chest</b> (discovered, by stealing it from a city): Sid has to spend time picking
					it open (an active rest): it has a total fate cost that he slowly ticks down until it opens.
					Inside are two random artifacts and 100 knowledge.
				</li>
				<li><b>Escape artist:</b> gets out of combat more easily.</li>
				<li>
					<b>Escape hatch:</b> drains 75% of his current rest (at least 15% of his max) to teleport him
					to your nearest outpost.
				</li>
			</ul>
		</div>
		<div class="card">
			<h3>Maximus the Mad</h3>
			<p>Has a mulligan.</p>
			<p class="small">Chaos, randomness and bending fate</p>
			<ul>
				<li><b>Rabbit's foot</b> (start): raises his fate.</li>
				<li>
					<b>Wild card</b> (unlocked): when drawn, casts random spells that add up to a cost of X, where
					X is how many times it's been drawn this game. Then draw a card.
				</li>
			</ul>
		</div>
		<div class="card">
			<h3>A king</h3>
			<p>
				Joins once you've done enough. Or a unit gets promoted to king when you find the four Irish
				islands.
			</p>
		</div>
	</div>
</article>

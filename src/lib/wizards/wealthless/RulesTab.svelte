<!-- src/lib/wizards/wealthless/RulesTab.svelte -->
<!-- The "Rules draft" tab of /WealthlessWizards. -->
<script lang="ts">
	import { resolve } from '$app/paths';

	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article class="rules">
	<p class="intro">
		A first draft, gathered from the notes. Most of this is ideas still being explored, not
		decisions. Where the notes give more than one way to do something, the options are listed side
		by side. Some details come from the older prequel design docs; where those disagree with the
		newer notes, the older version is marked "Earlier draft".
	</p>

	<nav class="toc" aria-label="Rules contents">
		<a href="#wl-run">A run</a>
		<a href="#wl-map">The map</a>
		<a href="#wl-time">Time</a>
		<a href="#wl-party">Your party</a>
		<a href="#wl-units">Units</a>
		<a href="#wl-stats">Stats</a>
		<a href="#wl-bars">The four bars</a>
		<a href="#wl-fate">Fate</a>
		<a href="#wl-draw">Drawing cards</a>
		<a href="#wl-exhaust">Exhaust</a>
		<a href="#wl-corps">Corps</a>
		<a href="#wl-combat">Combat</a>
		<a href="#wl-energy">Fatigue</a>
		<a href="#wl-cards">Learning spells</a>
		<a href="#wl-research">Knowledge & research</a>
		<a href="#wl-shops">Shops & rewards</a>
		<a href="#wl-resources">Resources</a>
		<a href="#wl-buildings">Buildings</a>
		<a href="#wl-food">Food</a>
		<a href="#wl-morale">Morale & traits</a>
		<a href="#wl-faith">Faith &amp; religion</a>
		<a href="#wl-fame">Fame & morality</a>
		<a href="#wl-progress">Progression</a>
		<a href="#wl-epithets">Epithets</a>
	</nav>

	<section id="wl-run">
		<h2>A run</h2>
		<h3>Before you sail</h3>
		<ul>
			<li>
				<b>Choose your king.</b> Each one funds you differently, wants different things (lots of settlements,
				jewels, gold, knowledge), and gives different bonuses. A Viking king could give sailing bonuses.
			</li>
			<li>
				<b>Shop at home.</b> Spend your starting money on whatever you like (units, food, artifacts),
				a bit like Slay the Spire's opening choice. A small draft for your starting deck could fit here
				too.
			</li>
			<li>
				<b>You're an investment.</b> Someone is funding the voyage, so abandoning a run has consequences.
				That encourages playing runs out instead of restarting.
			</li>
		</ul>
		<h3>Landing</h3>
		<p>
			You arrive by boat and can sail around to choose where to land. Your deck holds a
			<b>dock blueprint</b>, which is <b>innate</b>: it always starts at the top of your deck, so
			it's in your first hand. Where you play it is where you touch down. The dock is built from
			part of the boat. It's storage, and where you trade with your homeland or the locals.
		</p>
		<p>
			You also start with a single-use <b>outpost blueprint</b>: one outpost, rather than an outpost
			blueprint that exhausts and comes back.
		</p>
		<h3>The king's demands</h3>
		<ul>
			<li>
				The king wants payment, and the amount of funding sets how often he asks. Do well enough and
				he may fund you more.
			</li>
			<li>
				His demands can be framed as his <b>enjoyment</b>: a happier king asks for less.
			</li>
			<li>
				<b>Missing a payment</b> doesn't end the run, but it drains morale, sours the king on you
				across runs, and turns his units hostile (see
				<button type="button" class="link" on:click={() => pickTab('gameplay')}>Gameplay</button>).
			</li>
			<li>
				His ship takes 5 days each way, but has none of teleporting's drawbacks. Pay his ransom 5
				days early and it's cheaper.
			</li>
			<li>
				<b>Tasks lower the ransom.</b> Something like Civ's era score: the king sets tasks, and completing
				them takes some off what he demands.
			</li>
			<li>It can also bring more settlers: other wizard groups who may be friends or enemies.</li>
			<li>
				Bobby can partly fund himself, so he starts with less funding and fewer demands, which is
				easier in the long run.
			</li>
		</ul>
		<h3>Winning</h3>
		<p>
			The goal is always to find the City of Gold, guarded by a legendary boss. A scoring system
			decides whether an expedition counts as a <b>success</b> even if you don't get there. A success
			works like beating Slay the Spire's first act: you get bonuses, plus progress towards leveling
			and notoriety.
		</p>
		<p class="aside">
			There could also be a survival mode: instead of finding the city, settle as well as you can
			before you're swarmed. Or that could just be a way to play the base game.
		</p>
	</section>

	<section id="wl-map">
		<h2>The map</h2>
		<ul>
			<li>
				<b>Fog of war.</b> You only see what's around your wizards, so you can lose sight of your own
				outposts. Vision is a single value, and reveals tiles in rings around you. Within a ring, which
				tiles are revealed is random.
			</li>
			<li>
				<b>Information is a resource.</b> Fog hides it. Some things build it up: a computer lets you
				make more "computations", so more information is shown in an easy-to-read way. Like a Civilopedia,
				but details only appear once you've discovered them.
			</li>
			<li>
				<b>Rumors.</b> Locations appear in the fog as rumors, like in At the Gates. A rumored place may
				be there, nearby, or not exist at all.
			</li>
			<li>
				<b>Terrain.</b> Revealing new terrain costs extra movement. Marsh and mud slow you down. A cursed
				forest makes you walk in circles. Mountains and other features should feel huge, many tiles across.
				Wings let you attack uphill.
			</li>
			<li>
				<b>Trailblazing.</b> Explore slowly to make later travel through the area cheaper.
			</li>
			<li>
				<b>The closer you get to the city, the emptier the land.</b>
			</li>
			<li>
				<b>Bigger forces can be seen from further away.</b>
			</li>
			<li>
				<b>Unidentified things.</b> Plants and stones you find can start unidentified.
			</li>
		</ul>
		<h3>Biomes</h3>
		<p>
			Biomes spawn with some randomness and decide how many resources an area has. The harsh ones
			sit closer to the City of Gold.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Biome</th><th>What it's like</th></tr></thead>
				<tbody>
					<tr
						><td><b>Plains</b></td><td>Good for food and large game, and easy to move through</td
						></tr
					>
					<tr
						><td><b>Forest</b></td><td
							>Good for production and smaller game, and harder to move through</td
						></tr
					>
					<tr
						><td><b>Rivers</b></td><td
							>Can run through any biome, give bonuses, and are a cheap way to travel downstream</td
						></tr
					>
					<tr
						><td><b>Enchanted forest</b></td><td
							>Near the city. A better forest: gold turns up more, and its animals are stronger</td
						></tr
					>
					<tr
						><td><b>Lava flow range</b></td><td
							>Near the city. No food, heavy production, and bigger than most. Lava can't be
							crossed, so you have to wind around it</td
						></tr
					>
					<tr
						><td><b>Ice arctic</b></td><td
							>Near the city. No food, bigger than most, with blizzards and ice monsters from Inuit
							legend, and yetis</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<p>
			Tiles can also hold resources beyond their base yield: iron deposits (iron can stand in for ME
			at a blacksmith, or become steel), wood from forests, cloth from cotton and sheep, gold and
			gems in the mountains, oil in deserts and tundra, and salt and spice.
		</p>
		<div class="options">
			<h4>Options: how big the world is</h4>
			<ul>
				<li>Each run has its own map.</li>
				<li>
					The map doesn't reset between runs, which makes it more of a roguelite. A labyrinth could
					shift things around.
				</li>
				<li>
					One huge super-map with both the old and the new world, and runs dropping you into
					different parts (islands, continents). The map only takes fixed shape once you've
					researched cartography.
				</li>
			</ul>
		</div>
	</section>

	<section id="wl-time">
		<h2>Time</h2>
		<ul>
			<li>
				<b>A day is five turns:</b> morning, noon, evening, night 1 and night 2. Daylight is for exploring,
				and night is when your bases can be attacked. Some units are stronger at certain times, and some
				areas are worse at others (a desert at noon).
			</li>
			<li>
				<b>Actions take hours.</b> Each part of the day is 5 hours, and every wizard and unit has their
				own 5 hours, all spent in parallel, on actions: explore further, boost morale, rest, work the
				land. You don't normally gain more hours, unless you can turn time like Thomas. Items make actions
				faster (a pickaxe speeds up mining).
			</li>
			<li>
				<b>Moving.</b> Your speed is how many movement points you get per hour. You move whole tiles,
				but the time is counted to the nearest tenth of an hour, so a tile that takes part of an hour
				only uses that part.
			</li>
			<li>
				<b>A moon cycle</b> is 2 "weeks" of 5 days: 10 days, or 50 turns, from new moon to full
				moon. Your deck resets at the end of each one, but exhaustion no longer clears with it:
				sleeping is what removes it (see
				<a href="#wl-exhaust">Exhaust</a>).
			</li>
			<li>
				<b>Seasons and years</b> could exist too. A lot of witchcraft and the occult follows the moon.
				Some crops only grow in some seasons. A run could start in any season, each with its own bonuses:
				in winter ice spells are stronger and food is scarce.
			</li>
		</ul>
	</section>

	<section id="wl-party">
		<h2>Your party</h2>
		<ul>
			<li>
				<b>You are the wizards</b>, not the leader of an army that happens to have wizards in it.
				You play as two wizards, or a wizard and an apprentice.
			</li>
			<li>
				<b>Units</b> join you: workers, soldiers, traders, librarians. They act on your orders. See
				the
				<button type="button" class="link" on:click={() => pickTab('units')}>Units</button> tab.
			</li>
			<li>
				<b>Corps.</b> Wizards and units can stack on one tile, front to back (see
				<a href="#wl-corps">Corps</a>).
			</li>
			<li>
				<b>Outposts.</b> You can build one ring of buildings around an outpost (see
				<a href="#wl-buildings">Buildings</a> for how big each kind of base is). Buildings make monsters
				spawn less nearby.
			</li>
		</ul>
		<div class="options">
			<h4>Multiplayer</h4>
			<ul>
				<li>Co-op for 2, each controlling a wizard, or parties of up to 4 wizards.</li>
				<li>Dropped into the same world against other players.</li>
				<li>
					A Hearthstone-style online duel, with decks built from spells you learned in the main
					game.
				</li>
			</ul>
		</div>
	</section>

	<section id="wl-units">
		<h2>Units</h2>
		<p>
			Units are lesser wizards you don't fully control. They have the same stats and bars as a
			wizard (usually lower) plus loyalty, act on orders, learn traits by doing the work, roll their
			own d4 for fate. Everything about them is on the
			<button type="button" class="link" on:click={() => pickTab('units')}>Units</button> tab.
		</p>
	</section>

	<section id="wl-stats">
		<h2>Stats</h2>
		<p>
			Every character has seven stats: four physical and three mental. In combat they count at a
			tenth of their value; out of combat they count in full.
		</p>
		<div class="table-wrap">
			<table>
				<thead>
					<tr>
						<th>Type</th>
						<th>Stat</th>
						<th>In combat (÷10)</th>
						<th>Out of combat</th>
					</tr>
				</thead>
				<tbody>
					<tr>
						<td rowspan="4"><b>Physical</b></td>
						<td><b>Speed</b></td>
						<td>How many cards you draw: 1 per 10 speed</td>
						<td>Movement points per hour, exactly (50 speed → 50 points)</td>
					</tr>
					<tr>
						<td><b>Strength</b></td>
						<td>Added to your attacks' damage</td>
						<td>How much you can carry</td>
					</tr>
					<tr>
						<td><b>Fortitude</b></td>
						<td>Physical protection</td>
						<td>
							÷ 100, the chance each turn that an ailment ticks down a level (60 fortitude → 60%)
						</td>
					</tr>
					<tr>
						<td><b>Endurance</b></td>
						<td>How fast your draw counter goes down</td>
						<td>The size of your energy bar</td>
					</tr>
					<tr>
						<td rowspan="3"><b>Mental</b></td>
						<td><b>Intelligence</b></td>
						<td>Lowers your spells' fate cost</td>
						<td>How fast you learn every spell and other skill (80 → 80% of points)</td>
					</tr>
					<tr>
						<td><b>Swagger</b></td>
						<td>Spell draws: swagger ÷ 10, multiplied by magic ability ÷ 100</td>
						<td> Helps relationships and trading, like charisma for negotiating in D&amp;D </td>
					</tr>
					<tr>
						<td><b>Magic ability</b></td>
						<td>÷ 100, multiplies your spell draws (swagger ÷ 10 × magic ability ÷ 100)</td>
						<td>The multiplier on the mana you generate</td>
					</tr>
				</tbody>
			</table>
		</div>
		<ul>
			<li>
				<b>Mana</b> is, by default, the sum of your other stats (speed, strength, fortitude, endurance,
				intelligence and swagger) × magic ability ÷ 100.
			</li>
			<li>
				Draw rate can be a decimal. Wizards get +0.5 draws a turn for the magic flowing through them
				which is most of the difference between a wizard and a unit.
			</li>
			<li>
				Characters can lean physical (more food) or mental (more rest), or somewhere in between.
				Food drops faster the higher your physical stats, and energy drops faster the higher your
				mental ones (see <a href="#wl-bars">the four bars</a>).
			</li>
		</ul>
	</section>

	<section id="wl-bars">
		<h2>The four bars</h2>
		<p>
			Four bars decide how a wizard is doing: <b>health</b>, <b>energy</b>, <b>morale</b>
			and
			<b>food</b>. Two of them end a wizard, and the other two drain those.
		</p>
		<div class="table-wrap">
			<table>
				<thead>
					<tr><th>Bar</th><th>Size</th><th>At zero</th></tr>
				</thead>
				<tbody>
					<tr
						><td><b>Health</b></td><td><span class="open">Open</span></td><td>The wizard dies</td
						></tr
					>
					<tr><td><b>Morale</b></td><td>100, for everyone</td><td>The wizard leaves</td></tr>
					<tr
						><td><b>Food</b></td><td
							><span class="open">Open</span> (the desert tummy trait raises it)</td
						><td>Health starts to drain</td></tr
					>
					<tr><td><b>Energy</b></td><td>Endurance</td><td>Morale starts to drain</td></tr>
				</tbody>
			</table>
		</div>

		<h3>Health</h3>
		<ul>
			<li>
				<b>Goes down</b> from damage in combat (fortitude gives physical protection), from
				<a href="#wl-ailments">ailments</a>, and once food hits zero. Too much cold hurts too, if
				temperature is on.
			</li>
			<li>
				<b>Comes back</b> slowly on its own each turn, by a flat amount that depends on how you
				spent your hours:
				<div class="table-wrap">
					<table>
						<thead><tr><th>Hours spent</th><th>Heals (per full 5 hours)</th></tr></thead>
						<tbody>
							<tr><td><b>Active</b></td><td>1</td></tr>
							<tr
								><td><b>Resting</b> (hours left unused, or spent on rest actions)</td><td>2</td></tr
							>
							<tr><td><b>Sleeping</b> (only ever a whole turn)</td><td>3</td></tr>
						</tbody>
					</table>
				</div>
				A turn that mixes them heals the weighted average: 2 hours active and 3 resting heals (2 × 1
				+ 3 × 2) ÷ 5 = 1.6. A whole turn asleep heals 3.
			</li>
			<li>
				<b>To heal quickly:</b> healing spells (<b>Heal</b> restores 25 health, exactly balanced
				against fireball; the weaker <b>Mend</b> works in and out of combat), potions, divine healing
				paid for with faith, and healing aids like a crutch. A holy elemental sword heals every friendly
				unit 1, and vegetables heal a little.
			</li>
			<li>
				<b>Places that heal:</b> people heal faster near the Fountain of Youth, at holy sites built by
				a religious leader, and in warm springs like Krosslaug.
			</li>
			<li>A 1UP potion revives a character the moment they die.</li>
		</ul>

		<h3 id="wl-ailments">Ailments</h3>
		<ul>
			<li>
				<b>Every ailment has a type</b>, one of the
				<button type="button" class="link" on:click={() => pickTab('spells')}>spell schools</button
				>, and is called by it: a fire ailment, a nature ailment. What each type means is left to
				interpretation: a poison could be a nature or dark ailment, a burn a fire ailment, and so
				on.
			</li>
			<li>
				<b>Written damage/duration</b>, then any extra effect: a 1/1 fire ailment deals 1 damage for
				1 turn and does nothing else.
			</li>
			<li>
				<b>One ailment per type.</b> You can only have one ailment of each type at a time. A new one
				of a type you already have only replaces it if it's worse: with a 2/2 fire ailment, a 1/1 fire
				ailment is ignored, but with a 1/1, a 2/2 replaces it. Ailments of different types stack.
			</li>
			<li>
				<b>Fortitude decides how fast ailments wear off.</b> Your fortitude, as a %, is the chance each
				turn that an ailment ticks down a level.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> Which ailment counts as worse when neither is bigger on both numbers
			(a 3/1 against a 1/3).
		</p>

		<h3>Morale</h3>
		<ul>
			<li>
				<b>Drifts down every turn.</b> A beautiful tile slows the drop, and an ugly one speeds it up.
				It drains once energy hits zero.
			</li>
			<li>
				<b>Fights:</b> killing an enemy boosts the killer's morale, and winning a fight boosts everyone's.
				A friend dying changes it depending on how close they were, or how much they hated each other.
			</li>
			<li>
				<b>Desires</b> boost it when met and lower it when they aren't.
			</li>
			<li>
				<b>Raised by:</b> relaxing (more with others), spice with a meal, a chef or foodie in the group,
				alcohol (which slows learning), a love letter, the lyre, a wine party, toys from Santa's workshop,
				holy sites, and companions with high swagger. Pirates get +2 while sailing, and their crew +1.
			</li>
			<li>
				Hera's marriage means 5% less morale lost while the two wizards are together. Money can keep
				units' morale up if they need all four food types.
			</li>
			<li>
				Units also have a <b>loyalty</b> bar, which decides how much an outpost sends you.
			</li>
		</ul>

		<h3>Food</h3>
		<ul>
			<li>
				<b>Goes down over time</b>, faster the higher your physical stats. At zero you're starving,
				and health drains.
			</li>
			<li>
				<b>Eating</b> fills it, and a balanced meal fills it more (see
				<a href="#wl-food">Food</a> for types and slots). The cornucopia fits any slot for free.
			</li>
			<li>
				Survivalists need 1 less food a turn, and the Cauldron of the Dagda means its holder never
				needs food. Scavengers get more food from hunting.
			</li>
			<li>A wine party fills hunger a little, along with morale and some energy.</li>
		</ul>

		<h3>Energy</h3>
		<ul>
			<li>
				<b>Goes down with every action</b>, since every action is work, unless that action has the
				<b>rest</b> trait (reading, for example). It drops faster the higher your mental stats. A low-level
				character working flat out tires in 2–3 days.
			</li>
			<li>
				<b>Also drained by</b> carrying too much (weighed down), skipping sleep (an exhaustion card),
				heat if temperature is on, and Sid's escape hatch (75% of his current energy).
			</li>
			<li>
				<b>Rest refills it:</b>
				<b>sleeping</b> is night only and the best rest. It takes a whole turn, and you draw no
				cards the turn after, but you can be attacked in the night, and units woken up are startled.
				<b>Napping</b>
				is sleep during the day: less than sleeping, more than relaxing. <b>Relaxing</b> is daytime and
				the least rest, but boosts morale, and units who relax together get on better.
			</li>
			<li>
				<b>Helps:</b> a pillow or mattress, a wine party, and the Fountain of Youth (3 rest a part of
				day for units within 3 tiles). An energy drink gives +15 energy now but −6 for each of the next
				3 turns, so it costs 3 overall.
			</li>
			<li>
				<b>Saves energy:</b> the General's whistle makes orders cheaper. Tools like the pickaxe and plow
				make actions faster instead, so they take fewer hours.
			</li>
			<li>
				<b>Mana is separate.</b> Spells cost mana, counted the usual card-game way, not energy.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> Is thirst a fifth bar, or a difficulty setting?
		</p>
	</section>

	<section id="wl-fate">
		<h2>Fate</h2>
		<p>
			There's no chance system: nothing succeeds or fails on a hidden roll, so you can plan around
			everything. Instead, Wealthless Wizards uses the fate system from
			<a href={resolve('/WealthyWizards')}>Wealthy Wizards</a>.
		</p>
		<ul>
			<li>
				<b>Every wizard has their own fate</b>, made of <b>prosperity</b> (for you) and
				<b>doom</b> (against you). Unspent fate and your total of both earn faith, which you spend
				to upgrade your fate. Prosperity and doom can be converted into each other. The whole system
				is on the
				<button type="button" class="link" on:click={() => pickTab('fate')}
					>Fate &amp; religion tab</button
				>.
			</li>
			<li>
				<b>Roll at the start of each turn:</b> a d20 for each wizard, plus that wizard's prosperity,
				minus their doom.
			</li>
			<li>
				<b>One shared pool.</b> Both wizards' totals are added together, and either wizard can spend
				from it. Wizards can hand some to a unit when they give it an order, as part of that action,
				so the unit can take actions that need fate.
			</li>
			<li>
				<b>Units roll a d4</b> each turn, plus their own (usually very low) prosperity minus doom, for
				their own use only.
			</li>
			<li>
				<b>Fate replaces chance.</b> Anything that used to have a chance of working now costs fate instead,
				and works if you can pay. Bonuses that used to raise a chance now lower the fate cost.
			</li>
			<li>
				<b>Costs by kind:</b> in general, melee attacks cost less fate than ranged attacks, and ranged
				attacks cost less than spells.
			</li>
			<li>
				<b>Tiered and repeatable spells.</b> Some spells can be cast at a higher tier, or again, by paying
				more fate.
			</li>
			<li>
				<b>Randomness can still exist</b> in places, but never in whether a spell succeeds or fails.
			</li>
			<li>
				<b>Religion is mostly a way of manipulating fate.</b> The evil (dark) side exploits it, and
				the good (holy) side aligns you with it. See
				<a href="#wl-faith">Faith &amp; religion</a>.
			</li>
			<li>
				<b>Dying doesn't change fate</b>, since there's no respawning (the mythical Resurrection
				spell is the exception), and reaching a character level doesn't either.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> Whether the rest of Wealthy Wizards' fate rules carry over: overspending
			at a cost, and losing your turn when the roll comes out below 0.
		</p>
	</section>

	<section id="wl-draw">
		<h2>Drawing cards</h2>
		<ul>
			<li>
				<b>Starting deck:</b> 4 explore (explores a tile, or works one you know), 1 soothe, 1
				extract, 1 sense, 1 outpost blueprint, plus basic blocks from your starting defensive gear
				and 1–3 attacks from your starting weapon, so the size depends on what you start with. See
				<button type="button" class="link" on:click={() => pickTab('gameplay')}>Gameplay</button>.
			</li>
			<li>
				<b>Everyone has their own hand.</b> Both wizards and every unit you control hold and play their
				own cards.
			</li>
			<li>
				<b>Draws per turn:</b> 1 card for every 10 speed (50 speed draws 5).
			</li>
			<li><b>After sleeping</b> you draw no cards at all that turn.</li>
			<li>
				<b>Dream cards.</b> Sleeping could draw (or generate) a dream card.
				<span class="open">Open</span> What dreams do.
			</li>
			<li>
				<b>Spell draws:</b> extra draws that only pull spells, equal to swagger ÷ 10 × magic ability
				÷ 100 (50 swagger and 80 magic ability give 4). They still come from the same deck, not a separate
				spell deck.
			</li>
			<li>
				<b>Tutored draws</b>, which fetch a particular kind of card, take a random matching card
				from the deck, not the first one in it.
			</li>
		</ul>
	</section>

	<section id="wl-exhaust">
		<h2>Exhaust</h2>
		<p>
			Exhaust is a keyword on cards that shouldn't come round every time you cycle your deck, like
			some blueprints. <b>Exhaustion</b> is the dead card that builds up as a character tires.
		</p>
		<ul>
			<li>
				<b>Every shuffle adds one.</b> Each time your deck is shuffled, an exhaustion card is added to
				it.
			</li>
			<li>
				<b>Playing an exhaust card</b> takes it out of your deck, and puts an
				<b>exhaustion</b> card in its place.
			</li>
			<li>
				<b>Exhaustion</b> costs 0.5 mana and 1 hour, and draws 1 card. It's a dead card that cycles:
				playing it only replaces itself.
			</li>
			<li>
				<b>Holding it hurts.</b> If exhaustion is still in your hand at the end of your turn, you lose
				1 energy.
			</li>
			<li>
				<b>Sleep adds or removes one.</b> A night has two turns (night 1 and night 2):
				<ul>
					<li>Not sleeping at all that night adds an exhaustion card.</li>
					<li>Sleeping through just one of the two does nothing.</li>
					<li>Sleeping through both removes one, and you choose which.</li>
				</ul>
				Exhaustion is no longer cleared at the end of the moon cycle.
			</li>
			<li>
				<b>Coming back.</b> Removing an exhaustion that came from an exhaust card returns that card to
				your deck. Some effects bring one back too: Cupid's arrow, for example, comes back after a recall
				effect.
			</li>
		</ul>
	</section>

	<section id="wl-corps">
		<h2>Corps</h2>
		<p>
			Wizards and units can form a <b>corps</b>: they stack on a single tile and move as one. You
			put them in order, one to each place, so by default a corps holds up to 3:
			<b>front</b>, <b>middle</b> and <b>back</b>.
		</p>
		<ul>
			<li>A corps is slower but has more stamina.</li>
			<li>Ordering the leader moves the whole corps.</li>
			<li>
				A "follow the leader" mode makes a line, and a trailblazing leader speeds up the rest.
			</li>
		</ul>
		<h3>Attacking a corps</h3>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Attack</th><th>Who it can hit</th><th>Extra fate</th></tr></thead>
				<tbody>
					<tr><td><b>Melee</b></td><td>Only whoever is at the front</td><td>None</td></tr>
					<tr
						><td><b>Ranged</b></td><td>One specific member, anywhere in the order</td><td
							>1 per place back (2 to reach the back of 3)</td
						></tr
					>
					<tr><td><b>Area (AOE)</b></td><td>Everyone</td><td>None</td></tr>
				</tbody>
			</table>
		</div>
		<h3>Shared protection</h3>
		<p>
			The order you set is what decides each member's defense. The catch with standing further back:
			everyone in front of you adds to your protection. The one at the back gets bonuses from both
			members ahead of it, the middle from the front. There's no minimum damage, so a well-protected
			member can take 0 from a hit.
		</p>
		<h3>Flanking</h3>
		<ul>
			<li>
				<b>Partly flanked</b> (enemies on 2 tiles around the corps that aren't next to each other: the
				second one is on any of the 3 tiles roughly opposite the first): attackers can hit anyone in
				it and pay no extra fate, and only half the shared protection applies.
			</li>
			<li>
				<b>Fully surrounded</b> (3 enemies evenly spaced around it, or 4 anywhere around it): attacks
				ignore shared protection completely.
			</li>
			<li>
				Flanking never gets past <b>personal protection</b>, the protection a character has from its
				own armor and fortitude.
			</li>
			<li>
				<b>Lobbed</b> is a keyword on attacks: a lobbed attack ignores shared protection for its damage,
				but still pays the extra fate to reach further back.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> How much protection each member in front shares, and what barreling
			attacks do now.
		</p>
	</section>

	<section id="wl-combat">
		<h2>Combat</h2>
		<p>
			Combat is a deck-builder. Wizards and units each have their own cards, and each wizard and
			unit has its own mana, plus a pool of neutral mana.
		</p>
		<h3>Positioning</h3>
		<ul>
			<li>
				In a corps, units in front protect the ones behind (see <a href="#wl-corps">Corps</a>).
				Range decides where you can stand and who you can reach.
			</li>
			<li>
				<b>Lobbed</b> attacks (like a bow) ignore a corps' shared protection for damage, but not for
				fate (see
				<a href="#wl-corps">Corps</a>).
				<b>Barreling</b> attacks hit the front.
			</li>
			<li>
				Flanking a corps lets attackers reach anyone in it, and weakens or removes its shared
				protection.
			</li>
			<li>
				You can move between hexes during a fight, which costs movement. Summons can come in from
				different directions. <span class="open">Open</span> How to handle enemies spread over several
				hexes, and reinforcements.
			</li>
		</ul>
		<h3>Cards</h3>
		<ul>
			<li>
				Each card lists three values: its cost (actions or mana), its damage bonus (usually
				strength) and its fate cost (lowered by intelligence).
			</li>
			<li>
				Spells and attacks share one deck. Speed sets your draws and swagger and magic ability add
				spell-only draws (see <a href="#wl-draw">Drawing cards</a>).
			</li>
			<li>
				Each character can carry unspent mana over to their next turn, up to a maximum: 1 by
				default, and items can raise it. The cap is what stops you over-preparing; to save more,
				brew it into liquid mana potions. Mana can turn into actions (neutral mana → mana → neutral
				action → action).
			</li>
			<li>
				A <b>cantrip slot</b>: a few spells or weapon attacks you can use without drawing them. One
				slot is unique to each character, like a Hearthstone hero power.
			</li>
			<li>Mulligans, possibly scalable (mulligan up to X cards).</li>
			<li>
				Spells can work both in and out of combat: healing either way, a fireball to kill or to warm
				something up, a forceful wind to speed your ship or slow theirs.
			</li>
			<li>
				In-combat upgrades (lower cost, more damage) last until your deck resets at the end of the
				moon cycle.
			</li>
		</ul>
		<div class="options">
			<h4>Earlier draft</h4>
			<p>
				Everyone in the fight shares one combined deck. Draw 2 cards per wizard and 1 per unit. Each
				wizard has their own mana, plus a party pool anyone can spend.
			</p>
		</div>
		<h3>Day and night</h3>
		<ul>
			<li>By day, whoever starts a fight attacks, and it opens in attack mode.</li>
			<li>
				At night your units and buildings can be attacked. The chance grows with how much unexplored
				land is nearby and how dangerous it is.
			</li>
			<li>
				<b>Night spawns.</b> Vision shrinks at night, and enemies spawn in the tiles you can no longer
				see.
			</li>
			<li>
				Defenders get a bonus from the building they're in. Units woken up by an attack are
				<b>startled</b>, a debuff.
			</li>
		</ul>
		<h3>Spell schools</h3>
		<p>
			Fire, ice, water, nature, holy, dark and arcane. What each one does is on the
			<button type="button" class="link" on:click={() => pickTab('spells')}>Spells</button> tab.
		</p>
		<p>
			There's no physical school. Instead, <b>forceful</b> is a keyword any spell or attack can have:
			it adds your strength. Most weapon strikes are forceful.
		</p>
		<h3>Weapons and armor</h3>
		<ul>
			<li>
				<b>Armor</b> is what you wear. It gives <b>protection</b>, which cuts the damage you take
				from every hit. Protection is <b>physical</b>, <b>magical</b> or
				<b>universal</b> (either kind). 1 physical and 1 magical together become 1 universal. Fortitude
				gives physical protection.
			</li>
			<li>
				<b>Armor only protects while you're fortified</b> (see
				<button type="button" class="link" on:click={() => pickTab('gameplay')}>Fortify</button>).
			</li>
			<li>
				<b>Shielding</b> absorbs damage once, then it's gone. Fortifying and some cards give it.
			</li>
			<li>
				A weapon changes one kind of spell or keyword: extra damage, a mana discount, a bonus
				effect, or a "whenever you cast" effect. It can also add copies of its own cards.
			</li>
			<li>Equipment slots: hand, off-hand and clothes (or hat, chest and lower).</li>
			<li>
				<b>Shields</b> work like weapons: they power basic block cards, or add a special card of their
				own to your deck that does something based on the shield. There's no direction to pick; flanking
				covers that.
			</li>
			<li>
				Bows could need arrows, with special arrows too. Thrown weapons leave your deck until you
				pick them up.
			</li>
		</ul>
		<h3>Buildings in combat</h3>
		<ul>
			<li><b>Obelisk:</b> +1 to all combat within 1 hex.</li>
			<li>
				<b>Archer tower:</b> start each combat with some 0-cost damage spells that draw a card. It
				can be upgraded to a <b>spotlight</b>, which costs light each night but sees further and
				makes attacks less likely.
			</li>
			<li><b>Fortifications:</b> every unit starts combat with 1 shielding.</li>
		</ul>
	</section>

	<section id="wl-energy">
		<h2>Fatigue</h2>
		<p>
			Your <b>energy bar</b> is one of <a href="#wl-bars">the four bars</a>. Fatigue is how a tired
			character's deck gets worse.
		</p>
		<ul>
			<li>
				When your deck reshuffles, you get an <b>exhaustion</b> card.
			</li>
			<li>
				<b>Sleep decides the rest.</b> Not sleeping at all during a night adds an exhaustion,
				sleeping through one of the two night turns does nothing, and sleeping through both removes
				one (see <a href="#wl-exhaust">Exhaust</a>).
			</li>
			<li>
				Carrying too much adds <b>weighed down</b> cards (1 mana: draw a card) to your deck, more the
				heavier you are. That makes it punishing to send one overloaded person into a fight.
			</li>
			<li>
				Removing cards from your deck is never impossible, but bigger decks get rewards too. More
				cycles mean more fatigue cards.
			</li>
		</ul>
	</section>

	<section id="wl-cards">
		<h2>Learning spells</h2>
		<ul>
			<li>
				For how learned cards and gear cards get into your deck, see
				<button type="button" class="link" on:click={() => pickTab('gameplay')}>Gameplay</button>.
			</li>
			<li>
				<b>Spell schools</b> (see the
				<button type="button" class="link" on:click={() => pickTab('spells')}>Spells</button> tab). Some
				characters are better with some schools (Pylion with fire, Bex with arcane).
			</li>
			<li>
				<b>Civilian and military spells.</b> Civilian spells are what a wizard does out in the world:
				Mend (which works in combat too), Heal (25 health, balanced against fireball), Blessing of the
				farm, Pickpocket (Sid: steal silver from a building or person. It's a tiered spell: the more
				fate you spend, the higher the tier and the less likely you are to be caught, and getting caught
				has consequences), Franchise (Bobby: a building starts working for his company). Military spells
				go in your combat deck.
			</li>
			<li>
				<b>Knowledge</b> pays for new spells, and teachers and tutors take gold too. Every cast permanently
				(for the rest of the run) takes 1 off learning any spell, 5 off its school and 25 off that exact
				spell.
			</li>
			<li>
				Learning spells of one school makes its rarer spells more likely to turn up. Your reputation
				can matter too: evil schools show up more for the infamous.
			</li>
			<li>
				<b>Teachers and tutors</b> let you target a specific card, even a legendary, for gold and knowledge,
				instead of the study screen's random pulls.
			</li>
			<li>
				<b>Upgradable shops</b>, like Bob's tavern in Battlegrounds. Research makes upgrading
				cheaper, and a better shop shows more cards and rarer ones.
			</li>
			<li>
				<b>Research points</b> buy society-wide upgrades, but only up to your level. Research level also
				upgrades your characters and their starting artifacts.
			</li>
			<li>
				Having several copies of an out-of-combat spell makes it cheaper, or lets you cast it more
				than once a day.
			</li>
			<li>Spells that shape the land (raise or lower it) make you feel more like a wizard.</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> Each character having their own keyword or mechanic, like Hearthstone
			classes. Ideal, but hard to pull off.
		</p>
	</section>

	<section id="wl-research">
		<h2>Knowledge & research</h2>
		<p>
			Wizards spend <b>knowledge</b> in a shop that offers 4 spells, 3 buildings (blueprints) and 2
			traits. A <b>research project</b> refreshes the shop and boosts your research bar.
		</p>
		<p>
			The <b>research bar</b> runs from 0 to 10. The higher it is, the rarer what turns up, and each
			level gives 1 wisdom. An average run should reach level 4, a solid one 6, and it takes an insane
			run to hit 10.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Research level</th><th>Unlocks</th></tr></thead>
				<tbody>
					<tr><td><b>2</b></td><td>A 5th spell in the shop</td></tr>
					<tr><td><b>4</b></td><td>A 4th building in the shop</td></tr>
					<tr><td><b>6</b></td><td>A 3rd trait in the shop</td></tr>
					<tr><td><b>8</b></td><td>Mystical spells can be learned (usually out of reach)</td></tr>
				</tbody>
			</table>
		</div>
		<p>
			The bar fills with a tenth of the knowledge you gain, plus extra from universities, books,
			scrolls and research projects.
		</p>
	</section>

	<section id="wl-shops">
		<h2>Shops & rewards</h2>
		<ul>
			<li>
				<b>Shops</b> take silver for artifacts, units to hire, temporary blueprints, potions, food and
				gold.
			</li>
			<li>
				<b>Traveling salesmen</b> are more likely to carry rare artifacts and blueprints, but move on
				once you've visited and take longer to restock.
			</li>
			<li>
				<b>Cities</b> are permanent. They stock more than salesmen, and sell food, but charge 5% more.
			</li>
			<li>
				<b>Winning a battle</b> gives wizards knowledge and units combat experience. Enemies drop artifacts
				and silver; animals drop food.
			</li>
		</ul>
	</section>

	<section id="wl-resources">
		<h2>Resources</h2>
		<ul>
			<li>
				<b>Not global.</b> Resources are held by a party or an outpost and have to be moved. Places within
				1 tile of each other can share them cheaply. Otherwise someone has to carry them, or a trader
				moves them and makes silver doing it.
			</li>
			<li>
				<b>From the land.</b> Tiles hold silver, ME (magic essence), food and maybe gold. You can spend
				part of a day working the land you're on.
			</li>
			<li>
				<b>Supply and demand.</b> Prices follow how much of something is around, so sending traders to
				where demand is high pays. The economy breaks down into taps, inventory, drains, converters and
				traders. Foreign goods resell high but are hard to find.
			</li>
			<li>
				<b>Teleporting resources</b> needs ME at the receiving end, and a smaller share of it at the
				sending end. That lets you set up somewhere, leave, and keep exploring.
			</li>
			<li>
				<b>Gold</b> gives mana and ME to whoever holds it, and can permanently upgrade one spell. It
				comes as nuggets, ingots and blocks (see Gameplay). Gold left in a city gives that city mana,
				for things like magic farming.
			</li>
			<li>
				<b>Light and heat</b> could be resources: candles, wood and bulbs help at night; clothes and
				shelter keep you warm through the seasons.
			</li>
			<li>
				<b>Building.</b> Costs resources, with ME covering any shortfall. A builder can make a building
				cheaper or faster. At an outpost, materials come from what it produces; away from one you need
				them up front.
			</li>
			<li>
				<b>Working arrangements</b> for people on your land: you take the goods and pay them, they keep
				the goods and pay you rent, or they trade freely and you take a cut.
			</li>
			<li>
				<b>Sustainability.</b> Cut down trees and they're gone. Farm a field too hard and it loses fertility.
				Something like the Lorax may come for you if you start clearing a forest.
			</li>
			<li>
				<b>Industrialized wonders.</b> Use a wonder enough and it gets a worse version of itself: the
				Fountain of Youth becomes walled off, bottled and sold. Its passive effects on the land around
				it fade as you do.
			</li>
		</ul>
	</section>

	<section id="wl-buildings">
		<h2>Buildings</h2>
		<p>
			A building needs its blueprint first, learned with knowledge, then resources to build it, then
			time to construct it, which can be sped up. Magic essence covers whatever resources you're
			short of (see
			<button type="button" class="link" on:click={() => pickTab('gameplay')}>Gameplay</button>).
		</p>
		<h3>Bases</h3>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Base</th><th>Size</th><th>Notes</th></tr></thead>
				<tbody>
					<tr
						><td><b>Tent</b></td><td>A triangle of 3 tiles</td><td
							>Temporary, and can be carried. Sleeps 3</td
						></tr
					>
					<tr
						><td><b>Outpost</b></td><td>1 tile and the 6 around it (7)</td><td
							>Buildings go in the ring around it</td
						></tr
					>
					<tr
						><td><b>Castle</b></td><td>A triangle of 3 tiles and the 9 around it (12)</td><td
						></td></tr
					>
				</tbody>
			</table>
		</div>
		<h3>Blueprints</h3>
		<p>
			Blueprints come in five rarities, and a higher research level makes the rarer ones more
			likely. A rare roll (a 0.1% legendary) gets a small discount, worked out from its base odds,
			so rarer buildings get cheaper over time. Upgrades need the base building first, and show up
			as blueprints of their own.
		</p>

		<div class="table-wrap">
			<table>
				<thead><tr><th>Building</th><th>Rarity</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Wood walls</b></td><td>Filler</td><td
							>Add to any building. A fortification bonus when attacking or defending from it</td
						></tr
					>
					<tr
						><td><b>Farm</b></td><td>Filler</td><td
							>Takes all the food from its tile. Needs a worker</td
						></tr
					>
					<tr
						><td><b>Mine</b></td><td>Filler</td><td
							>Takes all the ME from its tile. Needs a worker</td
						></tr
					>
					<tr
						><td><b>Silo</b></td><td>Filler</td><td
							>Upgrades a farm (or mine). Stores more food, which doesn't rot. Wood, stone or steel:
							50, 100 or 150</td
						></tr
					>
					<tr
						><td><b>Outpost</b></td><td>Common (~20%)</td><td
							>Takes all the resources on its tile, like a city in other games. Buildings next to it
							are cheaper, and it attracts units</td
						></tr
					>
					<tr
						><td><b>School</b></td><td>Common</td><td
							>Teaches units (+1 a part of day, at lower levels). Wizards within 1 tile gain
							knowledge faster</td
						></tr
					>
					<tr
						><td><b>Blacksmith</b></td><td>Common</td><td
							>Turns silver and ME into artifacts. Extracting here gives a better rate than usual</td
						></tr
					>
					<tr
						><td><b>Water wheel</b></td><td>Common</td><td
							>Add to a building next to a river. 1 ME a turn</td
						></tr
					>
					<tr
						><td><b>Stone walls</b></td><td>Common</td><td
							>Add to any building. More fortification than wood</td
						></tr
					>
					<tr
						><td><b>Wall</b></td><td><span class="open">Open</span></td><td
							>A standalone wall that gives 3 protection, with a movement penalty to enter its tile.
							The blueprint always cycles back into your deck</td
						></tr
					>
					<tr
						><td><b>Dome shield</b></td><td><span class="open">Open</span></td><td
							>Blocks lobbed attacks, but can just be walked into</td
						></tr
					>
					<tr><td><b>Brewery</b></td><td>Rare (~5%)</td><td>Turns ME into potions</td></tr>
					<tr
						><td><b>Archer tower</b></td><td>Rare</td><td
							>Worked by a unit with a ranged weapon, it attacks and defends any building within 2
							tiles, with a 2-height advantage</td
						></tr
					>
					<tr
						><td><b>Military academy</b></td><td>Rare</td><td
							>Upgrades a school or university. Draws in units with more strength, speed and
							fighting bias. +1 learning for archers and swordsmen</td
						></tr
					>
					<tr
						><td><b>Wizard academy</b></td><td>Rare</td><td
							>Upgrades a school or university. Draws in units with spellcaster bias and some
							knowledge. +1 learning for spellcasters</td
						></tr
					>
					<tr
						><td><b>Pop-up castle</b></td><td>Epic (~1%)</td><td
							>A much stronger outpost that comes with walls and a farm</td
						></tr
					>
					<tr
						><td><b>University</b></td><td>Epic</td><td
							>Upgrades a school. +3 a part of day at every level, and boosts wizards' knowledge and
							research</td
						></tr
					>
					<tr
						><td><b>Moving structure</b></td><td>Legendary (~0.1%)</td><td
							>Add to any building, which then moves like a unit (1 tile a part of day). From time
							spent in the labyrinth, or maybe Baba Yaga's house</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<p class="aside">
			Only one of each legendary can exist in a game, and most are found in some unique way.
		</p>
	</section>

	<section id="wl-food">
		<h2>Food</h2>
		<ul>
			<li>
				<b>Four food types:</b> fruit, vegetable, protein and carb, plus water. Each type has its
				own special effect (below). Eating all four counts as eating more and
				<b>doubles every effect</b>; three of four gives part of the boost.
			</li>
			<li>
				<b>Eating</b> means slotting food into each type, plus a misc slot. Food in the misc slot does
				nothing on its own, but triggers its own special effect when you eat all four types (see below).
				Some foods count as more than one type (milk as protein or fat). Salt stops the rest from rotting.
				A coconut counts as every type and gives water.
			</li>
			<li>
				Food rots over time. Salt halves how fast; spice adds a morale bonus. Both can go into
				potions too.
			</li>
			<li>
				Animals are food on the hoof: cattle give twice the meat, and a horse can be ridden until it
				dies.
			</li>
			<li>
				The cornucopia can go in any slot for free. A button can eat your best mix automatically.
			</li>
		</ul>
		<h3>What each type does</h3>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Type</th><th>Effect</th><th>Eating all four</th></tr></thead>
				<tbody>
					<tr><td><b>Carb</b></td><td>Food in this slot fills you 25% more</td><td>50% more</td></tr
					>
					<tr
						><td><b>Protein</b></td><td
							>A small chance to raise your strength: 1% for each one eaten</td
						><td>2% each</td></tr
					>
					<tr><td><b>Fruit</b></td><td>+0.1 morale</td><td>+0.2 morale</td></tr>
					<tr><td><b>Vegetable</b></td><td>+0.1 health</td><td>+0.2 health</td></tr>
					<tr
						><td><b>Misc</b></td><td>Nothing</td><td
							>A special effect unique to each food (peppers make fire spells cheaper and warm you
							up)</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<div class="options">
			<h4>Earlier draft</h4>
			<p>
				Four food types: <b>grain</b> (wheat, corn, rice; eaten 1 to 1), <b>protein</b>
				(beans, fish, hunted meat; eaten 2 at a time, with a small chance to raise strength or speed),
				<b>fruit</b>
				(bananas from the rainforest, berries picked while exploring; eaten 3 at a time, and heals a
				little) and <b>vegetables</b> (eaten 2 at a time). Corn counts as grain and vegetable. Rivers
				and oceans might be endless fishing.
			</p>
		</div>
	</section>

	<section id="wl-morale">
		<h2>Morale, traits & relationships</h2>
		<p>Morale itself is one of <a href="#wl-bars">the four bars</a>.</p>
		<ul>
			<li>
				<b>Loyalty</b> decides how much an outpost sends you.
			</li>
			<li>
				<b>Relationships.</b> It's usually better if your two wizards like each other, though hating
				each other has its niche benefits.
			</li>
			<li>
				<b>Interests.</b> Everyone has a hidden interest vector. You learn more of it (their favorite,
				their least favorite, how much) as they warm to you. It decides how fast they learn a task and
				how much they enjoy it, and big events can change it.
			</li>
			<li>
				<b>Traits</b> can be temporary or permanent, and their strength is rolled, so the same trait
				can be good or bad. Gaining traits makes similar, rarer ones more likely. They're all listed
				on the
				<button type="button" class="link" on:click={() => pickTab('traits')}>Traits</button> tab.
			</li>
			<li>
				<b>Influence</b> lets wizards talk people into things. It costs less with people who like you.
			</li>
			<li>
				<b>Conversation</b> tests how observant you are: in a dialogue with a city, can you remember
				what they wanted when you offer a bribe?
			</li>
			<li>
				<b>Discovering people.</b> Characters have hidden facts, like a passion that lets them learn
				in a unique way. You might only notice them with a journal.
			</li>
		</ul>
	</section>

	<section id="wl-faith">
		<h2>Faith & religion</h2>
		<p>
			Religion is mostly a way of manipulating <a href="#wl-fate">fate</a>: the evil (dark) side
			exploits it, and the good (holy) side aligns you with it.
		</p>
		<ul>
			<li>
				<b>Faith</b> comes from unspent fate plus your fate level, into your own pool. Spend it to upgrade
				your fate. You can only store as much as your next upgrade costs; the rest overflows to your
				religion.
			</li>
			<li>
				<b>Religions</b> have a shared pool of faith from all their followers, spent on permanent upgrades,
				temporary boosts for followers, and effects (cards and spells their followers have).
			</li>
			<li>
				<b>Founding.</b> From fate level 4, anyone can found their own religion for 50 faith. You pick
				its type (monotheistic, polytheistic or pantheism) and its 3 starting tenets, and it stays in
				the world, for future runs too, while anyone follows it.
			</li>
		</ul>
		<p>
			The details, including making your own religion, are on the
			<button type="button" class="link" on:click={() => pickTab('fate')}
				>Fate & religion tab</button
			>.
		</p>
	</section>

	<section id="wl-fame">
		<h2>Fame, notoriety & morality</h2>
		<ul>
			<li>
				<b>Two hidden bars</b>, one for good and one for evil. Good doesn't cancel out evil: you can
				rack up a lot of both and be chaotic neutral.
			</li>
			<li>
				<b>Consequences you can see.</b> Repeat offences lower morality more. People are crushed or take
				on bad traits. Players and cities hate you on sight. There's a reward for your arrest. Evil is
				a feeling, after all.
			</li>
			<li>
				<b>Fame and notoriety</b> carry over between runs. As your reputation grows you unlock new rewards
				and better starting funding. Notoriety fades over time, and events can change someone else's
				(find their journal and they get more famous).
			</li>
			<li>
				<b>Locals remember you.</b> Being friendly gets you tips on nearby places, directions to the
				city, and better prices.
			</li>
			<li>
				<b>Obligations.</b> Trade favors: an immediate reward now, a challenge you must complete later.
				Quests raise your standing with groups.
			</li>
			<li>
				Some people won't be under your control at all: they move to your cities, and you can tax
				them.
			</li>
		</ul>
	</section>

	<section id="wl-progress">
		<h2>Progression</h2>
		<p>
			There are no permanent upgrades between runs, only permanent changes: new choices, new
			starting pieces and new mechanics, with a small, temporary boost for struggling players (more
			starting funds from fame). Struggling players also need less to level up.
		</p>
		<h3>Unlocking the world</h3>
		<p>
			Mechanics arrive one at a time, each with a new wizard, so complexity grows with the
			difficulty. At the start, resources barely exist: only magic essence, and food with no types.
		</p>
		<ol class="unlocks">
			<li>The start: Merlin and Knick</li>
			<li>Resources (building materials): Candice</li>
			<li>Food that rots, food types and water: Frank the Founder</li>
			<li>Time, moon cycles and seasons: the witch, or Thomas</li>
			<li>Temperature and weather: Pylion</li>
			<li>Memory: people recognize you, hostility grows, and fame takes hold</li>
			<li>Cartography: the map locks in, and the hunt for the City of Gold begins</li>
		</ol>
		<p>
			Some mechanics unlock through account levels, others by finishing things. The final ascension
			level could lock in everything that came before: the map, the wizards, the religions.
		</p>
		<h3>Difficulty levels</h3>
		<p>
			Ten levels, each unlocked by beating the one before. Every level adds 2 tiles to the edge of
			the map (more to explore, so runs go longer while monsters scale up), raises all costs by 1%,
			and makes enemies grow 5% faster (up to 50%). Each level also adds one twist, and they stack:
		</p>
		<ul>
			<li>Each wizard starts with a curse (a negative trait).</li>
			<li>Food decays, 2% a turn.</li>
			<li>Low funding: 25% less of every starting resource.</li>
			<li>
				<b>Origin flag:</b> a wizard must carry it at all times and bring it to the City of Gold. It
				weighs 10 and is a useless card in combat. It could be a random mystery object, or a task for
				each wizard.
			</li>
			<li>
				<b>Fighting forest:</b> monsters are 10% more aggressive, and fewer passive animals.
			</li>
			<li><b>Mother's guidance:</b> monsters start working together.</li>
			<li><b>Multiple protectors:</b> a second boss, and 5% more monsters.</li>
			<li>
				<b>Desolate waste:</b> resources are 25% less likely to spawn and give 25% less.
			</li>
		</ul>
		<p class="aside">
			Other twists to consider: body temperature (too hot tires you, too cold hurts you), resources
			that make building cost 10% more, and needing water (the lava land has none).
			<span class="open">Open</span> How this fits with unlocking the world, which also brings in rotting
			food and water.
		</p>
		<h3>Custom wizards</h3>
		<p>
			Get units (not just wizards) to the City of Gold to unlock custom wizards: set their stats,
			and get a random mix of two other wizards' card sets and one of their traits.
		</p>
	</section>

	<section id="wl-epithets">
		<h2>Epithets</h2>
		<p>
			Epithets are achievements that fill in the blank in "Merlin the ___". Every wizard unlocks
			their own by surviving to the City of Gold, and others come from notable feats (escaping the
			labyrinth, becoming a king). Once unlocked, any character can pick one at the start of a run
			(your two wizards can't pick the same one), and each has its own effect. The full list is on
			the
			<button type="button" class="link" on:click={() => pickTab('epithets')}>Epithets tab</button>.
		</p>
	</section>
</article>

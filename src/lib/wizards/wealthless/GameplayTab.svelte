<!-- src/lib/wizards/wealthless/GameplayTab.svelte -->
<!-- The "Gameplay" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article class="rules">
	<p class="intro">
		How a turn actually plays. The game is turn based, and most of what you do comes from playing
		cards, but a few actions are always there for every wizard and unit.
	</p>

	<section>
		<h2>A turn</h2>
		<h3>Start of the turn</h3>
		<ul>
			<li>
				<b>Roll fate.</b> Each wizard rolls a d20 plus their prosperity minus their doom (see
				<button type="button" class="link" on:click={() => pickTab('fate')}>Fate</button>), into the
				shared pool, and each unit rolls a d4 for itself (see
				<button type="button" class="link" on:click={() => pickTab('rules')}>the rules draft</button
				>).
			</li>
			<li>
				<b>Draw cards.</b> Every character you control (both wizards and every unit) has their own hand,
				and draws 1 card per 10 speed, plus spell draws equal to swagger ÷ 10 × magic ability ÷ 100.
				A character who slept last turn draws nothing.
			</li>
			<li>
				<b>Gain mana:</b> by default, the sum of your other stats × magic ability ÷ 100. Anything left
				over from last turn carries over, up to your max (1 by default).
			</li>
			<li>
				<b>Buildings trigger.</b> Every per-turn effect from your buildings happens now.
			</li>
			<li>
				<b>Start-of-turn effects</b> from items, traits and places happen now, like the energy drink's
				−6 energy or morale drifting down.
			</li>
		</ul>
		<h3>Everyone has their own 5 hours</h3>
		<p>
			Every wizard and every unit gets its own 5 hours to spend each turn. They all act in parallel,
			so everything done in a turn is happening at the same time: one wizard can spend their hours
			walking while the other casts and a unit mines. The turn is over once everyone's hours are
			spent, or you end it.
		</p>
		<ul>
			<li>
				<b>Every action takes time</b> from the hours of whoever does it. Giving a unit an order also
				takes some of the ordering wizard's hours.
			</li>
			<li>
				<b>Most actions drain energy</b>, unless they have the rest trait.
			</li>
			<li>
				<b>How you spend your hours sets your healing.</b> A full turn of activity heals 1 health, a
				full turn of rest (hours unused, or spent on rest actions) heals 2, and a turn asleep heals
				3. A mixed turn heals the weighted average over its 5 hours. Sleeping takes the whole turn,
				and you draw no cards the next turn (see
				<button type="button" class="link" on:click={() => pickTab('rules')}>the four bars</button
				>).
			</li>
			<li>
				<b>Play cards.</b> Most actions, and most of your damage, come from the cards in your hand, paid
				for with mana (and fate, where a card needs it).
			</li>
			<li>
				<b>Take the basic actions.</b> These are always available, whatever you've drawn.
			</li>
		</ul>
	</section>

	<section>
		<h2>Basic actions</h2>
		<p>
			To start with there are five: <b>move</b>, <b>basic strike</b>, <b>interact</b>,
			<b>work</b>
			and <b>fortify</b>. Wizards take them directly, and units take them when ordered (which costs
			the ordering wizard time too).
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Action</th><th>How</th><th>Cost</th><th>Limit</th></tr></thead>
				<tbody>
					<tr
						><td><b>Move</b></td><td
							>Select a unit, or a whole corps, and drag to where you want them to go</td
						><td
							>Each one spends the time the move takes from its own hours, based on its speed
							(movement points per hour, counted to the nearest tenth of an hour)</td
						><td>As far as its hours allow. Not in a turn you fortify</td></tr
					>
					<tr
						><td><b>Basic strike</b></td><td>Attack with the equipped weapon</td><td
							>The time and fate cost set by the weapon equipped</td
						><td>Once per turn</td></tr
					>
					<tr
						><td><b>Interact</b></td><td>Interact with what's on a tile</td><td
							>Each kind of interaction has its own cost</td
						><td>As many times as your hours allow</td></tr
					>
					<tr
						><td><b>Work</b></td><td
							>Work the tile you're on, or speed up something in progress there</td
						><td>Time</td><td>Once per tile and once per person, each turn</td></tr
					>
					<tr
						><td><b>Fortify</b></td><td>Dig in: gain shielding and draw a combat card</td><td
							>4.5 hours (4 with the defender trait)</td
						><td>Not in a turn you move</td></tr
					>
				</tbody>
			</table>
		</div>
		<h3>Move</h3>
		<ul>
			<li>Click a unit or a corps to select it, then drag to the tile you want.</li>
			<li>
				Everyone selected moves, and every one of them spends the time it takes to get there. You
				move whole tiles.
			</li>
		</ul>
		<h3>Basic strike</h3>
		<ul>
			<li>Usable exactly once per turn. The rest of your damage comes from playing cards.</li>
			<li>
				Every <button type="button" class="link" on:click={() => pickTab('items')}>weapon</button> has
				its own time and fate cost for its basic strike. Melee weapons cost less fate than ranged ones.
			</li>
			<li>
				Most weapon strikes are <b>forceful</b>: your strength is added to them (see
				<button type="button" class="link" on:click={() => pickTab('spells')}>Spells</button>).
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> The actual time and fate cost for each weapon, and for striking
			with no weapon.
		</p>
		<h3>Interact</h3>
		<ul>
			<li>
				Interacting with a tile does something that depends on what's there. Interacting with a
				shop, for example, opens the shop.
			</li>
			<li>
				Learning about the land isn't part of it: that's what the explore cards (and sense) are for.
			</li>
			<li>Every interaction has its own cost.</li>
			<li>There's no limit per turn: you can interact as many times as your hours allow.</li>
			<li>
				<b>Looting</b> is an interaction: you loot a tile, a chest or a body by interacting with it.
			</li>
			<li>
				<b>Working buildings.</b> Interacting with a building that works a tile (like the exact tile
				an outpost stands on) works it for you. Since work is limited to once per tile and once per person,
				this is how a unit effectively works more tiles in a turn.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> What each interaction costs (time, fate or something else).
		</p>
		<h3>Work</h3>
		<ul>
			<li>Works the tile you're on, the same way the explore cards work a known tile.</li>
			<li>
				It can also speed up something in progress on the tile, like a building under construction.
			</li>
			<li>
				<b>Once per tile, once per person.</b> Each turn only one person can work a given tile, and each
				person can only work once. Both reset at the end of the turn.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> How long working takes, what it gives on each kind of tile, and
			how much it speeds things up.
		</p>
		<h3>Fortify</h3>
		<ul>
			<li>Like fortifying in Civilization VI: you spend most of your turn digging in.</li>
			<li>It takes 4.5 hours, or 4 with the <b>defender</b> trait.</li>
			<li>
				<b>Move or fortify, not both.</b> Once you've moved in a turn, fortify is locked until the next
				one, and once you've fortified, move is locked.
			</li>
			<li>
				You gain <b>shielding</b> (damage absorbed once), an amount based on the
				<b>armor</b>
				you're wearing and the <b>protection</b> it gives (how much it cuts the damage you take).
			</li>
			<li>You draw a combat card, which can be offensive or defensive.</li>
			<li>
				<b>Armor only protects while fortified.</b> The protection from the armor you wear only applies
				once you've fortified, so digging in is how you get its benefit.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> How much shielding it gives, and how long the shielding lasts.
		</p>
	</section>
	<section>
		<h2>Starting deck</h2>
		<p>
			The starting deck is 9 fixed cards, plus attacks from your starting weapon and blocks from
			your starting defensive gear, so its size depends on what you start with.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Card</th><th>Copies</th><th>Effect</th></tr></thead>
				<tbody>
					<tr
						><td><b>Explore</b></td><td>4</td><td
							>On an unknown tile, reveals details about it (explores it). On a known tile, works it</td
						></tr
					>
					<tr><td><b>Soothe</b></td><td>1</td><td>1 mana: heal 5</td></tr>
					<tr
						><td><b>Extract</b></td><td>1</td><td
							>A spell: pick up to 5 things to turn into magic essence, from stacks of up to 10
							resources, single gold stacks, or the tile you are on (see Building)</td
						></tr
					>
					<tr
						><td><b>Sense</b></td><td>1</td><td
							>A spell, and a stronger explore that costs mana: shows more detail, and can show what
							you're near too</td
						></tr
					>
					<tr
						><td><b>Dock blueprint</b></td><td>1</td><td
							>Innate: always starts at the top of your deck. Builds your dock, and decides where
							you touch down (see Landing in the rules draft)</td
						></tr
					>
					<tr
						><td><b>Outpost blueprint</b></td><td>1</td><td
							>Builds an outpost. Single use: once played it's gone for good</td
						></tr
					>
					<tr
						><td><b>Basic block</b></td><td>Depends on gear</td><td
							>Triggers the block effect of your armor, weapon or shield. How many you get depends
							on your starting gear</td
						></tr
					>
					<tr
						><td><b>Weapon attacks</b></td><td>1–3, by weapon</td><td
							>Attack cards from your starting weapon. How many depends on the weapon</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<p class="aside">
			<span class="open">Open</span> What a basic block costs, what explore, extract, sense and the weapon
			attacks cost, and whether units start with the same deck.
		</p>
	</section>

	<section>
		<h2>Adding cards to your deck</h2>
		<p>
			New cards come into your deck in two main ways: you learn them, or your gear gives them to
			you.
		</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Cards</th><th>How you get them</th></tr></thead>
				<tbody>
					<tr
						><td><b>Spells</b></td><td
							>Only by learning: on the study screen, from a teacher, or from a tutor</td
						></tr
					>
					<tr
						><td><b>Other actions</b></td><td
							>Learned the same way as spells, or from gear. Buying a pickaxe, for example, gives
							you a copy of its mine action</td
						></tr
					>
				</tbody>
			</table>
		</div>

		<h3>Learning</h3>
		<ul>
			<li>
				<b>The study screen</b> is the knowledge shop: 4 spells, 3 buildings (blueprints) and 2 traits.
				It only takes knowledge: no gold or silver.
			</li>
			<li>
				<b>Teachers and tutors</b> work much the same way, and are where money comes in: they cost gold
				as well as knowledge. They let you pick a specific card, even a legendary, instead of the study
				screen's random options. Teachers are people you meet or units who know the subject; a unit's
				bonus as a teacher at a school comes from how much it knows of that subject.
			</li>
		</ul>

		<h3>Learning rate</h3>
		<ul>
			<li>
				<b>Intelligence</b> multiplies the points you earn towards learning every spell and other skill:
				80 intelligence means you get 80% of the points.
			</li>
			<li>
				<b>Casting a spell makes others cheaper to learn.</b> Every cast takes 1 off the cost of learning
				any spell, 5 off spells of the same school, and 25 off that exact spell (if you don't own it
				yet, like a generated one). The discounts are permanent for the rest of the run.
			</li>
			<li>
				<b>Knowledge bias:</b> units learn each trait line at a bonus of (bias − 50), on a 0–100 scale.
			</li>
			<li>
				<b>Other modifiers:</b> Bex's elbow pads give +1 knowledge a part of day to everyone within 2
				hexes. Alcohol raises morale but slows learning. Fore thought gives about 5% more learning, but
				a quarter of your knowledge goes towards discounting the purchase after next.
			</li>
		</ul>

		<h3>Research</h3>
		<ul>
			<li>
				The <b>research bar</b> runs from 0 to 10 and fills with a tenth of the knowledge you gain, plus
				extra from universities, books, scrolls and research projects.
			</li>
			<li>
				Each level raises the odds of rarer cards, and levels 2, 4 and 6 add a spell, a building and
				a trait to the study screen. An average run should reach level 4, a solid one 6.
			</li>
			<li>
				<b>Mystical spells</b> can only be learned from level 8, so they're usually out of reach.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> How the study screen is laid out, and whether a gear card leaves
			your deck when you sell or unequip the gear.
		</p>
	</section>

	<section>
		<h2>Building</h2>
		<p>Building something takes three steps:</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Step</th><th>What it is</th><th>Cost</th></tr></thead>
				<tbody>
					<tr><td><b>1. Blueprint</b></td><td>Learning how to build it</td><td>Knowledge</td></tr>
					<tr
						><td><b>2. Building</b></td><td>Playing the blueprint to start it</td><td
							>Resources (wood, iron and so on). Whatever you're short of is covered by magic
							essence</td
						></tr
					>
					<tr
						><td><b>3. Construction</b></td><td>The building going up</td><td
							>Time. Each building takes a set amount, and it can be sped up (working the tile, a
							builder)</td
						></tr
					>
				</tbody>
			</table>
		</div>
		<p>
			Blueprints come from the study screen, like spells, and the buildings themselves are listed
			under <button type="button" class="link" on:click={() => pickTab('rules')}>Buildings</button>
			in the rules draft.
		</p>

		<h3>Blueprints are cards</h3>
		<p>
			A blueprint you learn goes into your deck. You draw it like any other card, and play it from
			your hand to build.
		</p>
		<ul>
			<li>
				<b>Capped.</b> Some blueprints can only be played a set number of times. A legendary one is usually
				once.
			</li>
			<li><b>Uncapped.</b> Others can be built as often as you draw them.</li>
			<li>
				<b>Exhaust.</b> A blueprint with the exhaust keyword is out once played, until it comes
				back, and an exhaustion card takes its place (see
				<button type="button" class="link" on:click={() => pickTab('rules')}>Exhaust</button> in the
				rules draft). It comes back when a full night's sleep removes that exhaustion.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> Whether a capped blueprint leaves your deck once it's used up.
		</p>

		<h3>Magic essence (ME)</h3>
		<p>
			Magic essence comes from alchemy: the idea that there is one thing everything is made of.
			That's why it can stand in for any resource you don't have.
		</p>
		<ul>
			<li>
				<b>Extracting gold</b> with the extract spell makes magic essence without using the gold up.
			</li>
			<li>
				<b>Extracting any other resource</b> destroys it, converting it into magic essence at some rate.
			</li>
			<li><b>Gold</b> also makes magic essence passively.</li>
			<li>
				<b>Blacksmiths</b> extract better. Finding (or building) a blacksmith lets you extract at a better
				rate than usual.
			</li>
		</ul>

		<h3>The extract spell</h3>
		<ul>
			<li>
				<b>Up to 5 slots.</b> Each cast lets you pick up to 5 things to extract from.
			</li>
			<li>
				<b>What fits in a slot</b> by default: a stack of up to 10 of a resource that can be converted,
				or a single stack of gold (a nugget, an ingot or a block).
			</li>
			<li>
				<b>The tile you're on</b> shows up as an option when it can be extracted. It takes up several
				slots (usually about 3), destroys the resource on the tile, and gives you a lot of it.
			</li>
		</ul>
		<p class="aside">
			<b>Before resources unlock.</b> To keep the early game simple there are no resources to convert
			at first, and magic essence is the only thing extraction makes. Until resources are unlocked (the
			first unlock), the extract spell can only extract gold, or destroy a tile's resource for magic
			essence instead of getting the resource itself. Buildings are paid for in magic essence alone.
		</p>

		<h3>Gold</h3>
		<p>
			Gold comes in three sizes. Nine of one size merge into one of the next. Gold passively makes
			the same amount of mana and magic essence. Extracting gold gives ten times as much magic
			essence.
		</p>
		<div class="table-wrap">
			<table>
				<thead
					><tr
						><th>Gold</th><th>Made from</th><th>Mana (passive)</th><th>ME (passive)</th><th
							>ME (extracted)</th
						></tr
					></thead
				>
				<tbody>
					<tr><td><b>Nugget</b></td><td>Found</td><td>0.01</td><td>0.01</td><td>0.1</td></tr>
					<tr><td><b>Ingot</b></td><td>9 nuggets</td><td>0.1</td><td>0.1</td><td>1</td></tr>
					<tr><td><b>Block</b></td><td>9 ingots</td><td>1</td><td>1</td><td>10</td></tr>
				</tbody>
			</table>
		</div>
		<p class="aside">
			<span class="open">Open</span> Whether the passive amounts are per turn, the rate other resources
			convert at, and how long extracting takes.
		</p>
	</section>

	<section>
		<h2>How a run ends</h2>
		<p>
			A run ends once both wizards are gone. Each wizard is gone when they either die or leave, so
			one dying and the other leaving ends it too.
		</p>
		<ul>
			<li><b>Dying.</b> A wizard whose health hits zero dies.</li>
			<li>
				<b>Leaving.</b> A wizard can leave voluntarily, or leaves when their morale drops to zero.
			</li>
		</ul>
		<h3>Failing the king's ransom</h3>
		<p>
			Not paying the king's ransom doesn't end the run on its own. Instead it wears you down towards
			the conditions above:
		</p>
		<ul>
			<li>
				<b>Moral weight grows.</b> Every day the ransom goes unpaid adds 1 moral weight, so the morale
				drop keeps growing.
			</li>
			<li>
				<b>The king remembers.</b> Across runs, that king comes to dislike that wizard, and gives less
				funding overall.
			</li>
			<li><b>The king's units turn hostile.</b></li>
		</ul>
		<p>
			Together these drain your health and morale until a wizard dies or leaves, but they're never
			an instant fail.
		</p>
		<h3>Moral weight</h3>
		<p>
			<b>Moral weight</b> (<i>W</i>) is a permanent morale penalty. A character's morale
			<i>x</i> becomes (1 + 0.1<i>W</i>)(<i>x</i> − 0.1<i>W</i>), so every point makes it harsher.
			Each of these adds 1 to <i>W</i>:
		</p>
		<ul>
			<li>Every day the king's ransom goes unpaid.</li>
			<li>
				Every time Knick dies and revives (see
				<button type="button" class="link" on:click={() => pickTab('wizards')}
					>Chivalry never dies</button
				>).
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> How long the king's dislike lasts, and whether paying late stops
			the morale penalty.
		</p>
	</section>
</article>

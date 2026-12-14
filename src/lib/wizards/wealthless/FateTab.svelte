<!-- src/lib/wizards/wealthless/FateTab.svelte -->
<!-- The "Fate & religion" tab of /WealthlessWizards. -->
<script lang="ts">
	import FateUpgradeTable from '../FateUpgradeTable.svelte';

	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article class="rules">
	<p class="intro">
		Fate isn't a single number. It's made of pieces that are each either
		<b>prosperity</b> (luck on your side) or <b>doom</b> (luck against you). Think of them as cards
		that can be flipped from one side to the other. Fate earns faith, and faith is what religion
		runs on. This tab is the whole system; the
		<button type="button" class="link" on:click={() => pickTab('rules')}>rules draft</button>
		covers how fate is spent.
	</p>

	<nav class="toc" aria-label="Fate and religion contents">
		<a href="#fr-fate">Prosperity and doom</a>
		<a href="#fr-faith">Gaining faith</a>
		<a href="#fr-upgrade">Upgrading</a>
		<a href="#fr-convert">Converting</a>
		<a href="#fr-religion">Religion</a>
		<a href="#fr-pool">The religion's pool</a>
		<a href="#fr-spend">Upgrades, boosts & effects</a>
		<a href="#fr-make">Making a religion</a>
		<a href="#fr-evolve">How religions evolve</a>
	</nav>

	<section id="fr-fate">
		<h2>Prosperity and doom</h2>
		<ul>
			<li>
				<b>Roll bonus = prosperity − doom.</b> Each wizard rolls a d20 at the start of the turn and adds
				their bonus, into the shared pool.
			</li>
			<li>
				<b>Fate level = prosperity + doom.</b> Both count here. Your fate level is how much fate you
				have in total, whichever way it faces.
			</li>
			<li>
				<b>Every wizard has their own</b> prosperity and doom, even though the rolls go into one shared
				pool.
			</li>
		</ul>
		<p class="aside">
			Example: 3 prosperity and 1 doom is a roll bonus of +2 and a fate level of 4. Most wizards
			start with neither. Wyla the Witch starts at fate level 2: 1 prosperity and 1 doom, or (with
			starting choices unlocked later) 2 prosperity or 2 doom.
		</p>
	</section>

	<section id="fr-faith">
		<h2>Gaining faith</h2>
		<p>At the end of the turn, each wizard gains faith equal to:</p>
		<ul>
			<li><b>The fate they have left over</b> and didn't spend, plus</li>
			<li><b>Their fate level.</b></li>
		</ul>
		<p>
			So doom isn't all bad: a doomed wizard rolls worse but still builds faith as fast as a blessed
			one.
		</p>
		<ul>
			<li>
				<b>Faith goes into the wizard's own pool</b>, not a shared one, even though the fate it came
				from was rolled into the shared pool.
			</li>
			<li>
				<b>It's capped.</b> A wizard can only store as much faith as their next upgrade costs (see
				<a href="#fr-upgrade">Upgrading</a>). Any faith made beyond that goes to their religion
				automatically.
			</li>
			<li>
				<b>Sending faith up.</b> A wizard can choose to send some of their faith up to their
				religion's shared pool (see <a href="#fr-pool">The religion's pool</a>).
			</li>
		</ul>
		<p class="aside">
			Example: the wizard above ends the turn with 3 fate unspent, so they gain 3 + 4 = 7 faith.
		</p>
	</section>

	<section id="fr-upgrade">
		<h2>Upgrading</h2>
		<p>
			Spend faith to <b>upgrade</b>: you gain 1 prosperity, and your fate level goes up by 1. Each
			upgrade costs more than the last:
		</p>
		<p><b>Cost to upgrade to level x = BASE + C × x × (x − 1)</b></p>
		<p>
			x is the fate level you're upgrading to, so doom makes your next upgrade cost more just like
			prosperity does. Your first upgrade (to level 1) always costs just BASE. To start with, <b
				>BASE = 50</b
			>
			and <b>C = 10</b>.
		</p>
		<FateUpgradeTable />
		<h3>The cost is also your cap</h3>
		<p>
			The faith needed for your next upgrade is also the <b>most faith you can store</b>. Anything
			you make past it overflows to your religion's pool automatically.
		</p>
		<p>
			The cap is what locks the strongest religious effects behind higher fate levels: an effect
			that costs more faith than your cap can't be cast, because you can never save up enough. A
			level-0 wizard can hold 50 faith; a level-4 wizard can hold 250.
		</p>
	</section>

	<section id="fr-convert">
		<h2>Converting</h2>
		<p>
			Converting flips one piece from one side to the other. It never changes your fate level, only
			which way it faces.
		</p>
		<div class="cards-2">
			<div class="card">
				<h3>Prosperity → doom</h3>
				<p>
					Comes with a <b>positive, powerful effect</b>. You're trading your luck for power right
					now. This is the dark side's way of exploiting fate.
				</p>
			</div>
			<div class="card">
				<h3>Doom → prosperity</h3>
				<p>
					Usually comes with a <b>negative effect or a cost</b>. This is the holy side's way of
					aligning you with fate.
				</p>
				<p>
					<b>Repent</b> (card): costs mana. Convert 1 doom to prosperity. Exhaust.
				</p>
			</div>
		</div>
	</section>

	<section>
		<h2>Everyone else</h2>
		<p>
			Units, and in turn everyone in the world, can have prosperity and doom too, but theirs is
			usually very low. A unit rolls its d4 plus its prosperity, minus its doom.
		</p>
	</section>

	<section>
		<h2>What doesn't change it</h2>
		<ul>
			<li>
				<b>Dying.</b> There's no respawning, so death doesn't touch prosperity or doom. The one
				exception is the mythical
				<button type="button" class="link" on:click={() => pickTab('spells')}>Resurrection</button> spell.
			</li>
			<li>
				<b>Character level.</b> Reaching a level doesn't give any fate. Faith is the only way to upgrade.
			</li>
		</ul>
	</section>

	<section id="fr-religion">
		<h2>Religion</h2>
		<p>
			Religion is mostly a way of manipulating fate: the evil (dark) side exploits it, and the good
			(holy) side aligns you with it. Fate and faith are closely tied together.
		</p>
		<ul>
			<li>
				<b>Faith works like Civ's.</b> Spend it on things like divine healing. People who witness acts
				of faith become believers, and believers make faith.
			</li>
			<li>
				<b>Faith belongs to people, not cities</b>, though cities affect people. Religious pressure
				is on people, not places.
			</li>
			<li>
				<b>Leading a religion.</b> To lead a religion, a person needs enough faith in it. The
				<b>religious leader</b> trait (a spellcaster upgrade) can build holy sites: better outposts
				that help morale and healing, maybe with miracles.
				<b>Religious advancement</b> builds on it and can set up beliefs. Both are on the
				<button type="button" class="link" on:click={() => pickTab('traits')}>Traits</button>
				tab.
			</li>
			<li>
				<b>Holy sites</b> are also places that heal people faster.
			</li>
		</ul>
	</section>

	<section id="fr-pool">
		<h2>The religion's pool</h2>
		<p>
			Every religion has a <b>shared pool</b> of faith, filled by all of its followers.
		</p>
		<ul>
			<li>
				<b>Followers make faith.</b> Everyone who follows a religion rolls their d4 (plus their own,
				usually tiny, fate), and whatever's left over at the end of the turn, plus their fate level,
				is the faith they produce for it.
			</li>
			<li>
				<b>Wizards choose.</b> A wizard's faith starts in their own pool, and they decide how much of
				it to send up to their religion's pool.
			</li>
			<li>
				<b>Overflow.</b> Faith a wizard makes past their cap (the cost of their next upgrade) goes to
				the religion's pool automatically.
			</li>
			<li>
				<b>More followers, more faith.</b> Spreading the religion (people who witness acts of faith become
				believers) is how the pool grows.
			</li>
		</ul>
	</section>

	<section id="fr-spend">
		<h2>Upgrades, boosts & effects</h2>
		<p>The shared pool is spent on three kinds of thing:</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Kind</th><th>Lasts</th><th>What it does</th></tr></thead>
				<tbody>
					<tr>
						<td><b>Upgrades</b></td>
						<td>Permanent</td>
						<td>
							Change the religion itself, for good. Every upgrade adds a new
							<b>tenet</b>, and some types add something more (see
							<a href="#fr-make">Making a religion</a>). Every religion starts with 3.
						</td>
					</tr>
					<tr>
						<td><b>Boosts</b></td>
						<td>Temporary</td>
						<td>An effect for a while, for the religion's followers only.</td>
					</tr>
					<tr>
						<td><b>Effects</b></td>
						<td>Cards</td>
						<td>
							Cards and spells that the religion's followers have, which can affect things in the
							world. They come from certain tenets being chosen.
						</td>
					</tr>
				</tbody>
			</table>
		</div>
		<h3>Tenets so far</h3>
		<div class="table-wrap">
			<table>
				<thead
					><tr><th>Tenet</th><th>Religion types</th><th>Spell schools</th><th>Effect</th></tr
					></thead
				>
				<tbody>
					<tr>
						<td><b>Prayer</b></td>
						<td>Any</td>
						<td><span class="open">Open</span></td>
						<td>
							Everyone who follows the religion gets a Prayer card. Playing it, you and your
							religion each gain 5 faith, so it makes faith for both.
						</td>
					</tr>
					<tr>
						<td><b>God King</b></td>
						<td>Monotheistic</td>
						<td>Holy, dark</td>
						<td>
							Designate one person as the god king. They also gain faith equal to 5% of the faith
							the religion generates. Becoming god king flips 1 of their prosperity to doom. The god
							king is also a <a href="#fr-prophets">prophet</a>, with double a normal prophet's
							sway.
						</td>
					</tr>
					<tr>
						<td><b>Predetermination</b></td>
						<td><span class="open">Open</span></td>
						<td><span class="open">Open</span></td>
						<td>
							The left-most card in a follower's hand costs less fate and time.
							<span class="open">Open</span> How big the discount is, and whether the first card you
							play each turn has to be the left-most one.
						</td>
					</tr>
					<tr>
						<td><b>Premonitions</b></td>
						<td><span class="open">Open</span></td>
						<td><span class="open">Open</span></td>
						<td>
							After a full night's rest, a follower gets an ethereal copy of the explore card.
							<span class="open">Open</span> What ethereal means exactly (probably: gone at the end of
							the turn if you don't play it).
						</td>
					</tr>
					<tr>
						<td><b>Holy site</b></td>
						<td>Any</td>
						<td><span class="open">Open</span></td>
						<td>
							Buffs a place: it produces faith, spreads the religion, gains another square, and so
							on. A crossover with the "everything is religious" kind of religion.
							<span class="open">Open</span> Which buffs, and how many places.
						</td>
					</tr>
				</tbody>
			</table>
		</div>
		<h3>One religion per tenet</h3>
		<p>
			Like in Civ, a tenet can only belong to <b>one religion at a time</b>. This also acts as a
			natural cap on how many religions can exist.
		</p>
		<ul>
			<li>
				<b>Claiming a taken tenet.</b> A religion that wants a tenet another religion already has must
				either get that religion to swap off it, or eradicate that religion.
			</li>
			<li>
				<b>Forcing a swap.</b> Followers can wage this by ticking up a meter, the same way as any other
				goal, until the other religion has to swap the tenet.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> Whether there's an easier way to take a tenet, and what happens
			when the tenet is locked in (or is the other religion's core tenet).
		</p>
		<h3>Who gets which tenets</h3>
		<p>
			To keep religions balanced, a follower only gets the religion's <b
				>first (fate level + 2) tenets</b
			>, in the order the religion gained them. A level-0 follower gets only the first 2; a level-4
			follower gets the first 6.
		</p>
		<p class="aside">
			<span class="open">Open</span> The actual upgrades, boosts and effects, and what they cost.
		</p>
		<p>
			<b>Big effects need a high fate level.</b> A follower can only store faith up to the cost of
			their next upgrade (see <a href="#fr-upgrade">the cap</a>), so an effect that costs more than
			that is out of reach until their fate level rises.
		</p>
	</section>

	<section id="fr-make">
		<h2>Making a religion</h2>
		<ul>
			<li>
				<b>Founding.</b> Once they reach <b>fate level 4</b>, anyone can found their own religion
				for <b>50 faith</b>.
			</li>
			<li>
				<b>Pick 3 tenets.</b> Every religion starts with 3 tenets, which you choose as you found it.
				Some tenets give followers effect cards, like Prayer.
				<span class="open">Open</span> The full list of tenets.
			</li>
			<li>
				<b>Pick a core tenet.</b> One of the three becomes the religion's core tenet, and can never be
				changed.
			</li>
			<li>
				<b>Pick a type.</b> The type decides how the religion's upgrades work (see below).
			</li>
			<li>
				<b>Adopting first costs you.</b> If you adopted someone else's religion before founding your
				own, founding costs more. <span class="open">Open</span> How much more.
			</li>
			<li>
				<b>Religions outlive the run.</b> A religion you found stays in the world for good, as long as
				someone still follows it. In future runs you can choose to follow it, and it creates specialized
				versions of itself.
			</li>
			<li>
				<span class="open">Open</span> The notes also had choosing your deity's nature (destructive,
				maybe fireballs) and beliefs like tithing. Beliefs could be tenets; where the deity's nature
				fits is undecided.
			</li>
		</ul>
		<h3>Religion types</h3>
		<p>Every upgrade adds a new tenet, whatever the type. On top of that:</p>
		<div class="table-wrap">
			<table>
				<thead><tr><th>Type</th><th>Available</th><th>Each upgrade also</th></tr></thead>
				<tbody>
					<tr>
						<td><b>Monotheistic</b></td>
						<td>From the start</td>
						<td>Nothing more: the tenets are the religion. Works more like Civ 6's religions.</td>
					</tr>
					<tr>
						<td><b>Polytheistic</b></td>
						<td>From the start</td>
						<td>
							Adds a new god. Each god gives a small bonus, and the bonuses shift with each god's
							popularity.
						</td>
					</tr>
					<tr>
						<td><b>Pantheism</b></td>
						<td>From the start</td>
						<td>
							Designates something new in the world as religious: a specific, named thing (a proper
							noun), not a kind of thing.
						</td>
					</tr>
					<tr>
						<td><b>Henotheism</b></td>
						<td>Expansion</td>
						<td><span class="open">Open</span></td>
					</tr>
					<tr>
						<td><b>Animism</b></td>
						<td>Expansion</td>
						<td><span class="open">Open</span></td>
					</tr>
					<tr>
						<td><b>Deism</b></td>
						<td>Expansion</td>
						<td><span class="open">Open</span></td>
					</tr>
				</tbody>
			</table>
		</div>
		<ul>
			<li>
				<b>Special characters.</b> Polytheistic and monotheistic religions can both produce prophets
				or demigods. The founder is always a prophet (see
				<a href="#fr-evolve">How religions evolve</a>).
			</li>
			<li>
				<b>Spell schools.</b> Each tenet is aligned with spell schools, and together they set the
				religion's affiliations (see <a href="#fr-align">Alignment</a>).
			</li>
			<li>
				<b>Not everyone welcomes you.</b> People can embrace your religion or be wary of it. Evil-leaning
				people may be wary, and hunts can happen.
			</li>
			<li>
				The final ascension level could lock in the religions, along with the map and the wizards.
			</li>
		</ul>
	</section>

	<section id="fr-evolve">
		<h2>How religions evolve</h2>
		<p>
			Once a religion is founded and starts getting followers, it grows through what its followers
			put their faith towards.
		</p>
		<h3>Everyone picks a goal</h3>
		<p>
			Every follower designates what the faith they give the religion goes towards. There are four
			kinds of goal:
		</p>
		<ul>
			<li>
				<b>Upgrade the religion.</b> Always adds another tenet, plus whatever the type adds (a god for
				polytheistic, a holy thing for pantheism).
			</li>
			<li>
				<b>Lock in a tenet.</b> For every 2 tenets the religion gains after it's founded, followers can
				lock in one more tenet, so it can never be changed (like the core tenet). They do it by filling
				that tenet's lock-in meter, the same way as any other goal.
			</li>
			<li>
				<b>Modify an existing tenet.</b> Change one the religion already has.
			</li>
			<li>
				<b>Enact a specific boost.</b> A temporary effect for the religion's followers.
			</li>
		</ul>
		<h3>Completing a goal</h3>
		<ul>
			<li>
				<b>Every goal has a cost.</b> Faith designated to it builds up until it reaches that cost.
			</li>
			<li>
				<b>Then it happens.</b> Once a goal has met its cost, all of the faith put towards it is spent
				and the goal is completed.
			</li>
		</ul>
		<p class="aside">
			<span class="open">Open</span> The cost of each goal. Whether faith past the cost carries over
			to another goal or is spent with it. What happens to overflow faith that a follower hasn't designated.
		</p>
		<h3 id="fr-prophets">Prophets</h3>
		<ul>
			<li>
				<b>Who's a prophet.</b> Whoever founds a religion is automatically its prophet. Any member of
				a high enough level gets the same ability, and so does a god king.
			</li>
			<li>
				<b>Transferring faith.</b> A prophet can move faith from one goal to another. If someone is working
				to change a tenet (or a god, and so on) and a prophet doesn't want it, they can move that faith
				to something they do want, like upgrading the religion.
			</li>
			<li>
				<b>How much.</b> Each turn, a prophet can move faith equal to their fate level, scaled down as
				the religion grows:
			</li>
		</ul>
		<p><b>Faith moved per turn = fate level × 0.9<sup>(x − 3)</sup></b></p>
		<p>
			x is the number of tenets the religion has. A new religion has 3, so prophets start at full
			strength, and every upgrade weakens them. A young religion is steered by its prophets; an
			established one by its followers. A god king's transfer is doubled.
		</p>
		<div class="table-wrap">
			<table>
				<thead
					><tr><th>Tenets</th><th>3</th><th>4</th><th>5</th><th>6</th><th>8</th><th>10</th></tr
					></thead
				>
				<tbody>
					<tr>
						<td><b>Strength</b></td><td>100%</td><td>90%</td><td>81%</td><td>73%</td><td>59%</td><td
							>48%</td
						>
					</tr>
				</tbody>
			</table>
		</div>
		<p class="aside">
			Example: a fate level 5 prophet in a religion with 8 tenets moves about 3 faith a turn (5 ×
			0.59). <span class="open">Open</span> What level a member needs to become a prophet, and how fractions
			round.
		</p>
		<h3 id="fr-align">Alignment</h3>
		<ul>
			<li>
				<b>Every tenet has spell schools</b> it's aligned with. God King, for example, is aligned with
				holy and dark.
			</li>
			<li>
				<b>Mostly holy or dark.</b> Those are the most religious of the spell schools, so most tenets
				lean one way or the other (or both). Other schools turn up in some tenets, more often for certain
				religion types: pantheism has more nature-aligned tenets, for example.
			</li>
			<li>
				<b>Followers like what fits.</b> They tend to put faith towards tenets aligned with the religion's
				existing tenets, and oppose tenets with the opposite alignment.
			</li>
		</ul>
		<p class="aside">
			Spell schools stand in for the trait-style alignments from earlier notes, for now.
			<span class="open">Open</span> Which schools count as opposites, and each tenet's schools.
		</p>
		<h3>Other changes</h3>
		<ul>
			<li>
				Religions can also be spawned by events and change over time. In a polytheistic religion,
				new gods and demigods can be added, including wizards and characters you've met.
			</li>
		</ul>
	</section>
</article>

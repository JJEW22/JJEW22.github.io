<!-- src/lib/wizards/wealthless/UnitsTab.svelte -->
<!-- The "Units" tab of /WealthlessWizards. -->
<script lang="ts">
	/** Switches the page to another tab, for cross-links. */
	export let pickTab: (tab: string) => void;
</script>

<article class="rules">
	<p class="intro">
		Units are everyone in your party who isn't one of your wizards: workers, soldiers, traders,
		librarians. You are the wizards, not the leader of an army that happens to have wizards in it,
		and units are the people who join you along the way.
	</p>

	<nav class="toc" aria-label="Units contents">
		<a href="#un-what">What units are</a>
		<a href="#un-getting">Getting units</a>
		<a href="#un-orders">Orders</a>
		<a href="#un-traits">Traits & learning</a>
		<a href="#un-fate">Fate</a>
		<a href="#un-loyalty">Loyalty</a>
	</nav>

	<section id="un-what">
		<h2>What units are</h2>
		<p>
			Units are lesser wizards that you don't fully control. They have the same stats as a wizard,
			usually lower, and the same four bars, plus a <b>loyalty</b> bar. They work tiles, build and upgrade,
			and carry weapons. Each costs food, and silver too if they're hired or need supplying. Horses can
			work too, like at a farm.
		</p>
		<ul>
			<li>
				<b>Fighting comes down to stats, traits and gear.</b> There's no separate combat training: some
				units just aren't much use in a fight because of their stats or traits, or because they don't
				have a weapon (or a good one).
			</li>
			<li>
				<b>Corps.</b> Units, like wizards, can stack into a corps. That's part of combat for
				everyone, so it's in the
				<button type="button" class="link" on:click={() => pickTab('rules')}>rules draft</button>.
			</li>
			<li>
				<b>Inhuman units</b> like a dragon, a dog or a bird (which can fly out and scout) can't learn
				traits, but start stronger or with unique abilities.
			</li>
		</ul>
	</section>

	<section id="un-getting">
		<h2>Getting units</h2>
		<p>
			Buy them (once), hire them (ongoing pay), lure them (they move to one of your outposts) or
			find them (some events give you one).
		</p>
	</section>

	<section id="un-orders">
		<h2>Orders</h2>
		<ul>
			<li>
				<b>Units act on orders</b>, like in Old World. An order costs the wizard who gives it
				actions (time), more the further away the unit is and the less it likes you. Specially
				trained units don't need orders for what they're trained in.
			</li>
			<li>
				<b>No orders, no cards.</b> A unit that hasn't been ordered only uses its non-card abilities.
				Playing cards from its hand needs an order.
			</li>
			<li>
				<b>Communication.</b> Phones and other items let you see distant outposts and need fewer orders.
				The free communication range grows over time.
			</li>
			<li>
				<b>Leaders.</b> A unit can be promoted to commander or general, so it can give a few orders to
				its own group.
			</li>
		</ul>
		<p>Orders and gold are what stop you from building a massive army.</p>
	</section>

	<section id="un-traits">
		<h2>Traits & learning</h2>
		<ul>
			<li>
				<b>Specialties are traits.</b> There's no separate specialty system: units start with some traits
				and learn more, and the old specialties are those traits. A unit's first farming trait makes
				it a farmer, and upgrades are rarer traits further along.
			</li>
			<li>
				<b>Basic traits are training.</b> Anyone can do what a basic trait (the first trait in a line)
				covers, but they aren't very effective at it until they have it, like being trained in a skill
				in D&D.
			</li>
			<li>
				<b>Every unit starts trained in at least 1</b> basic trait (wizards start with 3). Very
				rarely a unit starts with more: a further specialty (an upgrade in its line) or a second
				basic trait.
				<span class="open">Open</span> How rare each is.
			</li>
			<li>
				<b>Learning traits.</b> Units learn by doing the work (farming leads to the farming trait, using
				a bow to the archer trait). It's faster at a school, slower from sharing a tile with someone
				who has the trait, or you can pay someone you meet to teach it.
			</li>
			<li>
				<b>Knowledge bias.</b> Every unit has a bias from 0 to 100 for each trait line, and learns it
				at a bonus of (bias − 50). Some events nudge a bias, like finding a location of legend.
			</li>
		</ul>
		<div class="options">
			<h4>Option: how learning works</h4>
			<ul>
				<li>
					<b>A meter per trait line.</b> Every character has a progress meter for each trait line. Filling
					it gains the next trait in that line.
				</li>
				<li>
					<b>Everything adds points:</b> doing the work, studying at a school, sharing a tile with someone
					who has the trait, and lessons. Points are multiplied by intelligence and the knowledge bias
					bonus.
				</li>
				<li>
					<b>Teachers add points equal to their own level in that line.</b> That's what "how much it
					knows of the subject" means, so any unit can teach what it knows.
				</li>
				<li>
					<b>The teacher trait becomes a multiplier</b> on teaching rather than a requirement for it
					(its upgrades still widen the school's reach and class size).
				</li>
			</ul>
		</div>
		<p>
			Units' traits, the starting ones and their upgrades, are listed on the
			<button type="button" class="link" on:click={() => pickTab('traits')}>Traits</button> tab.
		</p>
	</section>

	<section id="un-fate">
		<h2>Fate</h2>
		<ul>
			<li>
				<b>Their own roll.</b> Every unit rolls a d4 at the start of the turn, plus its own (usually
				very low) prosperity minus doom. Only that unit can use it.
			</li>
			<li>
				<b>Fate from your wizards.</b> Your wizards can also hand a unit fate from their shared pool
				when they give it an order, as part of the same action, so it can take actions that need fate.
			</li>
		</ul>
		<p>
			How prosperity and doom work is on the
			<button type="button" class="link" on:click={() => pickTab('fate')}>Fate & religion</button>
			tab.
		</p>
	</section>

	<section id="un-loyalty">
		<h2>Loyalty</h2>
		<p>
			On top of the four bars, units have a <b>loyalty</b> bar, which decides how much an outpost sends
			you.
		</p>
	</section>
</article>

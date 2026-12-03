<!-- src/lib/wizards/wealthless/OverviewTab.svelte -->
<!-- The "Overview" tab of /WealthlessWizards. -->
<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<article>
	<section>
		<h2>The pitch</h2>
		<p>
			A party of wizards sails from the old world to a vast new one, funded by a king, to find the
			City of Gold. It's part Civilization, part dungeon run (like Slay the Spire), part Oregon
			Trail. A run takes 3–5 hours, longer than most roguelikes and shorter than a game of Civ, and
			depends on how you play.
		</p>
		<p>
			The goal is to make you feel like you're exploring a vast new world that really exists, and,
			slowly, like the villain.
		</p>
	</section>

	<section>
		<h2>What it's about</h2>
		<p class="lore">
			The core of this game is human greed, and even a world of endless fortune couldn't change
			that.
		</p>
		<p>
			Like John Company does with colonialism, the game takes you through it. It looks like a
			roguelike, but it's a roguelite that's really a story. Every run changes the world, and the
			runs march it towards where we're headed, whether or not magic exists: wars between countries,
			wasteland spreading, nobody left surviving. It's meant to end in a ball of flames.
		</p>
		<p>
			When a run ends, it shows you what it cost: how many people and animals you killed, and how
			much became ruin.
		</p>
	</section>

	<section>
		<h2>The trilogy</h2>
		<div class="cards-2">
			<div class="card current-card">
				<p class="chapter-num">Before</p>
				<h3>Wealthless Wizards</h3>
				<p>Who we hurt along the way. You should feel like the villain.</p>
			</div>
			<div class="card">
				<p class="chapter-num">Main</p>
				<h3><a href={resolve('/WealthyWizards')}>Wealthy Wizards</a></h3>
				<p>How we take until there is no more: the board game, set in the City of Gold.</p>
			</div>
			<div class="card">
				<p class="chapter-num">After</p>
				<h3>The third game</h3>
				<p>The culmination in a leftover land, and understanding who is left.</p>
			</div>
		</div>
		<p>
			The City of Gold makes anyone who enters forget most of their past. That's why the wizards
			start the board game with almost nothing, and why the rest of the world never learns about the
			city: nobody comes back.
		</p>
	</section>

	<section>
		<h2>Design principles</h2>
		<ul>
			<li>
				<b>Exploration first.</b> Everything should serve the feeling of exploring. Design by subtraction
				once it's built, to keep it that way.
			</li>
			<li>
				<b>Everything is real.</b> What if every story, fable and myth ever told were true? Every legend
				is out there to be found. It drives the point home: it doesn't matter how much there is, we will
				always take more.
			</li>
			<li>
				<b>Systemic.</b> The world should feel like it exists without you, and you should build your
				own story through synergies and, more importantly, interactions (like the Nemesis system).
			</li>
			<li>
				<b>Consequences, not a bar.</b> Make stealing an action you choose, so it feels immoral. Small
				choices should compound: arrive slowly when a town asks for help, and it's harder, or too late,
				to save them.
			</li>
			<li>
				<b>Reward, don't restrict.</b> Reward the behavior you want, like taking risks and exploring,
				with legendary rewards and epithets, rather than blocking what you don't.
			</li>
			<li>
				<b>Easy to start, hard to master.</b> Fun at a new player's level, with a ridiculous ceiling.
				Basic resources stay simple, so everything else can be judged by how it helps you survive and
				explore.
			</li>
			<li>
				<b>The first 15 minutes</b> should be fun and foreshadow the rest. The player should always feel
				above average, with something to work towards.
			</li>
			<li>
				<b>Sid Meier's decisions:</b> every choice has trade-offs, depends on your situation, comes down
				to personal preference, and gives you more information the longer it lasts. Research in the children's
				section: build on what everyone knows, not obscure facts.
			</li>
			<li>
				<b>No save-scumming needed.</b> Mistakes should be small, unpredictable and recoverable. Don't
				reward only perfect play or punish every error. Undo buttons are still important.
			</li>
			<li>
				<b>Every update:</b> something fixed, something balanced, something new. You only hear about
				the fix and the balance once you've discovered them.
			</li>
		</ul>
	</section>
</article>

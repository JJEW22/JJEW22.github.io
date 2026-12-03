<!-- src/routes/krillion/+page.svelte -->
<!--
	Krillion, rescored. Paste your end screen from krillion.io (or type your seven
	answers) and get a score based on how many players actually gave each answer.

	Prerendered like every page here, so everything arrives from /krillion/api/*
	in the browser. The paste is read here for the preview and read again on the
	server, which is what actually scores it.
-->
<script lang="ts">
	import { resolve } from '$app/paths';
	import '../../app.css';
	import { onMount } from 'svelte';
	import {
		DEEP_CUT_MIN,
		DIAMOND_MIN,
		MIN_DIVES_FOR_AVERAGE,
		ANSWER_BOARD_LIMIT,
		PLANKTON_MAX,
		STAR_MIN,
		openDiveDate,
		SUBMIT_DEADLINE_TEXT,
		formatPercentile,
		parsePaste,
		rescoreShareText,
		worstCutoff,
		TOP_MAX,
		TOP_MIN,
		type PastedRound
	} from '$lib/krillion';

	interface Day {
		date: string;
		today: string;
		dayNumber: number;
		scored: boolean;
		countsAsOf: string | null;
		prompts: { id: string; text: string }[];
		nextFetch: string;
		answers?: Record<string, string[]>;
	}
	interface ScoredRound {
		round: number;
		prompt: string;
		submitted: string | null;
		match: string | null;
		miss: boolean;
		gamePoints: number | null;
		points: number;
		count: number | null;
		rarity?: number | null;
		unknown?: boolean; // not on the day's list
		acceptedWord?: boolean; // a word an admin accepted after review
		originalPoints?: number; // the answer's own points (`points` may be an override's)
		override?: {
			word: string;
			status: 'pending' | 'accepted' | 'rejected' | null;
			points: number | null;
			listedAs: string | null;
		} | null;
	}
	interface Result {
		dayNumber: number;
		date: string;
		status: 'scored' | 'waiting';
		rounds: ScoredRound[];
		gameScore: number | null;
		updatedScore: number | null;
		countsAsOf: string | null;
		notify: boolean;
		// Only on a fresh submission; a dive restored from your account has neither.
		id?: number;
		guestName?: string | null;
	}

	let day: Day | null = null;
	let dayFailed = false;
	let me: string | null = null;
	interface MyDive {
		date: string;
		day_number: number;
		game_score: number | null;
		updated_score: number | null;
		notify: boolean;
		scored: ScoredRound[] | null;
		rounds: PastedRound[];
	}
	let myDives: MyDive[] = [];
	// True when the result card shows a dive saved earlier rather than one just submitted.
	let restored = false;
	// The answer form collapses to a one-line bar once today's dive is in; "Edit
	// answers" opens it again, still filled in.
	let formOpen = true;

	// One flow: paste the end screen (optional), then review the seven answers.
	// The paste fills in whatever rounds it covers; the rest are typed. Editing
	// the paste refills the rows; editing a row never touches the paste.
	interface Row {
		answer: string;
		original: string; // what the paste said, to tell an edit from a pasted answer
		typed: string | null; // a miss's typed text, from the paste
		gamePoints: number | null;
		othersChose: number | null;
		prompt: string;
		found: boolean;
		// An override: another word, not on the day's list, sent for review. The
		// answer above keeps scoring until an admin accepts it.
		overrideOn: boolean;
		override: string;
		flagged: boolean; // the server said the override word isn't on the list
	}
	const blankRow = (): Row => ({
		answer: '',
		original: '',
		typed: null,
		gamePoints: null,
		othersChose: null,
		prompt: '',
		found: false,
		overrideOn: false,
		override: '',
		flagged: false
	});
	let paste = '';
	let rows: Row[] = [0, 1, 2, 3, 4, 5, 6].map(blankRow);
	let pasted: {
		dayNumber: number | null;
		score: number | null;
		betterThan: number | null;
		found: number;
	} | null = null;
	let notify = false;
	let email = '';
	// Not signed in: the name for the day's leaderboard. Blank gets a random tag.
	let guestName = '';
	const GUEST_NAME_MAX = 40;

	// The dives this browser submitted as a guest, so the board can mark them as
	// yours. Only a highlight: losing it (another browser, cleared storage) just
	// means your row isn't marked.
	const GUEST_DIVES_KEY = 'krillion.guestDives';
	function guestDives(): number[] {
		try {
			const ids = JSON.parse(localStorage.getItem(GUEST_DIVES_KEY) ?? '[]');
			return Array.isArray(ids) ? ids.filter((x) => Number.isInteger(x)) : [];
		} catch {
			return [];
		}
	}
	function rememberGuestDive(id: number) {
		try {
			const ids = [id, ...guestDives().filter((x) => x !== id)].slice(0, 30);
			localStorage.setItem(GUEST_DIVES_KEY, JSON.stringify(ids));
		} catch {
			/* no storage: the row just won't be marked */
		}
	}
	let busy = false;
	let error = '';
	let result: Result | null = null;

	// The rescored share block, once the dive has counts.
	// Rescored minus the game's score, for the totals row.
	$: adjustment =
		result?.status === 'scored' && result.updatedScore !== null && result.gameScore !== null
			? result.updatedScore - result.gameScore
			: null;
	$: shareText =
		result?.status === 'scored' && result.updatedScore !== null
			? rescoreShareText(
					result.dayNumber,
					result.gameScore,
					result.updatedScore,
					result.rounds,
					worstCutoff(boardWorst.map((r) => r.points))
				)
			: '';
	let copied = false;

	async function copyShare() {
		try {
			await navigator.clipboard.writeText(shareText);
		} catch {
			// No clipboard API (older browser or insecure context): fall back to
			// selecting a hidden textarea.
			const t = document.createElement('textarea');
			t.value = shareText;
			t.style.cssText = 'position:fixed;opacity:0';
			document.body.appendChild(t);
			t.select();
			document.execCommand('copy');
			t.remove();
		}
		copied = true;
		setTimeout(() => (copied = false), 2000);
	}

	// Leaderboard, totals only: a day's board includes guests; all time is
	// accounts only.
	interface LeaderRow {
		name: string;
		gameScore: number | null;
		updatedScore: number | null;
		dives: number;
		average: number | null;
		guest: boolean;
		isYou: boolean;
	}
	interface AllTimeRow {
		name: string;
		dives: number;
		average: number;
		best: number;
		averageGame: number | null;
		stars: number;
		diamonds: number;
		rarest: number;
		worst: number;
		qualified: boolean;
		isYou: boolean;
	}
	interface RareAnswerRow {
		name: string;
		guest: boolean;
		isYou: boolean;
		dayNumber: number;
		date: string;
		prompt: string;
		answer: string;
		points: number;
	}
	let boardView: 'day' | 'all' | 'rarest' | 'worst' = 'day';
	let boardDate = '';
	let boardToday = ''; // the dive still open, for highlighting its answers
	let boardDay: LeaderRow[] = [];
	let boardAll: AllTimeRow[] = [];
	let boardRarest: RareAnswerRow[] = [];
	let boardWorst: RareAnswerRow[] = [];
	// The answers boards share one table.
	$: answerRows = boardView === 'worst' ? boardWorst : boardRarest;
	let boardDays: { date: string; dayNumber: number }[] = [];
	let boardDayNumber: number | null = null;
	let isAdmin = false;

	async function loadBoard(dayNumber: number | null = boardDayNumber) {
		try {
			const mine = me ? [] : guestDives();
			const parts = [
				dayNumber ? `day=${dayNumber}` : '',
				mine.length ? `mine=${mine.join(',')}` : ''
			].filter(Boolean);
			const qs = parts.length ? `?${parts.join('&')}` : '';
			const b = await fetch(`/krillion/api/leaderboard${qs}`).then((x) => x.json());
			boardDate = b.date;
			boardToday = b.today ?? '';
			boardDay = b.day ?? [];
			boardAll = b.allTime ?? [];
			boardRarest = b.rarest ?? [];
			boardWorst = b.worst ?? [];
			boardDays = b.days ?? [];
			boardDayNumber = dayNumber;
		} catch {
			boardDay = [];
		}
	}

	onMount(async () => {
		loadBoard(null);
		fetch('/api/auth/me')
			.then((x) => x.json())
			.then((m) => {
				const roles: string[] = m.roles ?? [];
				isAdmin = roles.includes('site:admin') || roles.includes('krillion:admin');
			})
			.catch(() => (isAdmin = false));
		try {
			const r = await fetch('/krillion/api/day?answers=1');
			if (!r.ok) throw new Error(String(r.status));
			day = await r.json();
		} catch {
			dayFailed = true;
		}
		try {
			const r = await fetch('/krillion/api/mine').then((x) => x.json());
			if (r.signedIn) {
				me = r.username;
				myDives = r.dives ?? [];
				restoreToday();
			}
		} catch {
			me = null;
		}
	});

	// Signed in and already submitted today: show that dive again, with the
	// latest scores, and put its answers back in the boxes so it can be edited
	// and resubmitted (a resubmission replaces it).
	function restoreToday() {
		// The dive still open: today's, or yesterday's until 12:15am ET.
		const today = day?.date ?? openDiveDate();
		const mine = myDives.find((d) => d.date === today);
		if (!mine || result) return;
		const scoredRounds: ScoredRound[] =
			mine.scored ??
			mine.rounds.map((r) => ({
				round: r.round,
				prompt: r.prompt,
				submitted: r.answer,
				match: r.answer,
				miss: r.miss || !r.answer,
				gamePoints: r.gamePoints,
				points: 0,
				count: null
			}));
		result = {
			dayNumber: mine.day_number,
			date: mine.date,
			status: mine.scored ? 'scored' : 'waiting',
			rounds: scoredRounds,
			gameScore: mine.game_score,
			updatedScore: mine.updated_score,
			countsAsOf: day?.countsAsOf ?? null,
			notify: mine.notify
		};
		restored = true;
		formOpen = false;
		notify = mine.notify;
		rows = scoredRounds.map((r, i) => {
			const text = r.miss ? '' : (r.match ?? r.submitted ?? '');
			const override = mine.rounds[i]?.override ?? '';
			return {
				...blankRow(),
				answer: text,
				original: text,
				prompt: r.prompt ?? '',
				overrideOn: Boolean(override),
				override
			};
		});
	}

	function readPaste() {
		if (!paste.trim()) {
			pasted = null;
			return;
		}
		const d = parsePaste(paste, day?.scored ? day.prompts : []);
		rows = d.rounds.map((r) => ({
			answer: r.answer ?? '',
			original: r.answer ?? '',
			typed: r.typed,
			gamePoints: r.gamePoints,
			othersChose: r.othersChose,
			prompt: r.prompt,
			found: r.found,
			overrideOn: false,
			override: '',
			flagged: false
		}));
		pasted = { dayNumber: d.dayNumber, score: d.score, betterThan: d.betterThan, found: d.found };
	}

	function clearAll() {
		paste = '';
		pasted = null;
		rows = [0, 1, 2, 3, 4, 5, 6].map(blankRow);
	}

	$: answered = rows.filter((r) => r.answer.trim()).length;
	$: edited = rows.some((r) => r.answer.trim() !== r.original);
	$: canSubmit =
		!busy &&
		answered > 0 &&
		(!notify || Boolean(me) || /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.trim()));

	// Set when a submission was refused for answers that aren't on the day's list.
	let reviewNote = false;

	// Ticking "Override" opens a line for the other word -- a miss's typed
	// text to start with, if the paste had one.
	function toggleOverride(r: Row) {
		if (r.overrideOn && !r.override.trim() && r.typed) r.override = r.typed;
		if (!r.overrideOn) r.flagged = false;
		rows = rows;
	}

	async function submit() {
		busy = true;
		error = '';
		reviewNote = false;
		result = null;
		try {
			const body = {
				dayNumber: pasted?.dayNumber ?? null,
				// The paste's own total only describes the paste, not edits to it.
				gameScore: edited ? null : (pasted?.score ?? null),
				betterThan: pasted?.betterThan ?? null,
				rounds: rows.map((r) => {
					const same = r.answer.trim() === r.original;
					return {
						answer: r.answer.trim(),
						typed: r.answer.trim() ? null : r.typed,
						gamePoints: same ? r.gamePoints : null,
						othersChose: same ? r.othersChose : null,
						prompt: r.prompt,
						found: r.found && same,
						override: r.overrideOn ? r.override.trim() || null : null
					};
				}),
				notify,
				email: me ? null : email.trim(),
				guestName: me ? null : guestName.trim()
			};
			const r = await fetch('/krillion/api/submit', {
				method: 'POST',
				headers: { 'content-type': 'application/json' },
				body: JSON.stringify(body)
			});
			const data = await r.json().catch(() => null);
			if (Array.isArray(data?.unknownRounds) && data.unknownRounds.length) {
				// Answers that aren't on the day's list: each moves to its round's
				// override, ticked and flagged, and the answer goes back to what was
				// first submitted (the paste's, else a miss) -- so submitting again
				// keeps that score and sends the word in for review.
				const bad = new Set<number>(data.unknownRounds);
				rows = rows.map((row, i) => {
					if (!bad.has(i + 1)) return row;
					const word = row.answer.trim();
					return {
						...row,
						answer: row.original && row.original !== word ? row.original : '',
						overrideOn: true,
						override: word,
						flagged: true
					};
				});
				reviewNote = true;
				return;
			}
			if (!r.ok || !data?.ok) {
				error = data?.error || `Something went wrong (${r.status}).`;
				return;
			}
			result = data;
			restored = false;
			formOpen = false;
			if (me) {
				const m = await fetch('/krillion/api/mine').then((x) => x.json());
				myDives = m.dives ?? [];
			} else if (data.id) {
				rememberGuestDive(Number(data.id));
			}
			// Guests are on the day's board too, so it refreshes either way.
			loadBoard(boardDayNumber);
		} catch (err) {
			error = `Couldn't submit: ${err instanceof Error ? err.message : String(err)}`;
		} finally {
			busy = false;
		}
	}

	// `d` and `rs` are passed in rather than read here: the markup only re-runs a
	// call when something written in the call itself changes.
	function promptLabel(i: number, d: Day | null, rs: Row[]): string {
		if (d?.scored && d.prompts[i]) return d.prompts[i].text;
		// Before the day's counts arrive, the paste's own prompt text is the best label.
		const p = rs[i]?.prompt;
		return p ? p.charAt(0) + p.slice(1).toLowerCase() : `Round ${i + 1}`;
	}

	function time(iso: string | null): string {
		if (!iso) return '';
		return new Date(iso).toLocaleTimeString('en-US', {
			timeZone: 'America/New_York',
			hour: 'numeric',
			minute: '2-digit'
		});
	}
</script>

<svelte:head>
	<title>Krillion, rescored</title>
	<meta
		name="description"
		content="Paste your Krillion end screen and get a score based on how many players actually gave each answer."
	/>
</svelte:head>

<div class="container">
	<nav class="breadcrumb">
		<a href={resolve('/me')}>← Back to Me</a>
		<span class="nav-right">
			{#if isAdmin}<a class="pill" href={resolve('/krillion/admin')}>Admin</a>{/if}
			{#if !me}<a class="pill" href="{resolve('/account')}?redirect=/krillion">Sign in</a>{/if}
		</span>
	</nav>

	<main>
		<header class="head">
			<h1>Krillion, rescored</h1>
			<p class="intro">
				<a href="https://krillion.io" target="_blank" rel="noopener">Krillion</a> scores answers in
				six hand-picked tiers. This rescores every answer by how many players actually gave it: the
				most common answer on each prompt scores a little, the rarest scores {TOP_MIN}–{TOP_MAX} (more
				on broad prompts, where it really is one of a handful; less on narrow ones), and everything in
				between follows the counts.
			</p>
			<p class="notice">
				Your rescored total can change during the day as more people play. The dive ends at midnight
				ET; you have until {SUBMIT_DEADLINE_TEXT} to submit it, and final scores are locked in then.
			</p>
		</header>

		<section class="status">
			{#if dayFailed}
				<p class="warn">Couldn't load today's status — submitting may still work.</p>
			{:else if day}
				<p>
					<b>Dive #{day.dayNumber}</b> ({day.date}):
					{#if day.scored}
						counts in, as of {time(day.countsAsOf)} ET.
					{:else}
						counts arrive at {day.nextFetch}. Submit now and your dive is scored then.
					{/if}
				</p>
			{/if}
		</section>

		{#if !formOpen && result}
			<section class="card compact">
				<span
					>✓ Your dive #{result.dayNumber} is submitted{#if result.status === 'waiting'}
						— scored when today's counts arrive{/if}.</span
				>
				<button type="button" class="small" on:click={() => (formOpen = true)}>Edit answers</button>
			</section>
		{:else}
			<section class="card">
				<h2>Your dive</h2>
				<p class="hint">
					Paste your end screen from krillion.io — the whole page or just the part with your answers
					(on a phone, select what you can and copy). Whatever rounds it finds fill in below; type
					or fix the rest. Leave a round blank if you missed it.
				</p>
				<textarea
					bind:value={paste}
					on:input={readPaste}
					rows="5"
					placeholder="Paste your end screen here (optional)…"
				></textarea>
				{#if pasted}
					<p class="found" class:warn={pasted.found < 7}>
						{#if pasted.found === 7}
							Found all 7 rounds{pasted.dayNumber ? ` from dive #${pasted.dayNumber}` : ''}. Check
							them below, then submit.
						{:else if pasted.found === 0}
							Couldn't find any rounds in that paste — type your answers below instead.
						{:else}
							Found {pasted.found} of 7 rounds — fill in the rest below.
						{/if}
						{#if pasted.found > 0 && !pasted.dayNumber}
							<span class="sub">(No dive number in the paste, so this counts as today's dive.)</span
							>
						{/if}
					</p>
				{/if}

				<div class="rows">
					{#each rows as r, i (i)}
						<div
							class="row"
							class:from-paste={r.found && r.answer.trim() === r.original && r.answer}
							class:flagged={r.flagged}
						>
							<label class="row-label" for="k-answer-{i}"
								><b>{i + 1}.</b> {promptLabel(i, day, rows)}</label
							>
							<span class="row-input">
								<input
									id="k-answer-{i}"
									bind:value={r.answer}
									on:input={() => (r.flagged = false)}
									list="k-answers-{i}"
									autocomplete="off"
									placeholder={r.typed
										? `missed — you typed "${r.typed}"`
										: 'answer (blank = miss)'}
								/>
								<span class="row-tag">
									{#if r.found && r.answer && r.answer.trim() === r.original}
										from paste{#if r.gamePoints !== null}&nbsp;· {r.gamePoints} pts{/if}
									{:else if r.answer.trim()}
										typed
									{:else if r.found}
										miss
									{/if}
								</span>
								<label
									class="review"
									title="Submit another word for this round, for an admin to review. Your answer keeps scoring until it's accepted."
								>
									<input
										type="checkbox"
										bind:checked={r.overrideOn}
										on:change={() => toggleOverride(r)}
									/>
									<span>Override</span>
								</label>
							</span>
							{#if r.overrideOn}
								<span class="row-input override-line">
									<span class="override-arrow" aria-hidden="true">↳</span>
									<input
										id="k-override-{i}"
										aria-label="Override word for round {i + 1}"
										bind:value={r.override}
										on:input={() => (r.flagged = false)}
										autocomplete="off"
										placeholder="word to submit for review"
									/>
									<span class="row-tag override-tag"
										>for review — {r.answer.trim() ? 'your answer above' : 'a miss'} counts until it's
										accepted</span
									>
								</span>
							{/if}
						</div>
						{#if day?.answers && day.prompts[i]}
							<datalist id="k-answers-{i}">
								{#each day.answers[day.prompts[i].id] ?? [] as a (a)}<option value={a}
									></option>{/each}
							</datalist>
						{/if}
					{/each}
				</div>
				{#if paste || answered}
					<button type="button" class="link" on:click={clearAll}>Clear and start over</button>
				{/if}

				<div class="notify">
					{#if me}
						<label class="check">
							<input type="checkbox" bind:checked={notify} />
							<span>Email me my final score once the dive closes ({SUBMIT_DEADLINE_TEXT})</span>
						</label>
						<p class="sub">
							Signed in as <b>{me}</b> — your final score is saved to your account either way.
						</p>
					{:else}
						<label class="guest-name">
							<span>Your name for today's leaderboard</span>
							<input
								bind:value={guestName}
								maxlength={GUEST_NAME_MAX}
								placeholder="Optional — left blank, you get a random tag"
								autocomplete="nickname"
							/>
						</label>
						<label class="check">
							<input type="checkbox" bind:checked={notify} />
							<span>Email me my final score once the dive closes ({SUBMIT_DEADLINE_TEXT})</span>
						</label>
						{#if notify}
							<input type="email" bind:value={email} placeholder="you@example.com" class="email" />
							<p class="sub">Used for this one email, then deleted.</p>
						{/if}
						<p class="sub">
							<a href="{resolve('/account')}?redirect=/krillion">Sign in</a> to keep your scores on your
							account and count toward the all-time averages.
						</p>
					{/if}
				</div>

				<button type="button" class="primary" disabled={!canSubmit} on:click={submit}>
					{busy ? 'Scoring…' : 'Rescore my dive'}
				</button>
				{#if reviewNote}
					<p class="warn review-note">
						The words highlighted in red are not in the database. They have now been checked to be
						submitted for review, as overrides — press <b>Rescore my dive</b> again to send them in,
						or fix them. Each round keeps its original answer's score (a miss, if it was one) until an
						admin accepts the override.
					</p>
				{/if}
				{#if error}<p class="warn">{error}</p>{/if}
			</section>
		{/if}

		{#if result}
			<section class="card result">
				<h2>
					Dive #{result.dayNumber}{#if restored}<span class="saved-flag">your saved dive</span>{/if}
				</h2>
				{#if restored}
					<p class="sub">
						You already submitted today. Here it is with the latest scores — change any answer above
						and submit again to replace it.
					</p>
				{/if}
				{#if result.guestName}
					<p class="sub">You're on today's leaderboard as <b>{result.guestName}</b>.</p>
				{/if}
				{#if result.status === 'waiting'}
					<p>
						Saved. Today's counts arrive at {day?.nextFetch ?? '11:00 ET'} — come back then for your
						rescored total{#if result.notify}, or watch for the email after {SUBMIT_DEADLINE_TEXT}{/if}.
					</p>
					<table>
						<thead><tr><th>#</th><th>Your answer</th><th class="num">Game</th></tr></thead>
						<tbody>
							{#each result.rounds as r (r.round)}
								<tr class:miss={r.miss}>
									<td>{r.round}</td>
									<td
										>{r.miss ? 'miss' : r.submitted}{#if r.override}<div class="sub">
												↳ override “{r.override}” — sent for review
											</div>{/if}</td
									>
									<td class="num">{r.gamePoints ?? '—'}</td>
								</tr>
							{/each}
						</tbody>
					</table>
				{:else}
					<div class="totals">
						<div>
							<span class="n">{result.gameScore ?? '—'}</span><span class="l">game score</span>
						</div>
						<div>
							<span class="n">{result.updatedScore?.toFixed(1)}</span><span class="l">rescored</span
							>
						</div>
						{#if adjustment !== null}
							<div>
								<span class="n adj" class:up={adjustment > 0} class:down={adjustment < 0}
									>{adjustment > 0 ? '+' : ''}{adjustment.toFixed(1)}</span
								><span class="l">total adjustment</span>
							</div>
						{/if}
					</div>
					<table>
						<thead>
							<tr
								><th>#</th><th>Answer</th><th class="num">Players</th><th
									class="num"
									title="Percentile of rarity: the share of players whose answer was more common than yours"
									>Rarity</th
								><th class="num">Game</th><th class="num">Rescored</th></tr
							>
						</thead>
						<tbody>
							{#each result.rounds as r (r.round)}
								{@const overridden = r.override?.points != null}
								<tr class:miss={r.miss && !overridden}>
									<td>{r.round}</td>
									<td>
										<span class:replaced={overridden}>{r.miss ? 'miss' : r.match}</span>
										{#if !r.miss && r.submitted && r.match && r.match.toLowerCase() !== r.submitted.toLowerCase()}
											<span class="sub">(you typed “{r.submitted}”)</span>
										{/if}
										{#if r.acceptedWord}
											<span class="rv accepted" title="Accepted by an admin after review"
												>accepted word</span
											>
										{/if}
										{#if r.override}
											<div class="override-result">
												↳ override <b>{r.override.word}</b>
												{#if r.override.status === 'accepted'}
													<span class="rv accepted"
														>accepted — scores {r.override.points?.toFixed(1)}</span
													>
												{:else if r.override.status === 'rejected'}
													<span class="rv rejected">not accepted</span>
												{:else if r.override.listedAs}
													<span class="rv rejected">already in the database</span>
												{:else}
													<span
														class="rv pending"
														title="The answer above scores until an admin accepts this"
														>in review</span
													>
												{/if}
											</div>
										{/if}
										<div class="sub">{r.prompt}</div>
									</td>
									<td class="num">{overridden ? '—' : (r.count?.toLocaleString() ?? '—')}</td>
									<td
										class="num"
										title={r.rarity != null && !overridden
											? `Rarer than ${formatPercentile(r.rarity)} of players' answers`
											: undefined}
										>{r.rarity != null && !overridden ? formatPercentile(r.rarity) : '—'}</td
									>
									<td class="num">{r.gamePoints ?? '—'}</td>
									<td
										class="num"
										title={overridden
											? `Your answer scored ${(r.originalPoints ?? 0).toFixed(1)}; the accepted override replaces it`
											: undefined}><b>{r.points.toFixed(1)}</b></td
									>
								</tr>
							{/each}
						</tbody>
					</table>
					{#if shareText}
						<div class="share">
							<pre>{shareText}</pre>
							<button type="button" on:click={copyShare}
								>{copied ? 'Copied!' : 'Copy to share'}</button
							>
						</div>
					{/if}
					<p class="notice">
						Based on counts as of {time(result.countsAsOf)} ET. Your rescored total can change during
						the day; it's final once submissions close at {SUBMIT_DEADLINE_TEXT}.
					</p>
				{/if}
			</section>
		{/if}

		{#if me && myDives.length}
			<section class="card">
				<h2>Your dives</h2>
				<table>
					<thead
						><tr
							><th>Dive</th><th>Date</th><th class="num">Game</th><th class="num">Rescored</th></tr
						></thead
					>
					<tbody>
						{#each myDives as d (d.date)}
							<tr>
								<td>#{d.day_number}</td>
								<td class="sub">{d.date}</td>
								<td class="num">{d.game_score ?? '—'}</td>
								<td class="num"
									>{d.updated_score === null ? 'waiting' : d.updated_score.toFixed(1)}</td
								>
							</tr>
						{/each}
					</tbody>
				</table>
			</section>
		{/if}

		<section class="card board">
			<div class="board-head">
				<h2>Leaderboard</h2>
				<div class="tabs">
					<button
						type="button"
						class:on={boardView === 'day'}
						aria-pressed={boardView === 'day'}
						on:click={() => (boardView = 'day')}>By day</button
					>
					<button
						type="button"
						class:on={boardView === 'all'}
						aria-pressed={boardView === 'all'}
						on:click={() => (boardView = 'all')}>All time</button
					>
					<button
						type="button"
						class:on={boardView === 'rarest'}
						aria-pressed={boardView === 'rarest'}
						on:click={() => (boardView = 'rarest')}>Rarest answers</button
					>
					<button
						type="button"
						class:on={boardView === 'worst'}
						aria-pressed={boardView === 'worst'}
						on:click={() => (boardView = 'worst')}>Worst answers</button
					>
				</div>
			</div>
			<p class="hint">
				Everyone who submits, by rescored total — guests included on each day's board. All time
				ranks average rescored total for signed-in players, once they have {MIN_DIVES_FOR_AVERAGE}
				dives. Those two are totals only, so they never spoil the dive. Rarest answers lists the {ANSWER_BOARD_LIMIT}
				highest-scoring answers ever given (Deep Cut, {DEEP_CUT_MIN}+, and up); worst answers the {ANSWER_BOARD_LIMIT}
				lowest (Plankton, under {PLANKTON_MAX}; blanks and misses don't count). Answers from today's
				dive are highlighted. A worst answer gets a 👢 in its share text. {#if !me}<a
						href="{resolve('/account')}?redirect=/krillion">Sign in</a
					> to count toward the averages.{/if}
			</p>

			{#if boardView === 'day'}
				<label class="day-pick">
					<span>Dive</span>
					<select
						value={boardDayNumber ?? ''}
						on:change={(e) => loadBoard(Number(e.currentTarget.value) || null)}
					>
						<option value="">Today</option>
						{#each boardDays as d (d.date)}
							<option value={d.dayNumber}>#{d.dayNumber} ({d.date})</option>
						{/each}
					</select>
				</label>
				{#if boardDay.length}
					<table>
						<thead>
							<tr
								><th>#</th><th>Name</th><th class="num">Game</th><th class="num">Rescored</th><th
									class="num"
									title="All-time average rescored total, once a player has {MIN_DIVES_FOR_AVERAGE} dives"
									>Avg</th
								></tr
							>
						</thead>
						<tbody>
							{#each boardDay as r, i (r.name + i)}
								<tr class:you={r.isYou}>
									<td>{r.updatedScore === null ? '—' : i + 1}</td>
									<td
										>{r.name}{#if r.guest}<span class="guest-flag">guest</span
											>{/if}{#if r.isYou}<span class="you-flag">you</span>{/if}</td
									>
									<td class="num">{r.gameScore ?? '—'}</td>
									<td class="num"
										><b>{r.updatedScore === null ? 'waiting' : r.updatedScore.toFixed(1)}</b></td
									>
									<td class="num sub"
										>{r.guest
											? '—'
											: r.dives >= MIN_DIVES_FOR_AVERAGE && r.average !== null
												? r.average.toFixed(1)
												: `${r.dives}/${MIN_DIVES_FOR_AVERAGE}`}</td
									>
								</tr>
							{/each}
						</tbody>
					</table>
				{:else}
					<p class="sub">
						Nobody has submitted {boardDate ? `for ${boardDate}` : ''} yet.
					</p>
				{/if}
			{:else if boardView === 'rarest' || boardView === 'worst'}
				{#if answerRows.length}
					<table>
						<thead>
							<tr
								><th>#</th><th>Answer</th><th>Prompt</th><th>Dive</th><th>Name</th><th class="num"
									>Score</th
								></tr
							>
						</thead>
						<tbody>
							{#each answerRows as r, i (i)}
								<tr class:you={r.isYou} class:fresh={r.date === boardToday}>
									<td>{i + 1}</td>
									<td><b>{r.answer}</b></td>
									<td class="sub">{r.prompt}</td>
									<td title={r.date}>#{r.dayNumber}</td>
									<td
										>{r.name}{#if r.guest}<span class="guest-flag">guest</span
											>{/if}{#if r.isYou}<span class="you-flag">you</span
											>{/if}{#if r.date === boardToday}<span class="today-flag">today</span
											>{/if}</td
									>
									<td class="num"><b>{r.points.toFixed(1)}</b></td>
								</tr>
							{/each}
						</tbody>
					</table>
				{:else}
					<p class="sub">
						{boardView === 'worst' ? 'No Plankton answers yet.' : 'No Deep Cuts or better yet.'}
					</p>
				{/if}
			{:else if boardAll.length}
				<table>
					<thead>
						<tr
							><th>#</th><th>Name</th><th class="num">Dives</th><th class="num">Average</th><th
								class="num">Best</th
							><th class="num">Avg game</th><th
								class="num"
								title="Rounds rescored {DIAMOND_MIN} or more, all time">💎</th
							><th class="num" title="Rounds rescored {STAR_MIN} up to {DIAMOND_MIN}, all time"
								>🌟</th
							><th
								class="num"
								title="Answers on the all-time top {ANSWER_BOARD_LIMIT} rarest answers"
								>Top {ANSWER_BOARD_LIMIT}</th
							><th class="num" title="Answers on the all-time {ANSWER_BOARD_LIMIT} worst answers"
								>👢</th
							></tr
						>
					</thead>
					<tbody>
						{#each boardAll as r, i (r.name + i)}
							{#if !r.qualified && (i === 0 || boardAll[i - 1].qualified)}
								<tr class="divider">
									<td colspan="10"
										>Still building to {MIN_DIVES_FOR_AVERAGE} dives — not ranked on average yet</td
									>
								</tr>
							{/if}
							<tr class:you={r.isYou} class:unranked={!r.qualified}>
								<td>{r.qualified ? i + 1 : '—'}</td>
								<td
									>{r.name}{#if r.isYou}<span class="you-flag">you</span>{/if}</td
								>
								<td class="num">{r.qualified ? r.dives : `${r.dives}/${MIN_DIVES_FOR_AVERAGE}`}</td>
								<td class="num"><b>{r.average.toFixed(1)}</b></td>
								<td class="num">{r.best.toFixed(1)}</td>
								<td class="num">{r.averageGame === null ? '—' : r.averageGame.toFixed(0)}</td>
								<td class="num">{r.diamonds}</td>
								<td class="num">{r.stars}</td>
								<td class="num">{r.rarest}</td>
								<td class="num">{r.worst}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			{:else}
				<p class="sub">No scored dives yet.</p>
			{/if}
		</section>

		<section class="how">
			<h2>How the rescoring works</h2>
			<ul>
				<li>
					Each answer's score comes from its <b>surprisal</b> — how unlikely it was, given how many players
					gave it. Rarer answers score more, smoothly.
				</li>
				<li>
					The most common answer on a prompt scores a small amount that's higher when no single
					answer dominates; the rarest scores between {TOP_MIN} and {TOP_MAX}, placed by how broad
					the prompt is against every prompt so far, on a log scale: {TOP_MAX} for the broadest we've
					seen, {TOP_MIN}
					for the narrowest (say, ten possible countries). Breadth is √(possible answers) ÷ the sum of
					each answer's squared share.
				</li>
				<li>
					Each prompt's curve is shaped so its average and spread sit close to Krillion's own —
					mostly Krillion's tiers re-dealt in order of how common each answer really was.
				</li>
				<li>
					Counts are taken from krillion.io twice a day, at 11:00 and 23:00 ET; your score updates
					with each. Misses score 0, as in the game.
				</li>
				<li>
					A word that isn't in the day's list can be sent as an <b>override</b> for review. Your original
					answer keeps scoring until an admin accepts it; once accepted, the word scores the prompt's
					average plus one standard deviation, for everyone who sent it that day.
				</li>
			</ul>
		</section>
	</main>
</div>

<style>
	.container {
		max-width: 900px;
		margin: 0 auto;
		padding: 2rem;
	}

	.breadcrumb {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 2rem;
	}

	.breadcrumb a {
		color: #666;
		text-decoration: none;
		font-size: 0.9rem;
	}

	.breadcrumb a:hover {
		color: #0066cc;
	}

	.pill {
		padding: 0.25rem 0.75rem;
		border: 1px solid #e5e7eb;
		border-radius: 20px;
	}

	main {
		background: white;
		border-radius: 12px;
		padding: 2.5rem;
		box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
	}

	h1 {
		font-size: 2.3rem;
		margin: 0 0 0.5rem 0;
		color: #1a1a1a;
	}

	h2 {
		font-size: 1.2rem;
		margin: 0 0 0.75rem 0;
		color: #333;
	}

	.intro {
		margin: 0 0 0.75rem 0;
		line-height: 1.65;
		color: #555;
	}

	.notice {
		margin: 0.75rem 0 0 0;
		padding: 0.6rem 0.85rem;
		background: #f0f7ff;
		border-radius: 8px;
		font-size: 0.9rem;
		color: #0b4f8a;
	}

	.status {
		margin: 1.25rem 0;
		font-size: 0.95rem;
		color: #444;
	}

	.card {
		margin-bottom: 1.5rem;
		padding: 1.25rem;
		background: #f9fafb;
		border: 1px solid #e5e7eb;
		border-radius: 10px;
	}

	.tabs {
		display: flex;
		gap: 0.4rem;
		margin-bottom: 0.75rem;
	}

	.tabs button {
		padding: 0.4rem 0.9rem;
		background: #fff;
		border: 1px solid #d5dae1;
		border-radius: 20px;
		font: inherit;
		font-size: 0.9rem;
		color: #444;
		cursor: pointer;
	}

	.tabs button.on {
		background: #0b62a4;
		border-color: #0b62a4;
		color: #fff;
	}

	.hint,
	.sub {
		font-size: 0.85rem;
		color: #777;
	}

	.hint {
		margin: 0 0 0.6rem 0;
	}

	textarea,
	input:not([type='checkbox']) {
		width: 100%;
		box-sizing: border-box;
		padding: 0.5rem 0.6rem;
		background: #fff;
		border: 1px solid #d5dae1;
		border-radius: 6px;
		font: inherit;
		font-size: 0.9rem;
	}

	textarea:focus,
	input:focus {
		outline: none;
		border-color: #0066cc;
	}

	.card.compact {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		flex-wrap: wrap;
		padding: 0.7rem 1rem;
		font-size: 0.9rem;
		color: #1e6b36;
		background: #f4fbf6;
		border-color: #cfe8d6;
	}

	button.small {
		padding: 0.3rem 0.8rem;
		background: #fff;
		border: 1px solid #d5dae1;
		border-radius: 6px;
		font: inherit;
		font-size: 0.85rem;
		color: #333;
		cursor: pointer;
	}

	button.small:hover {
		border-color: #0066cc;
		color: #0066cc;
	}

	.share {
		display: flex;
		align-items: flex-end;
		gap: 0.75rem;
		flex-wrap: wrap;
		margin-top: 1rem;
	}

	.share pre {
		margin: 0;
		padding: 0.75rem 1rem;
		background: #f6f8fa;
		border: 1px solid #e3e7ec;
		border-radius: 8px;
		font-family: inherit;
		font-size: 1rem;
		line-height: 1.5;
		white-space: pre;
	}

	.share button {
		padding: 0.45rem 1rem;
		background: #0066cc;
		border: 1px solid #0066cc;
		border-radius: 6px;
		font: inherit;
		font-size: 0.9rem;
		color: #fff;
		cursor: pointer;
	}

	.saved-flag {
		margin-left: 0.6rem;
		padding: 0.1rem 0.5rem;
		background: #eaf7ee;
		border-radius: 10px;
		font-size: 0.75rem;
		font-weight: 500;
		color: #1e6b36;
		vertical-align: middle;
	}

	.found {
		margin: 0.5rem 0 0 0;
		font-size: 0.9rem;
		color: #1e6b36;
	}

	.found.warn {
		color: #9a5b00;
	}

	.rows {
		display: flex;
		flex-direction: column;
		gap: 0.55rem;
		margin-top: 1rem;
	}

	.row {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.row-label {
		font-size: 0.85rem;
		color: #555;
	}

	.row-input {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.row-tag {
		flex: none;
		min-width: 6rem;
		font-size: 0.75rem;
		color: #888;
	}

	.row.from-paste input {
		border-color: #9fd3b0;
		background: #f4fbf6;
	}

	.override-line {
		padding-left: 0.4rem;
	}

	.override-arrow {
		flex: none;
		color: #999;
	}

	.override-line input {
		border-style: dashed;
	}

	.row-tag.override-tag {
		min-width: 0;
		max-width: 14rem;
		line-height: 1.3;
	}

	.row.flagged .override-line input {
		border: 1px solid #d64545;
		background: #fdeeee;
	}

	.row.flagged .row-label {
		color: #9a2c2c;
	}

	.override-result {
		margin-top: 0.15rem;
		font-size: 0.85rem;
		color: #555;
	}

	.replaced {
		text-decoration: line-through;
		color: #999;
	}

	.review {
		display: flex;
		flex: none;
		align-items: center;
		gap: 0.3rem;
		font-size: 0.75rem;
		color: #666;
		white-space: nowrap;
		cursor: pointer;
	}

	.row.flagged .review {
		color: #9a2c2c;
		font-weight: 600;
	}

	.review-note {
		padding: 0.6rem 0.8rem;
		background: #fdeeee;
		border-radius: 8px;
	}

	.rv {
		margin-left: 0.35rem;
		padding: 0.05rem 0.45rem;
		border-radius: 10px;
		font-size: 0.72rem;
		white-space: nowrap;
	}

	.rv.accepted {
		background: #eaf2fd;
		color: #0b4f8a;
	}

	.rv.pending {
		background: #fff6e5;
		color: #7a5200;
	}

	.rv.rejected {
		background: #f3f4f6;
		color: #777;
	}

	button.link {
		margin-top: 0.5rem;
		padding: 0;
		background: none;
		border: 0;
		font: inherit;
		font-size: 0.85rem;
		color: #0066cc;
		cursor: pointer;
	}

	.notify {
		margin: 1rem 0;
	}

	.check {
		display: flex;
		align-items: center;
		gap: 0.45rem;
		font-size: 0.9rem;
		cursor: pointer;
	}

	.email {
		margin-top: 0.5rem;
		max-width: 22rem;
	}

	.notify .sub {
		margin: 0.35rem 0 0 0;
	}

	button.primary {
		padding: 0.55rem 1.2rem;
		background: #0066cc;
		border: 1px solid #0066cc;
		border-radius: 6px;
		font: inherit;
		color: #fff;
		cursor: pointer;
	}

	button.primary:disabled {
		opacity: 0.5;
		cursor: default;
	}

	.warn {
		margin: 0.6rem 0 0 0;
		font-size: 0.9rem;
		color: #9a2c2c;
	}

	table {
		width: 100%;
		border-collapse: collapse;
		margin-top: 0.75rem;
		font-size: 0.9rem;
	}

	th,
	td {
		padding: 0.45rem 0.5rem;
		border-bottom: 1px solid #eee;
		text-align: left;
		vertical-align: top;
	}

	th {
		font-size: 0.75rem;
		text-transform: uppercase;
		letter-spacing: 0.04em;
		color: #888;
	}

	.num {
		text-align: right;
		font-variant-numeric: tabular-nums;
	}

	tr.miss td {
		color: #999;
	}

	.totals {
		display: flex;
		gap: 2.5rem;
	}

	.totals div {
		display: flex;
		flex-direction: column;
	}

	.totals .n {
		font-size: 2rem;
		font-weight: 600;
		color: #0b62a4;
		font-variant-numeric: tabular-nums;
	}

	.totals .n.adj.up {
		color: #1e6b36;
	}

	.totals .n.adj.down {
		color: #9a2c2c;
	}

	.totals .l {
		font-size: 0.85rem;
		color: #666;
	}

	.nav-right {
		display: flex;
		gap: 0.5rem;
	}

	.board-head {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		flex-wrap: wrap;
	}

	.board-head h2 {
		margin: 0;
	}

	.board .tabs {
		margin: 0;
	}

	.day-pick {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		font-size: 0.9rem;
		color: #555;
	}

	.day-pick select {
		padding: 0.3rem 0.5rem;
		border: 1px solid #d5dae1;
		border-radius: 6px;
		font: inherit;
	}

	tr.divider td {
		padding-top: 0.9rem;
		font-size: 0.8rem;
		color: #888;
		border-bottom: 1px solid #eee;
	}

	tr.unranked td {
		color: #777;
	}

	tr.you td {
		background: #f0f7ff;
	}

	tr.fresh td {
		background: #fff6d6;
	}

	.today-flag {
		margin-left: 0.4rem;
		padding: 0.05rem 0.4rem;
		background: #b7791f;
		border-radius: 10px;
		font-size: 0.7rem;
		color: #fff;
	}

	.guest-name {
		display: flex;
		flex-direction: column;
		gap: 0.3rem;
		max-width: 22rem;
		margin-bottom: 0.75rem;
		font-size: 0.9rem;
	}

	.guest-flag {
		margin-left: 0.4rem;
		padding: 0.05rem 0.4rem;
		background: #eef0f3;
		border-radius: 10px;
		font-size: 0.7rem;
		color: #52514e;
	}

	.you-flag {
		margin-left: 0.4rem;
		padding: 0.05rem 0.4rem;
		background: #0b62a4;
		border-radius: 10px;
		font-size: 0.7rem;
		color: #fff;
	}

	.how ul {
		margin: 0;
		padding-left: 1.2rem;
		line-height: 1.6;
		color: #555;
	}

	@media (max-width: 768px) {
		.container {
			padding: 1rem;
		}

		main {
			padding: 1.5rem;
		}

		h1 {
			font-size: 1.8rem;
		}

		table {
			display: block;
			overflow-x: auto;
		}

		.row-input {
			flex-wrap: wrap;
		}

		.row-input input:not([type='checkbox']) {
			flex: 1 1 100%;
		}
	}
</style>

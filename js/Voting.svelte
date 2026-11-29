<script lang="ts">
import { confetti } from '@neoconfetti/svelte';
import { onMount } from 'svelte';

import Card from './Card.svelte';
import Debug from './Debug.svelte';
import Fireworks from './Fireworks.svelte';
import History from './History.svelte';
import Participant from './Participant.svelte';
import Settings from './Settings.svelte';
import { castVote, connect, room, update } from './stores.svelte';
import Summary from './Summary.svelte';
import { jsonScriptContents, changeFavicon, isSnowSeason, pseudoRandomGenerator } from './utils';

let debugOn = $state(false);
onMount(() => {
    connect(jsonScriptContents('websocket_url')!);
    debugOn = !!new URLSearchParams(window.location.search).get('debug');
});
$effect.pre(() => {
    changeFavicon(room.icon);
});

let random: () => number = $derived(pseudoRandomGenerator(room.revealCount, -3, 3));
let innerWidth: number | undefined = $state();

// Radius of the table in pixels, depending on the window width, with a maximum
let radius = $state(500);
$effect.pre(() => {
    if (innerWidth) {
        radius = Math.min(1000, innerWidth) / 2.2;
    }
});
</script>

<svelte:window bind:innerWidth />
{#if room.error}
    <div class="fixed-top">
        <div class="alert alert-danger" role="alert">{room.error}</div>
    </div>
{/if}

{#if room.showConfetti && isSnowSeason()}
    <Fireworks />
{/if}

<div class="participants mt-5" style="--radius: {radius}px">
    {#each room.participants as user, i (user.id)}
        <Participant
            isRevealed={room.isRevealed}
            drinkServed={room.drinkServed}
            {user}
            {i}
            count={room.participants.length}
            radius={radius * 0.9}
            rotation={random()} />
    {/each}
    {#if room.isRevealed}
        <div class="controls">
            {#if room.showConfetti && !isSnowSeason()}
                <div use:confetti></div>
            {/if}
            <Summary
                votes={room.votes}
                stats={room.votingStats}
                {random}
                style="color: white;"
                class="p-2 mb-2 text-center rounded" />
        </div>
    {/if}
</div>
<div class="container text-center">
    <div class="row">
        <div class="col">
            {#if room.user.is_spectator}
                You joined as spectator.<br />
                I want to
                <button
                    onclick={() => update('settings', { is_spectator: false })}
                    class="btn btn-outline-secondary btn-sm">
                    become a voter
                </button>
            {:else}
                <div class="d-flex justify-content-center">
                    {#each room.choices as choice (choice)}
                        <button
                            onclick={castVote(choice)}
                            disabled={room.isRevealed}
                            class="vote-button p-0"
                            class:selected={choice == room.user.vote}>
                            <Card background="#fff">{choice}</Card>
                        </button>
                    {/each}
                </div>
            {/if}
        </div>
    </div>
    <div class="row">
        <Settings />
    </div>
</div>

{#if debugOn}
    <Debug />
{/if}

<div class="my-5">&nbsp;</div>

<div class="fixed-bottom bg-body border-top">
    <History />
</div>

<style>
.participants {
    /* A half circle centered at (50%, var(--radius)), with a little extra height for the rounded bottom corners */
    width: calc(var(--radius) * 2);
    height: calc(var(--radius) + 10px);
    border-radius: var(--radius) var(--radius) 10px 10px;
    background: radial-gradient(
        circle var(--radius) at 50% var(--radius),
        #3e803f 0%,
        #093d15 80%,
        #743f11 80.5%,
        #f0a25c 140%
    );
    position: relative;
    margin: 4vh auto;
}
.controls {
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
}
.vote-button {
    width: 40px;
    border: 0px !important;
    margin: 0 2px !important;
}
button.selected {
    font-weight: bold;
    margin: -8px 2px 8px 2px !important;
    transition:
        margin 100ms ease-in-out 100ms,
        font-weight 100ms ease-out 100ms;
}
</style>

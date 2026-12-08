
<script setup>
defineProps(['coin']);
</script>

<template>
    <div class="card">
        <div class="card-content">
            <p class="title is-4">{{ coin.coin }}</p>
            <p>Direction: {{ coin.direction }}</p>
            <p>Count: {{ coin.count }}</p>
            <p>Unusual: {{ coin.unusual }}</p>
            <p>Cold Start: {{ coin.coldStart }}</p>
            <p>Low Coverage: {{ coin.lowCoverage }}</p>
            <p>Blurred: {{ coin.blurred }}</p>
        </div>
    </div>
</template>


<script setup>
defineProps(['data']);
</script>

<template>
    <div class="columns is-multiline" v-if="data.perp_liquidations">

        <div class="column is-3">
            <div class="box">
                <p class="heading">Total Liquidations</p>
                <p class="jah">
                       ${{ (Number(data.perp_liquidations.total_usd) / 1000000).toFixed(2) }}M</p>
                <p>{{ data.perp_liquidations.count }} liquidations</p>
            </div>
        </div>

        <div class="column is-3">
            <div class="box">
                <p class="heading">Long Liquidations</p>
                <p class="title has-text-danger">
                    ${{ (data.perp_liquidations.long_usd / 1000000).toFixed(2) }}M
                </p>
                <p>{{ data.perp_liquidations.long_share_pct }}%</p>
            </div>
        </div>

        <div class="column is-3">
            <div class="box">
                <p class="heading">Short Liquidations</p>
                <p class="title has-text-success">
                    ${{ (data.perp_liquidations.short_usd / 1000000).toFixed(2) }}M
                </p>
                <p>{{ data.perp_liquidations.short_count }} liquidations</p>
            </div>
        </div>

        <div class="column is-3">
            <div class="box">
                <p class="heading">Biggest Liquidation</p>
                <p class="title">
                    ${{ (data.perp_liquidations.biggest.usd / 1000000).toFixed(2) }}M
                </p>
                <p>{{ data.perp_liquidations.biggest.base }}</p>
                <p>{{ data.perp_liquidations.biggest.side }}</p>
                <p>{{ data.perp_liquidations.biggest.venue }}</p>
            </div>
        </div>

        <div class="column is-12">
            <div class="box">
                <p class="title is-5">Top Coins</p>

                <table class="table is-fullwidth">
                    <thead>
                        <tr>
                            <th>Coin</th>
                            <th>Total USD</th>
                            <th>Count</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="coin in data.perp_liquidations.top_coins" :key="coin.base">
                            <td>{{ coin.base }}</td>
                            <td>${{ (coin.usd / 1000000).toFixed(2) }}M</td>
                            <td>{{ coin.count }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

    </div>
</template>

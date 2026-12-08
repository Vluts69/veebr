<script setup>
import axios from 'axios';
import { ref } from 'vue';
import CoinCard from '../components/coincard.vue';
import LiquidationCard from '../components/liquidationcard.vue';
import WhaleCard from '../components/whalecard.vue';


let res = await axios.get('/api/public/whale-radar?window=4h');
let coins = ref([]);
coins.value = res.data.rows;

let liquidationRes = await axios.get('/api/public/liquidations');
let liquidations = ref(liquidationRes.data);


let whaleRes = await axios.get('/api/public/crypto-whales');

let whales = ref([]);
whales.value = whaleRes.data.whales;




async function refresh() {
    res = await axios.get('/api/public/whale-radar?window=4h');
    coins.value = res.data.rows;

      liquidationRes = await axios.get('/api/public/liquidations');
    liquidations.value = liquidationRes.data;


whaleRes = await axios.get('/api/public/crypto-whales');
whales.value = whaleRes.data.whales;

}
</script>

<template>
    <div class="container">
        <button class="button is-primary mb-4" @click="refresh">
            Refresh
        </button>

        <h1 class="title">Whale Signals</h1>

        <div class="columns is-multiline">
            <div class="column is-3" v-for="coin in coins" :key="coin.coin">
                <CoinCard :coin="coin" />
            </div>
        </div>

        <h1 class="title mt-5">Liquidations</h1>

        <LiquidationCard :data="liquidations" />
    </div>

    <h1 class="title mt-5">Crypto Whales</h1>

<div class="columns is-multiline">
    <div class="column is-3" v-for="whale in whales" :key="whale.tradeId">
        <WhaleCard :whale="whale" />
    </div>
</div>
</template>
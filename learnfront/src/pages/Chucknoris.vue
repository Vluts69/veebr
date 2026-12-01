<script setup>
import { ref } from 'vue';

let joke = ref('Laen nalja...');

function reqListener() {
  if (this.status !== 200) {
    errorListener();
    return;
  }
  joke.value = JSON.parse(this.responseText).value;
}

function errorListener() {
  joke.value = 'Nalja laadimine ebaõnnestus.';
}

const req = new XMLHttpRequest();
req.addEventListener("load", reqListener);
req.addEventListener("error", errorListener);
req.open("GET", "https://api.chucknorris.io/jokes/random");
req.send();
</script>
<template>
    <h1>{{ joke }}</h1>
</template>

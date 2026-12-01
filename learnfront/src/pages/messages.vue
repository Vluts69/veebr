<script setup>
import { ref } from 'vue';
import Message from '../components/message.vue';
import Btn from '../components/btn.vue';
const colors = ['primary', 'link', 'info', 'dark'];
</script>


<template>
    <h1 class="title">Message DEMO</h1>

    <h2 class="subtitle">Vaikimisi</h2>
    <Message>See on tavaline teade.</Message>

    <h2 class="subtitle">Header</h2>
    <Message color="primary">
        <template #header>Pealkiri</template>
        Päis tuleb <code>header</code> slotist ja sisu vaikimisi slotist.
    </Message>

</template>

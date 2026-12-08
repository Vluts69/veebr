
<script setup>
defineProps(['whale']);
</script>

<template>
    <div class="card">
        <div class="card-content">
            <p class="title is-4">{{ whale.pair }}</p>

            <p>
                Direction:
                <span :class="whale.isBuy ? 'has-text-success' : 'has-text-danger'">
                    {{ whale.isBuy ? 'BUY' : 'SELL' }}
                </span>
            </p>

            <p>Exchange: {{ whale.exchange }}</p>
            <p>Price: ${{ whale.price }}</p>
            <p>Quantity: {{ whale.quantity_base }}</p>
            <p>
                Total: ${{
                    Number(whale.quantity_quote).toLocaleString('en-US', {
                        maximumFractionDigits: 2
                    })
                }}
            </p>

            <p>Type: {{ whale.exchangeType }}</p>

            <p class="is-size-7 mt-2">
                {{ new Date(whale.timestamp).toLocaleString() }}
            </p>
        </div>
    </div>
</template>

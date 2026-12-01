<script setup>
import { computed } from 'vue';

let props = defineProps({
    color: {
        type: String,
        validator(value, props) {
            // The value must match one of these strings
            return [
                'primary',
                'link',
                'info',
                'success',
                'warning',
                'danger',
                'black',
                'dark',
                'light',
                'white',
            ].includes(value)
        }
    },
    size: {
        type: String,
        default: 'normal',
        validator(value, props) {
            return [
                'small',
                'normal',
                'medium',
                'large',
            ].includes(value)
        }
    }
});

let cssClass = computed(() => [
    props.color ? 'is-' + props.color : '',
    'is-' + props.size,
])
</script>
<template>
    <article class="message" :class="cssClass">
        <div v-if="$slots.header" class="message-header">
            <slot name="header"></slot>
        </div>
        <div class="message-body">
            <slot></slot>
        </div>
    </article>
</template>

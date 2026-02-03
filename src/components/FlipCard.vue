<script setup lang="ts">
    import type { Card } from '@/lib/type.ts';
    import { ref } from 'vue';

    const props = defineProps<{
        data: Card;
        solved: boolean;
    }>()

    const selectedFirst = defineModel<Card | null>('first');
    const selectedSecond = defineModel<Card | null>('second');

    const onClick = () => {
        if (selectedFirst.value) {
            selectedSecond.value = props.data;
        } else {
            selectedFirst.value = props.data;
        }
    }
</script>

<template>
    <button class="card" :class="{'flipped': selectedFirst?.id === data.id || selectedSecond?.id === data.id, 'solved': solved}" @click="onClick">
        <div class="card__wrapper">
            <div class="card__image" 
                :style="`background-size: ${data.size}px; background-position: ${data.coords[0]}px ${data.coords[1]}px`">
            </div>
        </div>
    </button>
</template>

<style scoped>
    .card {
        background-color: var(--primary);
        width: 100px;
        height: 100px;
        border-radius: 15px;
        cursor: pointer;
        border: none;
        padding: 0;
        transition: all .3s;
    }

    .card.solved {
        pointer-events: none;
        transform: scale(0) !important;
    }
    
    .card:hover,
    .card:hover .card__wrapper,
    .card:focus,
    .card:focus .card__wrapper {
        background: var(--hover);
        outline: none;
    }
    .card__wrapper {
        padding: 15px;
        width: 100px;
        height: 100%;
        background: var(--primary);
        border-radius: 15px;
        perspective: 1000px;
        backface-visibility: hidden;
        transition: transform 0.6s, background-color 0.1s; 
        transform-style: preserve-3d;
    }
    .card__image {
        width: 100%;
        height: 100%;
        background: transparent url('../sprite.png') no-repeat;
        border-radius: 15px;
    }

    .card.flipped {
        pointer-events: none;
    }

    .card.flipped .card__wrapper {
        transition-delay: 0.1s;
        transform: rotateY(0) !important;
    }
</style>
<script setup lang="ts">
    import FlipCard from '@/components/FlipCard.vue';
    import WinText from './WinText.vue';
    import { cards } from '@/lib/data.ts';
    import type { Card } from '@/lib/type.ts';
    import { ref, onMounted, watchEffect } from 'vue';
    import { shuffleArray } from '@/lib/utils';
    import gsap from 'gsap';

    const generatePairs = () => {
        const pairs = cards.flatMap(card => [
            {...card, id: crypto.randomUUID()},
            {...card, id: crypto.randomUUID()}
        ])
        return pairs;
    }

    const cardsData = ref(generatePairs());
    const containerRef = ref<HTMLElement | null>(null);
    const disabled = ref<boolean>(true);
    const selectedFirst = ref<Card | null>(null);
    const selectedSecond = ref<Card | null>(null);
    const solved = ref<string[]>([]);

    const restartGame = () => {
        solved.value = [];
        disabled.value = true;

        if (containerRef.value) {
            const cardEls = containerRef.value.children;
            gsap.to(cardEls, {
                scale: 0,
                y: 30,
                yoyo: true,
                repeat: 1,
                duration: 0.6,
                ease: 'power2.out',
                onComplete: () => {
                    cardsData.value = shuffleArray(cardsData.value);
                    disabled.value = false;
                }
            })
        }
    }

    watchEffect(() => {
        if (selectedFirst.value && selectedSecond.value) {
            if (selectedFirst.value.name === selectedSecond.value.name) {
                setTimeout(() =>{
                    if (!selectedFirst.value || !selectedSecond.value) return;
                    solved.value.push(selectedFirst.value.name);
                    selectedFirst.value = null;
                    selectedSecond.value = null;
                }, 600)
            } else {
                setTimeout(() => {
                    selectedFirst.value = null;
                    selectedSecond.value = null;
                }, 600)
            }
        }
    })

    onMounted(() => {
        if(!containerRef.value) return;

        const cardEls = containerRef.value.children;
        const cardElsWrappers = Array.from(cardEls).map(elem => elem.children);
    
        gsap.timeline().from(cardEls, {
            //opacity: 0,
            //y: 30,
            stagger: {
                amount: 0.5,
                grid: [4, 4]
            },
            duration: 0.2,
            ease: 'power2.out'
        }).to(cardElsWrappers, {
            rotateY: 180,
            ease: 'power2.out',
            duration: 0.2,
            delay: 0.2,
        }).to(cardEls, {
            scale: 0,
            y: 30,
            yoyo: true,
            repeat: 1,
            duration: 0.6,
            ease: 'power2.out',
            onComplete: () => {
                cardsData.value = shuffleArray(cardsData.value);
                disabled.value = false;
            }
        })
    });
    
</script>

<template>
    <div>
        <div class="field" :class="{'field--disabled': disabled}" ref="containerRef">
            <FlipCard v-for="data in cardsData" :key="data.id" :data="data" v-model:first="selectedFirst" v-model:second="selectedSecond" :solved="solved.includes(data.name)" />
        </div>
        <Transition name="win">
            <WinText v-if="solved.length === 8" @restart="restartGame" />
        </Transition>
    </div>
</template>

<style scoped>
    .win-enter-from,
    .win-leave-to {
        opacity: 0;
    }

    .win-enter-active {
        transition: all 0.2s ease-in-out;
    }

    .field {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 20px;
        align-items: center;
        justify-items: center;
    }

    .field--disabled {
        pointer-events: none;
    }
</style>
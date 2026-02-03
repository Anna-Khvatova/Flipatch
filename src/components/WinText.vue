<script setup lang="ts">
    defineEmits<{
        (e: 'restart'): void
    }>()
</script>

<template>
    <div class="win-screen">
        <h3>Игра пройдена!</h3>
        <button @click="$emit('restart')">Играть заново</button>
    </div>
</template>

<style scoped>
    .win-screen {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        display: flex;
        align-items: center;
        justify-content: center;
        flex-direction: column;
        gap: 20px;
        flex-wrap: wrap;
        padding: 40px;
        border-radius: 20px;
        background-color: #ffffff;
        box-shadow: 20px 19px 20px 0px rgba(0, 0, 0, .04), 
                    inset 7px 7px 20px 0px rgba(0, 0, 0, .04), -11px -11px 20px 0px rgba(255, 255, 255, .5);
    }

    h3 {
        font-weight: bold;
        font-size: 34px;
        margin: 0;
    }

    button {
        background-color: var(--button);
        color: #fff;
        font-size: 20px;
        line-height: 20px;
        text-transform: uppercase;
        border-radius: 15px;
        border: 1px solid var(--decoration);
        cursor: pointer;
        padding: 14px 26px;
        transition: all .3s;
    }

    button:hover,
    button:focus {
        background-color: var(--secondary);
    }
</style>
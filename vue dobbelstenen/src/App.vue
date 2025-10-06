<template>
    <div>
        <button @click="rollDice">Gooi!</button>
        <ul>
            <li v-for="(die, index) in count" :key="index">{{ die }}</li>
        </ul>
    </div>
</template>

<script setup>
import {ref} from 'vue';

const count = ref({
    1: 0,
    2: 0,
    3: 0,
    4: 0,
    5: 0,
    6: 0,
});

const rollDice = () => {
    count.value = {
        1: 0,
        2: 0,
        3: 0,
        4: 0,
        5: 0,
        6: 0,
    };

    for (let i = 0; i < 8; i++) {
        const dice = Math.ceil(Math.random() * 6);
        count.value[dice]++;
    }
};
</script>

<style scoped></style>

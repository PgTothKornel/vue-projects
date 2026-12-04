<script setup>
import { ref } from 'vue';
defineProps({
    guitar: {
        type: Object,
        required: true,
    }
})

const darab = ref(0)

function handleDecreaseCount() {
    darab.value--;
}

function handleIncreaseCount() {
    darab.value++;
}

function handleCartButtonClick(){

}
</script>

<template>
<div>
    <button @click="handleDecreaseCount()">-</button>
    <input type="text" v-model="darab">
    <button @click="handleIncreaseCount()">+</button>
    <button @click="handleCartButtonClick()" class="button">Add to cart</button>
</div>
</template>

<style scoped>
button {
    padding: 0.25rem 1rem;
    background: var(--dark);
    color: var(--light);
}

input{
    width: 5ch;

}
</style>
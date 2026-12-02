<script setup>

defineProps({
    title: {
        type: String,
        required: true
    }
})

</script>

<template>
    <img :src="`/${title}.jpg`" :alt="`${title}`" class="guitar_img">
</template>

<style scoped>
.guitar_img {

    padding-left: 2rem;
    margin-right: 1rem;
    height: 15rem;
    float: left;
    border-right: 2px solid black;
}
</style>
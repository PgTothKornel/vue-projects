<script setup>
import GuitarImage from "./GuitarImage.vue"
import GuitarDescription from "./GuitarDescription.vue"
import GuitarTitle from "./GuitarTitle.vue"
import CartButton from "./CartButton.vue";

defineProps({
    guitar: {
        type: Object, required: true
    }
})


</script>

<template>
    <div class="box">
    <div class="left-column"><GuitarImage :title="guitar.title"/></div>
    <div class="right-column"><GuitarTitle :title="guitar.title"/></div>
    <GuitarDescription :content="guitar.description"/>
    <p><b>€{{guitar.price}}</b></p>
    <p v-if="guitar.rating == 1">★☆☆☆☆ (1)</p>
    <p v-if="guitar.rating == 2">★★☆☆☆ (2)</p>
    <p v-if="guitar.rating == 3">★★★☆☆ (3)</p>
    <p v-if="guitar.rating == 4">★★★★☆ (4)</p>
    <p v-if="guitar.rating == 5">★★★★★ (5)</p>

    <p :style="{ 'color': (guitar.stock > 2 ? 'green' : guitar.stock > 0 ? 'orange' : 'red') }"><span v-if="guitar.stock <= 2 && guitar.stock > 0">Last chance! </span>In stock!</p>

    <CartButton v-if="guitar.stock > 0" :guitar="guitar"/>
    
    </div>
</template>

<style scoped>
.box {
    display: block;
  border: 2px solid gray;
  border-radius: 5px;
  box-shadow: 10px 10px 10px 10px gray;
  margin-bottom: 2rem;
}

</style>
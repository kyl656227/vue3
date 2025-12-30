<script setup>
import { reactive } from 'vue';

const state = reactive({
    pushUp: 0,
    sitUp: 0
});
const increasPushUp = () => state.pushUp++ ;
const increasSitUp = () => state.sitUp++ ;

</script>

<template>
<h3>Page114</h3>
<hr>
<div>팔 굽혀 펴기: {{  state.pushUp }}</div>
<div>윗몸 일으키기: {{  state.sithUp }}</div>
<hr>
<br>
<button @click="increasPushUp">팔 굽혀 펴기 증가</button>
<button @click="increasSitUp">윗몸 일으키기 증가</button>
</template>

<style scoped>

</style>
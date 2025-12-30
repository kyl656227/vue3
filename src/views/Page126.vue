<script setup>
import { onMounted,reactive } from 'vue'; //{상수, 변수, 함수} 넘어옴
import axios from 'axios'; //객체 주소값 리턴 

const state = reactive({
    imgList: []
})

onMounted(() => {
    console.log('onMounted');
    axios.get('https://picsum.photos/v2/list')
    .then( res => {
                state.imgList = res.data
                console.log(res.data);
            } );
});
</script>

<template>
<h3>Page126</h3>
<!-- state.imgList에 있는 자료로 img를 화면에 띄워라. 
src로 쓸 데이터는 각 객체의 download_url 속성에 있음.-->
<img v-for="item in state.imgList" :src="item.download_url">

</template>

<style scoped>

</style>

<!-- //1. 왜 Axios를 쓰나요?
자바스크립트 자체에 fetch()라는 기본 기능이 있긴 하지만, Axios가 훨씬 편리해서 실무에서 거의 표준처럼 쓰입니다.

자동 변환: 서버에서 보낸 JSON 데이터를 알아서 자바스크립트 객체로 바꿔줍니다.

에러 처리: 서버 응답 코드가 404, 500 등일 때 자동으로 에러를 잡아내서 처리하기 쉽습니다.

브라우저 호환성: 오래된 브라우저에서도 안정적으로 돌아갑니다. -->
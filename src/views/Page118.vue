<script setup>
    import { computed, reactive } from 'vue';
    
    const state = reactive({
        mvpId: 7,
        players: [
            { id: 7, name: 'John Doe' }
            , { id: 9, name: 'Jane Lee' }
            , { id: 12, name: 'James Park' }
        ]
    });
    
    const getMvpName = () => {
        // if(state.mvpId) {
        //     const player = state.players.find(item => item.id === state.mvpId);
        //     if(player) {
        //         return player.name;
        //     }
        // }
        // return '없음';
        console.log('call getMvpName');
        // ?. (옵셔널 체이닝): "혹시 있어? 있으면 가져오고, 없으면 그냥 undefined라고 해줘."
        return state.players.find(item => item.id === state.mvpId)?.name || '없음'; //한줄
    }
    
    const computedMvpName = computed( () => { 
        console.log('call conputedMvpName');
        return state.players.find(item => item.id === state.mvpId)?.name || '없음'; //한줄

    

    });

    const increasmvpId = () => state.mvpId++ ;

    </script>
    
    <template>
    <h3>Page118</h3>
    <div>
        <h1>오늘의 MVP</h1>
        <div>
            <template v-if="state.mvpId">
                {{ state.players.find(item => item.id === state.mvpId)?.name || '없음1' }}
            </template>
            <template v-else>없음2</template>
            <hr>
            <div>{{ getMvpName() }}</div> <!-- 함수는 호출할 때 마다 안의 코드가 실행됨 -->
            <div>{{ getMvpName() }}</div>
            <div>{{ getMvpName() }}</div>
            <hr>
            <div>{{ computedMvpName }}</div> <!-- 컴퓨티드는 보낸 콜백함수가 딱 한번만 실행이 되고 결과가 return됨-->
            <div>{{ computedMvpName }}</div>
            <div>{{ computedMvpName }}</div>
        </div>
        <!-- 미니 미션 버튼을 클릭하면 mvpId가 8로 변하게 해주세요.-->
        <div>오늘의 Mvp: {{ state.mvpId }}</div>
        <button @click="increasmvpId">mvp</button>
        
    </div>
    </template>
    
    <style scoped>
    
    </style>
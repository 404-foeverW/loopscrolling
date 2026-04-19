<template>
    <div class="main">
        <div class="box" ref="boxEl">
            <div class="list" ref="listEl">
                <div class="item" v-for="(item, index) in list" :key="index">{{item}}</div>
                <div class="item" v-for="(item, index) in list" :key="index">{{item}}</div>
            </div>
        </div>
        <div class="controll">
            <input type="text" v-model="inputValue" />
            <button @click="startScroll">点击开始</button>
        </div>
    </div>
</template>
<script setup>
import { ref, onMounted, nextTick } from 'vue';
const list = ref([1,2,3,4,5,6,7,8,9,10]);
const inputValue = ref('');
const listEl = ref(null);
const boxEl = ref(null);
const listcHeight = ref(0);
const itemHeight = ref(70);
const boxHeight = ref(0);
const time = ref(0.5);
const centerLineNum = ref(0);
function startScroll() {
    resetListPosition();
    nextTick(() => {
        listEl.value.classList.add('list_animation');
        setAnimationTIme();
    })
}
function resetListPosition() {
    const el = listEl.value;
    if (!el) return;
    
    // 清除所有动画和过渡
    el.classList.remove('list_animation');
    el.style.transition = 'none';
    el.style.top = `-${listcHeight.value / 2}px`;
    
    // 强制重绘（确保重置生效）
    el.offsetHeight;
}
function stopScroll() {
    listEl.value.classList.remove('list_animation');
}
function setAnimationTIme() {
    if (!listEl.value || !inputValue.value) return;
    const initialSpeed = time.value;
    const mediumSpeed = initialSpeed * 2;
    const slowSpeed = initialSpeed * 3;
    listEl.value.style.animationDuration = `${initialSpeed}s`;
    setTimeout(() => {
        listEl.value.style.animationDuration = `${mediumSpeed}s`;
    }, 2000);
    setTimeout(() => {
        const targetPosition = calculateTargetPosition();
        stopScroll();
        animateToPosition(targetPosition, slowSpeed);
    }, 4000);
}
function calculateTargetPosition() {
    const targetIndex = parseInt(inputValue.value); 
    const initInstance = ((boxHeight.value - itemHeight.value) / 2) - (listcHeight.value / 2);
    const isTargetInFirstHalf = targetIndex <= centerLineNum.value;
    const targetInstance = isTargetInFirstHalf ? initInstance - ((targetIndex - 1) * itemHeight.value) : initInstance + ((list.value.length - targetIndex + 1) * itemHeight.value);
    console.log(targetInstance);
    return targetInstance; 
}
function animateToPosition(targetTop, duration) {
    listEl.value.offsetHeight;
    duration = inputValue.value <= centerLineNum.value ? duration : duration * 2;
    listEl.value.style.transition = `top ${duration}s cubic-bezier(0.18, 0.95, 0.32, 1)`;
    listEl.value.style.top = `${targetTop}px`;
}
function getListHeight() {
    if (!listEl.value || !boxEl.value) return;
    listcHeight.value = listEl.value.clientHeight;
    listEl.value.style.top = `-${listcHeight.value / 2}px`;
    boxHeight.value = boxEl.value.clientHeight;
    let halfboxHeight = boxHeight.value / 2;
    let remainder = halfboxHeight % itemHeight.value;
    let halfNum = halfboxHeight / itemHeight.value;
    centerLineNum.value = remainder > 50 ? Math.ceil(halfNum) : Math.floor(halfNum);
}
onMounted(() => {
    getListHeight();
})
</script>
<style lang="less">
.main {
    width: 100%;
    height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
}
.box {
    width: 140px;
    height: 300px;
    overflow: hidden;
    border: 1px solid #000;
    border-radius: 16px;
    position: relative;
    &::after {
        content: '';
        display: block;
        width: 100%;
        height: 2px;
        background-color: #000;
        position: absolute;
        top: 50%;
        left: 0;
        transform: translateY(-50%);
    }
}
.item {
    width: 100%;
    height: 70px;
    background-color: #ccc;
    text-align: center;
    line-height: 70px;
    font-size: 30px;
    color: #fff;
    cursor: pointer;
    box-sizing: border-box;
    border-bottom: 1px solid #000;
}
.list, .list_c {
    width: 100%;
    position: absolute;
    height: fit-content;
}
.list_animation {
    animation: scroll 1s linear infinite;
}
.list_c {
    width: 100%;
    position: absolute;
}
.list_c_animation {
    animation: scroll_c 1s linear infinite;
}
@keyframes scroll {
    100% {
        transform: translateY(50%);
    }
}
@keyframes scroll_c {
    100% {
        transform: translateY(100%);
    }
}
.controll {
    margin-top: 30px;
    input {
        padding: 10px;
        margin-right: 10px;
    }
    button {
        padding: 10px;
    }
}
</style>
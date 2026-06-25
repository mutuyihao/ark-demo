<template>
  <div class="loadingContent">
    <div class="loadingLogoGroup">
      <div class="loadingLogo"><img width="200" src="@/assets/logo/title.png" alt="loading-logo"></div>
      <div class="loadingProgressText">{{ progress + "%" }}</div>
    </div>
    <div class="loadingBarGroup">
      <div class="loadingBar left" :style="{ width: width + '%' }"></div>
      <div class="loadingBar right" :style="{ width: width + '%' }"></div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, defineEmits } from 'vue'
const prop = defineProps<{
  delay: number
}>()
const emit = defineEmits<{
  (e: "finishLoading", arg: boolean): void
}>()

let width = ref(0)
let timer = ref()
let progress = ref()
let deltaPercent = ref(2)
let isFinish = ref(false)
function handleProgress() {
  width.value += deltaPercent.value
  progress.value = width.value * 2
}
onMounted(() => {
  timer.value = setInterval(() => {
    handleProgress()
    if (width.value >= 50) {
      clearInterval(timer.value)
      isFinish.value = true
      setTimeout(() => emit("finishLoading", isFinish.value), 300)
    }
  }, prop.delay / (50 / deltaPercent.value))

})
</script>

<style scoped>
.loadingContent {
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 2;
}

.loadingLogoGroup {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 2;
  margin-bottom: 5rem;
}

.loadingLogo {
  margin-bottom: 3rem;
}
.loadingProgressText{
  font-size:1.5rem;
}
.loadingBarGroup {
  position: absolute;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: end;
  width: 100vw;
  z-index: 3;
}
.loadingBar {
  position: absolute;
  width: 0%;
  height: 2px;
  background-color: aliceblue;
  transition: width 300ms ease-in-out;
}

.loadingBar::after {
  position: absolute;
  right: 0;
  content: " ";
  box-shadow: 0.5px 0 8px 2px #fff, 0.5px 0 2px 1px #fff;
  width: 1px;
  height: 2px;
}

.left {
  left: 0;
}

.right {
  right:0;
  transform: rotate(180deg);
  -webkit-transform: rotate(180deg);
  -moz-transform: rotate(180deg);

}
</style>

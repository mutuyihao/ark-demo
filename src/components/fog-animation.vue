<template>
  <div class="canvasBox">

    <canvas class="canvas" ref="canvas" id="stage" :width="canvasWidth" :height="canvasHeight"></canvas>
    <canvas class="canvas light" ref="canvas2" id="stage" :width="canvasWidth" :height="canvasHeight"></canvas>

    <canvas class="canvas fire" ref="canvas1" id="stage" :width="canvasWidth" :height="canvasHeight"></canvas>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, watch, watchEffect, onUnmounted } from 'vue'
import fog from "@/assets/ani-image/smoke.png"
import firefly from "@/assets/ani-image/firefly.png"

const props = defineProps<{ isMobile: boolean }>()
const canvas = ref<HTMLCanvasElement | null>(null)
const canvas1 = ref<HTMLCanvasElement | null>(null)
const canvas2 = ref<HTMLCanvasElement | null>(null)
const context = ref<CanvasRenderingContext2D | null>(null)
const context1 = ref<CanvasRenderingContext2D | null>(null)
const fogImage = fog
const fireDust = firefly
// const canvasWidth = ref(1920)

const canvasWidth = ref(document.body.clientWidth)
let canvasHeight = ref(document.body.clientHeight)
const handleResize = () => {
  requestAnimationFrame(() => {
    canvasHeight.value = document.body.clientHeight;
    canvasWidth.value = document.body.clientWidth
  });
};
window.addEventListener('resize', handleResize);

class Fog {
  x: number;
  y: number;
  toX: number;
  toY: number;
  deltaX: number;
  deltaY: number;
  distanceX: number;
  distanceY: number;
  duration: number;
  opacity: number;
  index: number;
  image: HTMLImageElement;

  constructor(src: string, index: number) {
    this.duration = 2000
    this.opacity = 0
    this.index = index
    this.x = Math.random() * canvasWidth.value - 400
    this.y = Math.random() * canvasHeight.value - 100
    this.toX = this.x + 200
    this.toY = Math.random() * canvasWidth.value - 1000
    this.distanceX = this.toX - this.x
    this.distanceY = -1000
    this.deltaX = this.distanceX / this.duration
    this.deltaY = this.distanceY / this.duration
    this.image = new Image()

    this.image.src = src
    this.image.onload = () => {
      context1.value?.drawImage(this.image, 0, 0, 800, 800)
    }
  }
  draw() {
    var fillWidth = 4000 / 2,
      fillHeight = fillWidth - fillWidth * (this.x / canvasWidth.value * this.y / canvasHeight.value);
    context1.value?.drawImage(this.image, 0, 0, 800, 800, this.x, this.y, fillWidth, fillHeight)
  }
  update() {
    let deltax = 3 * this.deltaX
    let deltay = 3 * this.deltaY

    this.x += deltax
    this.y += deltay
    context1.value!.globalAlpha = 0.2
    if ((this.x == this.toX && this.y == this.toY) || this.opacity < 0 || this.x > canvasWidth.value + 800 || this.y > canvasHeight.value + 800 || this.x < -800 || this.y < -800) {
      this.x = Math.random() * canvasWidth.value - 400
      this.y = Math.random() * canvasHeight.value - 300
      this.toX = Math.random() * canvasWidth.value - 300
      this.toY = -1000
      this.distanceX = this.toX - this.x
      this.distanceY = this.toY - this.y
      this.deltaX = this.distanceX / this.duration
      this.deltaY = this.distanceY / this.duration
    }
  }


}
class FireDust {
  x: number;
  y: number;
  toX: number;
  toY: number;
  deltaX: number;
  deltaY: number;
  distanceX: number;
  distanceY: number;
  duration: number;
  image: HTMLImageElement;
  constructor(src: string) {
    this.duration = 1500
    this.x = Math.random() * canvasWidth.value
    this.y = Math.random() * canvasHeight.value + 100
    this.toX = this.x
    this.toY = Math.random() * canvasHeight.value
    this.distanceX = this.toX - this.x
    this.distanceY = -1000
    this.deltaX = this.distanceX / this.duration
    this.deltaY = this.distanceY / this.duration
    this.image = new Image()
    this.image.src = src
    this.image.onload = () => {
      context.value?.drawImage(this.image, 0, 0, 8, 8)
    }
  }
  draw() {

    context.value?.drawImage(this.image, 0, 0, 8, 8, this.x, this.y, 8, 8)

    const gradient = context.value?.createRadialGradient(
      canvas.value!.width / 2, // 渐变起点的x坐标
      canvas.value!.height / 2, // 渐变起点的y坐标
      0, // 渐变起点的半径
      canvas.value!.width / 2, // 渐变终点的x坐标
      canvas.value!.height / 2, // 渐变终点的y坐标
      canvas.value!.width // 渐变终点的半径
    );
  }
  update() {
    let deltax = 2 * this.deltaX
    let deltay = 2 * this.deltaY

    this.x += deltax
    this.y += deltay
    context.value!.globalAlpha = 0.3
    // context.value!.globalAlpha = (1 - Math.abs(canvasWidth.value*0.5 - this.x) / canvasWidth.value) * (0.7 - Math.abs(canvasHeight.value*0.5 - this.y) / canvasHeight.value)
    if ((this.x == this.toX && this.y == this.toY) || this.x > canvasWidth.value || this.y > canvasHeight.value || this.x < 0 || this.y < 0) {
      this.x = Math.random() * canvasWidth.value
      this.y = Math.random() * canvasHeight.value + 100
      this.toX = this.x
      this.toY = -100
      this.distanceX = this.toX - this.x
      this.distanceY = this.toY - this.y
      this.deltaX = this.distanceX / this.duration
      this.deltaY = this.distanceY / this.duration
    }
  }


}

function drawFireDust(array1: FireDust[]) {
  context.value!.clearRect(0, 0, canvasWidth.value, canvasHeight.value)
  for (let item of array1) {
    item.draw()
    item.update()
  }
  window.requestAnimationFrame(() => drawFireDust(array1))
}
function drawFog(array: Fog[]) {
  context1.value!.clearRect(0, 0, canvasWidth.value, canvasHeight.value)
  for (let item of array) {
    item.draw()
    item.update()
  }
  window.requestAnimationFrame(() => drawFog(array))
}
onMounted(() => {
  if (canvas.value) {
    context.value = canvas.value.getContext("2d")
    let tempArray1 = []
    for (let i = 0; i < 20; i++) {
      tempArray1.push(new FireDust(fireDust))
    }
    drawFireDust(tempArray1)
  }
  if (canvas1.value) {
    context1.value = canvas1.value.getContext("2d")
    let tempArray = []
    for (let i = 0; i < 15; i++) {
      tempArray.push(new Fog(fogImage, i))
    }
    drawFog(tempArray)
  }
  if (canvas2.value) {
    if (!props.isMobile) {
      let context2 = canvas2.value.getContext("2d")
      const gradient = context.value?.createLinearGradient(canvasWidth.value, 400, 0, canvasHeight.value);

      gradient!.addColorStop(0, "white");
      gradient!.addColorStop(1, "rgba(0,0,0,1)");

      context2!.fillStyle = gradient as unknown as CanvasGradient;;
      context2!.beginPath()
      context2!.moveTo(2120, 100)
      context2!.lineTo(-200, 200)
      context2!.lineTo(0, 350)
      context2!.fill()

      context2!.fillStyle = gradient as unknown as CanvasGradient;
      context2!.beginPath()
      context2!.moveTo(4960, -200)
      context2!.lineTo(-600, 600)
      context2!.lineTo(-200, 650)

      context2!.fill()

      context2!.fillStyle = gradient as unknown as CanvasGradient;
      context2!.fill()
      context2!.beginPath()
      context2!.moveTo(2560, 300)
      context2!.lineTo(-600, 1000)
      context2!.lineTo(-200, 1150)

      context2!.fill()
    } else {
      let context2 = canvas2.value.getContext("2d")
      const gradient = context.value?.createLinearGradient(-10, -10, canvasWidth.value, canvasHeight.value);
      gradient!.addColorStop(0, "white");
      gradient!.addColorStop(1, "rgba(0,0,0,1)");
      context2!.fillStyle = gradient as unknown as CanvasGradient

      context2!.beginPath()
      context2!.moveTo(0, 0)
      context2!.lineTo(100, canvasHeight.value + 100)
      context2!.lineTo(140, canvasHeight.value + 100)
      context2!.fill()

      context2!.beginPath()
      context2!.moveTo(0, 0)
      context2!.lineTo(100, canvasHeight.value + 100)
      context2!.lineTo(140, canvasHeight.value + 100)
      context2!.fill()

      context2!.beginPath()
      context2!.moveTo(80, 0)
      context2!.lineTo(200, canvasHeight.value + 100)
      context2!.lineTo(350, canvasHeight.value + 100)
      context2!.fill()

      context2!.beginPath()
      context2!.moveTo(180, 0)
      context2!.lineTo(350, canvasHeight.value - 50)
      context2!.lineTo(450, canvasHeight.value - 50)
      context2!.fill()

      context2!.beginPath()
      context2!.moveTo(280, 0)
      context2!.lineTo(450, canvasHeight.value - 250)
      context2!.lineTo(500, canvasHeight.value - 250)
      context2!.fill()
    }

  }

})
onUnmounted(() => {
  window.removeEventListener('resize', handleResize);

})

</script>
<style scoped>
.canvasBox {
  width: 100vw;
  height: 100vh;
}

.canvas {
  position: absolute;
}

.light {
  opacity: 0.3;
  filter: blur(2rem);
}

.fire {
  transition: all 0.3s ease;
}

@media screen and (max-device-width:800px) {
  .light {
    position: absolute;
    left: -10vw;
    top: -30vh;
    opacity: 0.6;
    filter: blur(1.4rem);
  }

  .canvasBox {
    width: 100vw;
    height: 90vh;
  }

}</style>

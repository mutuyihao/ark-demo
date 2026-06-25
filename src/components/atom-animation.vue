<template>
  <canvas ref="canvas" id="stage" width="500" height="500"></canvas>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'
import sourceImg1 from '@/assets/logo_kazimierz.png'
const canvas = ref<HTMLCanvasElement | null>(null)
let context = ref<CanvasRenderingContext2D | null>(null)

const atomWidth = 1
const atomHeight = 1
const duration = 25
const stageWidth = 500
const stageHeight = 500
const sourceImg = [{
  src: sourceImg1,
  name: "卡兹米尔"
}]
class Particle {
  x: number;
  y: number;
  toX: number;
  toY: number;
  duration: number;
  color: string;
  opacity: number;
  mx?: number;
  my?: number;
  vx?: number;
  vy?: number;
  constructor(toX: number, toY: number, duration: number, color: any[]) {
    this.x = Math.random() * stageWidth
    this.y = Math.random() * stageHeight
    this.toX = toX
    this.toY = toY
    this.duration = duration
    this.color = `rgba(${color.toString()})`
    this.opacity = 0
  }
  draw() {
    context.value!.fillStyle = this.color
    context.value!.fillRect(this.x, this.y, atomWidth * 2, atomHeight * 2)
    context.value!.fill();
  }
  update(mouseX?: number, mouseY?: number) {
    this.mx = this.toX - this.x;
    this.my = this.toY - this.y;
    // 设置粒子移动速度
    this.vx = this.mx / this.duration;
    this.vy = this.my / this.duration;
    if (mouseX && mouseY) {
      let dx = mouseX - this.x;
      let dy = mouseY - this.y;
      let distance = Math.sqrt(dx ** 2 + dy ** 2);
      // 粒子相对鼠标距离的比例 判断受到的力度比例
      let disPercent = atomWidth / distance;
      // 设置阈值 避免粒子受到的斥力过大
      disPercent = disPercent > 7 ? 7 : disPercent;
      // 获得夹角值 正弦值 余弦值
      let angle = Math.atan2(dy, dx);
      let cos = Math.cos(angle);
      let sin = Math.sin(angle);
      // 将力度转换为速度 并重新计算vx vy
      let repX = cos * disPercent * -19;
      let repY = sin * disPercent * -19;
      this.vx += repX;
      this.vy += repY;
    }
    this.x += this.vx;
    this.y += this.vy;
  }
  animate(mouseX?: number, mouseY?: number) {
    // context.value?.clearRect(0, 0, stageWidth, stageHeight);
    this.draw()
    this.update(mouseX, mouseY)
  }
}
class AtomImg {
  name: string;
  src: string;
  image: HTMLImageElement;
  particleData: Particle[];
  constructor(src: string, name: string) {
    this.src = src
    this.name = name
    this.image = new Image()
    this.image.src = src
    this.particleData = []
  }
  async getParticleData(): Promise<Particle[]> {
    await new Promise((resolve) => {
      this.image.onload = resolve;
    });
    let tempCanvas = document.createElement("canvas");
    let tempCtx = tempCanvas.getContext("2d");
    tempCanvas.width = this.image.width;
    tempCanvas.height = this.image.height;
    if (tempCtx) {
      tempCtx.drawImage(this.image, 0, 0);
      let imageData = tempCtx.getImageData(
        0,
        0,
        this.image.width,
        this.image.height
      ).data;
      let step = 4*(this.image.width / stageWidth)
      let step1  = this.image.width / stageWidth
      for (let y = 0; y < this.image.height; y += 5 ){
        for (let x = 0; x < this.image.width; x += 5 ){
          let index = (x + y * this.image.width) * 4;
          let r = imageData[index];
          let g = imageData[index + 1];
          let b = imageData[index + 2];
          let a = imageData[index + 3];
          if (r + g + b + a > 100) {
            // let tem_x = x / step1;
            // let tem_y = y / step1;
            let point = new Particle(x, y, duration, [r, g, b, a]);
            this.particleData.push(point);
          }
        }
      }
    }
    return this.particleData;
  }
}
let mouseX = ref(0)
let mouseY = ref(0)
function drawCanvas(array: Particle[]) {

  context.value!.clearRect(0, 0, stageWidth, stageHeight)
  for (let i of array) {
    i.animate(mouseX.value, mouseY.value);
  }
  window.requestAnimationFrame(() => drawCanvas(array));
}

onMounted(async () => {
  if (canvas.value) {
    context.value = canvas.value.getContext("2d");
    let atomImg = new AtomImg(sourceImg[0].src, sourceImg[0].name)
    let array = await atomImg.getParticleData()
    canvas.value!.addEventListener("mousemove", (e) => {
      const { left, top } = canvas.value!.getBoundingClientRect();
      const { clientX, clientY } = e;
      mouseX.value = clientX - left;
      mouseY.value = clientY - top;
    });
    drawCanvas(array)
  }

}
)

</script>
<style scoped></style>

<template>
  <main class="page">
    <section class="frame">
      <div class="panel">
        <div class="top">
          <div class="screen">
            <div class="wave">
              <canvas ref="waveCanvas"></canvas>
            </div>

            <div class="track">{{ tracks[current].title }}</div>
          </div>

          <div class="cassette">
            <div class="cassette-title">SOUND</div>
            <div class="reel left"></div>
            <div class="reel right"></div>
          </div>
        </div>

        <div class="bottom">
          <div class="controls">
            <button class="btn" @click="prev">⏮</button>
            <button class="btn" @click="playPause">{{ playing ? '⏸' : '▶' }}</button>
            <button class="btn" @click="next">⏭</button>
          </div>

          <div class="volume">
            <span class="vol-text">Vol</span>
            <input
              class="vol-range"
              type="range"
              min="0"
              max="1"
              step="0.01"
              v-model="volume"
              @input="changeVolume"
            />
          </div>
        </div>

        <audio ref="audio" :src="tracks[current].src"></audio>
      </div>
    </section>
  </main>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import './style.css'

// OJO: el archivo debe estar en la misma carpeta que este .vue
import tema1 from './PIERCINGS MASTER 2.wav'

const tracks = [{ title: 'PIERCINGS MASTER 2', src: tema1 }]

const audio = ref(null)
const waveCanvas = ref(null)

const current = ref(0)
const playing = ref(false)
const volume = ref(0.7)

// Visualizador + audio graph
let audioCtx = null
let analyser = null
let source = null
let gainNode = null // ✅ esto controla el volumen de verdad
let dataArray = null
let hue = 0
let raf = 0

function ajustarCanvas() {
  if (!waveCanvas.value) return
  waveCanvas.value.width = waveCanvas.value.clientWidth
  waveCanvas.value.height = waveCanvas.value.clientHeight
}

function initWave() {
  if (audioCtx) return
  if (!audio.value || !waveCanvas.value) return

  audioCtx = new (window.AudioContext || window.webkitAudioContext)()

  analyser = audioCtx.createAnalyser()
  analyser.fftSize = 1024
  dataArray = new Uint8Array(analyser.fftSize)

  gainNode = audioCtx.createGain()
  gainNode.gain.value = Number(volume.value) // ✅ volumen inicial

  source = audioCtx.createMediaElementSource(audio.value)

  // ✅ cadena: source -> analyser -> gain -> salida
  source.connect(analyser)
  analyser.connect(gainNode)
  gainNode.connect(audioCtx.destination)

  ajustarCanvas()
  raf = requestAnimationFrame(drawWave)
}

function drawWave() {
  raf = requestAnimationFrame(drawWave)
  if (!analyser || !waveCanvas.value) return

  const canvas = waveCanvas.value
  const ctx = canvas.getContext('2d')

  analyser.getByteTimeDomainData(dataArray)

  // centro real para que no se vaya arriba/abajo
  let suma = 0
  for (let i = 0; i < dataArray.length; i++) suma = suma + dataArray[i]
  const centro = suma / dataArray.length

  ctx.clearRect(0, 0, canvas.width, canvas.height)

  // cambia color solo mientras suena
  if (playing.value) {
    hue = hue + 2
    if (hue > 360) hue = 0
  }

  ctx.beginPath()
  ctx.strokeStyle = 'hsl(' + hue + ', 100%, 60%)'
  ctx.lineWidth = 2
  ctx.lineCap = 'round'

  const mitadY = canvas.height / 2
  const amplitud = mitadY * 0.9

  for (let i = 0; i < dataArray.length; i++) {
    const x = i * (canvas.width / (dataArray.length - 1))
    const y = mitadY + ((dataArray[i] - centro) / 128) * amplitud

    if (i === 0) ctx.moveTo(x, y)
    else ctx.lineTo(x, y)
  }

  ctx.stroke()
}

function playPause() {
  if (!audio.value) return

  if (!playing.value) {
    initWave()

    if (audioCtx && audioCtx.state === 'suspended') {
      audioCtx.resume()
    }

    audio.value.play()
    playing.value = true
  } else {
    audio.value.pause()
    playing.value = false
  }
}

function next() {
  if (!audio.value) return
  audio.value.currentTime = 0
  audio.value.play()
  playing.value = true
}

function prev() {
  if (!audio.value) return
  audio.value.currentTime = 0
  audio.value.play()
  playing.value = true
}

function changeVolume() {
  // ✅ ahora controlamos el gainNode
  if (gainNode) {
    gainNode.gain.value = Number(volume.value)
  } else if (audio.value) {
    // por si todavía no se ha creado el audioCtx
    audio.value.volume = Number(volume.value)
  }
}

onMounted(() => {
  window.addEventListener('resize', ajustarCanvas)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', ajustarCanvas)
  if (raf) cancelAnimationFrame(raf)
  if (audioCtx) audioCtx.close()
})
</script>
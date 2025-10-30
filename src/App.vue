<script setup lang="ts">
import { ref, useTemplateRef } from 'vue'

const imageSource = ref<string>()
const imageFile = ref<File>()

const isEndCrop = ref<boolean>(false)
const coords = ref<{
  startX?: number
  startY?: number
  endX?: number
  endY?: number
}>()

const box = ref<{
  height: number
  width: number
}>()

const imageRef = useTemplateRef('image-ref')

const handleFileAdd = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (file) {
    imageFile.value = file
    imageSource.value = URL.createObjectURL(file)
  }
}

const handleOnCropDataSave = () => {
  if (coords.value) {
    window.alert(
      `Координаты: [${coords.value?.startX}, ${coords.value?.endX}, ${coords.value?.startY}, ${coords.value?.endY}]`,
    )
  } else {
    window.alert('Пустые координаты')
  }
}

const handleMouseDown = (e: MouseEvent) => {
  if (!isEndCrop.value) {
    e.preventDefault()

    coords.value = { startX: e.offsetX, startY: e.offsetY }
  }
}

const handleMouseUp = (e: MouseEvent) => {
  if (!isEndCrop.value) {
    e.preventDefault()

    if (coords.value && imageRef.value) {
      coords.value.endX = imageRef.value.offsetWidth - e.offsetX
      coords.value.endY = imageRef.value.offsetHeight - e.offsetY
    }
    isEndCrop.value = true
  }
}

const onDrag = (
  event: DragEvent,
  type: 'TOP-LEFT' | 'TOP-RIGHT' | 'BOTTOM-RIGHT' | 'BOTTOM-LEFT',
) => {
  event.preventDefault()
  event.stopImmediatePropagation()
  if (coords.value && imageRef.value) {
    switch (type) {
      case 'BOTTOM-LEFT': {
        coords.value.startX = (coords.value.startX ?? 0) + event.layerX
        coords.value.endY = (coords.value.endY ?? 0) - event.layerY
        break
      }
      case 'BOTTOM-RIGHT': {
        coords.value.endX = (coords.value.endX ?? 0) - event.layerX
        coords.value.endY = (coords.value.endY ?? 0) - event.layerY
        break
      }
      case 'TOP-LEFT': {
        coords.value.startX = (coords.value.startX ?? 0) + event.layerX
        coords.value.startY = (coords.value.startY ?? 0) + event.layerY
        break
      }
      case 'TOP-RIGHT': {
        coords.value.endX = (coords.value.endX ?? 0) - event.layerX
        coords.value.startY = (coords.value.startY ?? 0) + event.layerY
        break
      }
    }
  }
}
</script>

<template>
  <h2>Обрезка изображения</h2>
  <input type="file" @change="handleFileAdd" />
  <div class="crop-container">
    <div class="crop-container__box">
      <div
        v-show="coords?.startX && coords?.startY && coords?.endX && coords?.endY"
        class="crop-container__box__cropper"
        :style="{
          top: `${coords?.startY}px`,
          left: `${coords?.startX}px`,
          right: `${coords?.endX}px`,
          bottom: `${coords?.endY}px`,
        }"
      >
        <div
          class="crop-container__box__cropper_corner-tl"
          @dragend="(event) => onDrag(event, 'TOP-LEFT')"
        />
        <div
          class="crop-container__box__cropper_corner-bl"
          @dragend="(event) => onDrag(event, 'BOTTOM-LEFT')"
        />
        <div
          class="crop-container__box__cropper_corner-br"
          @dragend="(event) => onDrag(event, 'BOTTOM-RIGHT')"
        />
        <div
          class="crop-container__box__cropper_corner-tr"
          @dragend="(event) => onDrag(event, 'TOP-RIGHT')"
        />
      </div>
      <img
        v-if="imageSource"
        :src="imageSource"
        ref="image-ref"
        class="image"
        @dragstart="(e) => e.preventDefault()"
        @drag="(e) => e.preventDefault()"
        @dragend="(e) => e.preventDefault()"
        @mousedown="handleMouseDown"
        @mouseup="handleMouseUp"
      />
    </div>
    <button @click="handleOnCropDataSave">Сохранить</button>
  </div>
</template>

<style scoped>
.crop-container {
  display: flex;
  flex-flow: column nowrap;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

.crop-container__box {
  position: relative;
}

.crop-container__box__cropper {
  position: absolute;
  z-index: 2;
  background-color: rgba(255, 255, 255, 0.5);
}

.crop-container__box__cropper_corner-tl,
.crop-container__box__cropper_corner-bl,
.crop-container__box__cropper_corner-br,
.crop-container__box__cropper_corner-tr {
  cursor: grab;
  position: absolute;
  width: 10px;
  height: 10px;
  background-color: blue;
  border: 1px solid black;
}

.crop-container__box__cropper_corner-tl {
  top: -5px;
  left: -5px;
}
.crop-container__box__cropper_corner-bl {
  bottom: -5px;
  left: -5px;
}
.crop-container__box__cropper_corner-br {
  bottom: -5px;
  right: -5px;
}
.crop-container__box__cropper_corner-tr {
  top: -5px;
  right: -5px;
}

.image {
  width: 800px;
  height: 500px;
  z-index: 1;
  user-select: none;
}
</style>

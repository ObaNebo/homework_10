<template>
  <div class="message">
    <div class="number">
      {{ num }}
    </div>
    <div class="message__disc">
      <div class="title">
        {{ title }}
      </div>
      <div class="text">
        {{ text }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StepMessage',
  props: [
    "num", "title","text"
  ]
}
</script>

<style scoped>
.message {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 24px;
}
.message__disc {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.number {
  width: 32px;
  height: 32px;
  background-color: #e0e0e0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  font-weight: 600;
  color: #333;
}
.title {
  font-weight: 600;
  font-size: 18px;
  color: #000;
}
.text {
  font-weight: 400;
  font-size: 15px;
  color: #666;
  line-height: 1.4;
  max-width: 260px;
}
</style>

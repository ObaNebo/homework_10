<template>
  <div class="message">
    <img 
      :src="possibilityImage()"
      class="possibility-Image"
      alt="icon"
    >
    <div class="message__disc">
      <div class="title">{{ name }}</div>
      <div class="text">{{ disc }}</div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PossibilityMessage',
  props: [
    "type", "name", "disc"
  ],
  methods: {
    possibilityImage () {
        return  "./src/icons/" + this.type + ".svg";
    }
  }
}
</script>

<style scoped>
.message {
  display: flex;
  flex-direction: row;
  gap: 16px;
  margin-bottom: 24px;
}
.message__disc {
  display: flex;
  flex-direction: column;
  align-items: start;
  gap: 4px;
}
.title {
  font-weight: 600;
  font-size: 14px;
  color: #181818;
}
.text {
  font-weight: 400;
  font-size: 13px;
  color: #666;
}
.possibility-Image {
  width: 40px;
  height: 40px;
  background-color: #3C3C43;
  border-radius: 6px;
}
</style>

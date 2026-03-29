<template>
  <div class="cards-container">
    <div class="message-card">
      <div class="message">
          <div class="message__disc">
            <p class="title">Умное планирование задач</p>
            <p class="text">Держите фокус на главном и не теряйте сроки.</p>
          </div>
          <div class="message__button">
            <button>Начать работу</button>
          </div>
        </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Message',
}
</script>

<style scoped>
.cards-container {
  display: flex;
  gap: 24px;
  justify-content: center;
  padding: 40px 0;
}
.message-card {
  background-color: white;
  padding: 24px;
  border-radius: 12px;
  max-width: 268px;
  max-height: 197px;
}
.message {
  display: flex;
  flex-direction: column;
  gap: 24px;
}
.title {
  font-weight: 500;
  font-size: 18px;
  color: #000;
}
.text {
  font-weight: 400;
  font-size: 14px;
  color: #666;
}
.message__disc {
  display: flex;
  flex-direction: column;
  text-align: start;
  gap: 12px;
}
.message__button {
  display: flex;
  justify-content: end;
}
.message__button button {
  border: 1px solid #3c3c43;
  border-radius: 12px;
  padding: 8px 18px;
  background-color: #3C3C43;
  color: white;
  display: flex;
  width: 130px;
}
</style>

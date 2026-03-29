<template>
  <div class="cards-container">
    <div class="card">
        <div class="title">Основные возможности</div>
        <div>
          <PossibilityMessage
            v-for="(possibilityItem, index) in possibilities"
            :key="index"
            :type="possibilityItem.type"
            :name="possibilityItem.name"
            :disc="possibilityItem.disc"
            class="message"
          />
        </div>
    </div>
  </div>
</template>

<script>
import PossibilityMessage from '@/components/Possibilities/PossibilityMessage.vue'

export default {
  name: 'PossibilityCard',
  components: {
    PossibilityMessage
  },

  data() {
    return {
      possibilities: [
        {
          type: 'Galka',
          name: 'Списки задач',
          disc: 'Все дела в одном месте'
        },
        {
          type: 'CifPol',
          name: 'Приоритеты',
          disc: 'Видно, что важно сейчас'
        },
        {
          type: 'Chasi',
          name: 'Напоминания',
          disc: 'Ничего не забывается'
        },
        {
          type: 'Strelka',
          name: 'История',
          disc: 'Контроль выполненной работы'
        }
      ]
    }
  }
}
</script>

<style scoped>
.cards-container {
  display: flex;
  justify-content: center;
  padding: 40px 0;
}
.card {
  background-color: white;
  padding: 24px 24px 0 24px;
  border-radius: 12px;
  max-width: 351px;
  max-height: 351px;
}
.title {
  margin-bottom: 32px;
  font-weight: 500;
  font-size: 18px;
  color: #000;
  text-align: left;
}
</style>

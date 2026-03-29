<template>
  <div class="cards-container">
    <div 
      v-for="(stepMessage, index) in stepMessages" 
      :key="index" 
      class="card"
    >
      <StepMessage 
        :num="stepMessage.num" 
        :title="stepMessage.title" 
        :text="stepMessage.text" 
        />
    </div>
  </div>
</template>

<script>
import StepMessage from '@/components/Steps/StepMessage.vue'

export default {
  name: 'StepCard',
  components: {
    StepMessage
  },

  data() {
    return {
      stepMessages: [
        {
          num: '1',
          title: 'Добавьте задачи',
          text: 'Запишите всё, что нужно сделать.'
        },
        {
          num: '2',
          title: 'Назначьте приоритет',
          text: 'Отметьте важные и срочные дела.'
        },
        {
          num: '3',
          title: 'Выполняйте',
          text: 'Закрывайте задачи без хаоса.'
        }
      ]
    }
  }
}
</script>

<style >
.cards-container {
  display: flex;
  gap: 24px;
  justify-content: center;
  padding: 40px 0;
}
.card {
  background-color: white;
  padding: 24px;
  border-radius: 12px;
  max-width: 268px;
  max-height: 171px;
}
.card--small {
  max-width: 268px;
  max-height: 197px;
}
.card--big {
  max-width: 342px;
  max-height: 504px;
}
.card--large {
  max-width: 508px;
  max-height: 317px;
}
</style>

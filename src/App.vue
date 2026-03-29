<template>
  <div class="container">
    <Message />
    <PossibilityCard />
    <Banner />
    <StepCard />
    <WhereUse />
  </div>
</template>

<script>
import Message from '@/components/Message.vue';
import PossibilityCard from '@/components/Possibilities/PossibilityCard.vue';
import Banner from '@/components/Banner.vue';
import StepCard from '@/components/Steps/StepCard.vue';
import WhereUse from '@/components/WhereUse.vue';

export default {
  name: 'App',
  components: {
    Message,
    PossibilityCard,
    Banner,
    StepCard, 
    WhereUse   
  }
}
</script>

<style>
.container {
  width: calc(100% - 60px * 2);
  margin: 0 auto;
}
</style>

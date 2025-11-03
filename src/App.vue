<template>
  <div id="app">
    <ButtonComponents @click="onClickButton">Click Me!</ButtonComponents>

    <CategoryComponents name="Electronics" image="https://via.placeholder.com/100" />

    <PromotionComponents
      title="Super Sale!"
      description="Up to 50% off"
      image="https://via.placeholder.com/150"
      @click="onClickPromotion"
    />
  </div>
</template>

<script lang="ts">
import ButtonComponents from './components/ButtonComponents.vue'
import CategoryComponents from './components/CategoryComponents.vue'
import PromotionComponents from './components/PromotionComponents.vue'

export default {
  name: 'App',
  components: {
    ButtonComponents,
    CategoryComponents,
    PromotionComponents,
  },
  methods: {
    onClickButton() {
      alert('Button clicked!')
    },
    onClickPromotion() {
      alert('Promotion clicked!')
    },
  },
}
</script>

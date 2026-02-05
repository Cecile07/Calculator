<template>
  <div id="app">
    <h1>Simple Vue Calculator</h1>
    <Calculator />
  </div>
</template>

<script>
import Calculator from './components/Calculator.vue'

export default {
  components: { Calculator }
}
</script>

<style>
body { font-family: Arial, sans-serif; }
#app { max-width: 640px; margin: 40px auto; padding: 20px; }
</style>

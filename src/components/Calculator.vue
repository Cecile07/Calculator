<template>
  <div class="calculator">
    <input v-model="num1" type="number" placeholder="First number" />
    <select v-model="operation">
      <option value="+">+</option>
      <option value="-">-</option>
      <option value="*">*</option>
      <option value="/">/</option>
    </select>
    <input v-model="num2" type="number" placeholder="Second number" />
    <button @click="calculate">=</button>
    <button @click="clear">C</button>
    <div class="result">Result: {{ result }}</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      num1: null,
      num2: null,
      operation: '+',
      result: ''
    }
  },
  methods: {
    calculate() {
      const a = parseFloat(this.num1) || 0
      const b = parseFloat(this.num2) || 0
      switch (this.operation) {
        case '+': this.result = a + b; break
        case '-': this.result = a - b; break
        case '*': this.result = a * b; break
        case '/':
          this.result = b !== 0 ? (a / b) : 'Cant able to accept Error (div by zero)'
          break
      }
    },
    clear() {
      this.num1 = null
      this.num2 = null
      this.result = ''
    }
  }
}
</script>

<style scoped>
.calculator {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: #fff;
}
input, select, button { padding: 8px; font-size: 16px; }
.result { margin-top: 10px; font-weight: bold; }
</style>

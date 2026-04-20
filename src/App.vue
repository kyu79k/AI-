<template>
  <div class="calculator">
    <div class="display">
      <div class="display-value">{{ displayValue }}</div>
    </div>
    <div class="buttons">
      <div class="row">
        <button class="btn function">C</button>
        <button class="btn function">CE</button>
        <button class="btn function">←</button>
        <button class="btn operator">÷</button>
      </div>
      <div class="row">
        <button class="btn number">7</button>
        <button class="btn number">8</button>
        <button class="btn number">9</button>
        <button class="btn operator">×</button>
      </div>
      <div class="row">
        <button class="btn number">4</button>
        <button class="btn number">5</button>
        <button class="btn number">6</button>
        <button class="btn operator">-</button>
      </div>
      <div class="row">
        <button class="btn number">1</button>
        <button class="btn number">2</button>
        <button class="btn number">3</button>
        <button class="btn operator">+</button>
      </div>
      <div class="row">
        <button class="btn number zero">0</button>
        <button class="btn number">.</button>
        <button class="btn operator">=</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      displayValue: '0'
    }
  }
}
</script>

<style>
.calculator {
  width: 300px;
  margin: 0 auto;
  border: 1px solid #ccc;
  border-radius: 4px;
  overflow: hidden;
}

.display {
  background-color: #f5f5f5;
  padding: 10px;
  text-align: right;
}

.display-value {
  font-size: 24px;
  font-weight: bold;
}

.buttons {
  display: flex;
  flex-direction: column;
}

.row {
  display: flex;
}

.btn {
  flex: 1;
  padding: 20px;
  font-size: 18px;
  border: 1px solid #ccc;
  background-color: #fff;
  cursor: pointer;
}

.btn:hover {
  background-color: #f0f0f0;
}

.operator {
  background-color: #e6e6e6;
}

.function {
  background-color: #f0f0f0;
}

.zero {
  flex: 2;
}
</style>
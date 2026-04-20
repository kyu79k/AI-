<template>
  <div class="calculator">
    <div class="display">
      <div class="display-value">{{ displayValue }}</div>
    </div>
    <div class="buttons">
      <div class="row">
        <button class="btn function" @click="clear">C</button>
        <button class="btn function" @click="clearEntry">CE</button>
        <button class="btn function" @click="backspace">←</button>
        <button class="btn operator" @click="handleOperator('÷')">÷</button>
      </div>
      <div class="row">
        <button class="btn number" @click="appendNumber('7')">7</button>
        <button class="btn number" @click="appendNumber('8')">8</button>
        <button class="btn number" @click="appendNumber('9')">9</button>
        <button class="btn operator" @click="handleOperator('×')">×</button>
      </div>
      <div class="row">
        <button class="btn number" @click="appendNumber('4')">4</button>
        <button class="btn number" @click="appendNumber('5')">5</button>
        <button class="btn number" @click="appendNumber('6')">6</button>
        <button class="btn operator" @click="handleOperator('-')">-</button>
      </div>
      <div class="row">
        <button class="btn number" @click="appendNumber('1')">1</button>
        <button class="btn number" @click="appendNumber('2')">2</button>
        <button class="btn number" @click="appendNumber('3')">3</button>
        <button class="btn operator" @click="handleOperator('+')">+</button>
      </div>
      <div class="row">
        <button class="btn number zero" @click="appendNumber('0')">0</button>
        <button class="btn number" @click="appendDecimal">.</button>
        <button class="btn operator" @click="calculate">=</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      displayValue: '0',
      firstOperand: null,
      operator: null,
      waitingForSecondOperand: false
    }
  },
  methods: {
    clear() {
      this.displayValue = '0'
      this.firstOperand = null
      this.operator = null
      this.waitingForSecondOperand = false
    },
    clearEntry() {
      this.displayValue = '0'
    },
    backspace() {
      if (this.displayValue.length === 1) {
        this.displayValue = '0'
      } else {
        this.displayValue = this.displayValue.slice(0, -1)
      }
    },
    appendNumber(number) {
      if (this.waitingForSecondOperand) {
        this.displayValue = number
        this.waitingForSecondOperand = false
      } else {
        this.displayValue = this.displayValue === '0' ? number : this.displayValue + number
      }
    },
    appendDecimal() {
      if (this.waitingForSecondOperand) {
        this.displayValue = '0.'
        this.waitingForSecondOperand = false
      } else if (!this.displayValue.includes('.')) {
        this.displayValue += '.'
      }
    },
    handleOperator(nextOperator) {
      const inputValue = parseFloat(this.displayValue)
      
      if (this.firstOperand === null) {
        this.firstOperand = inputValue
      } else if (this.operator) {
        const result = this.calculateResult(this.firstOperand, inputValue, this.operator)
        this.displayValue = String(result)
        this.firstOperand = result
      }
      
      this.waitingForSecondOperand = true
      this.operator = nextOperator
    },
    calculate() {
      if (this.firstOperand !== null && this.operator) {
        const inputValue = parseFloat(this.displayValue)
        const result = this.calculateResult(this.firstOperand, inputValue, this.operator)
        this.displayValue = String(result)
        this.firstOperand = result
        this.operator = null
        this.waitingForSecondOperand = false
      }
    },
    calculateResult(a, b, op) {
      switch (op) {
        case '+':
          return a + b
        case '-':
          return a - b
        case '×':
          return a * b
        case '÷':
          return b === 0 ? 'Error' : a / b
        default:
          return b
      }
    }
  }
}
</script>

<style>
body {
  background-color: #f0f0f0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.calculator {
  width: 320px;
  margin: 50px auto;
  border: 1px solid #d4d4d4;
  border-radius: 6px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  background-color: #f9f9f9;
}

.display {
  background-color: #252525;
  padding: 20px 15px;
  text-align: right;
}

.display-value {
  font-size: 32px;
  font-weight: normal;
  color: #ffffff;
  min-height: 40px;
}

.buttons {
  display: flex;
  flex-direction: column;
  padding: 5px;
}

.row {
  display: flex;
  margin-bottom: 5px;
}

.btn {
  flex: 1;
  padding: 15px;
  font-size: 18px;
  border: 1px solid #d4d4d4;
  border-radius: 4px;
  background-color: #ffffff;
  cursor: pointer;
  margin: 0 2.5px;
  transition: all 0.2s ease;
}

.btn:hover {
  background-color: #e6e6e6;
}

.btn:active {
  transform: scale(0.98);
}

.operator {
  background-color: #ff9500;
  color: #ffffff;
  border-color: #ff9500;
}

.operator:hover {
  background-color: #ffb347;
}

.function {
  background-color: #e6e6e6;
}

.function:hover {
  background-color: #d4d4d4;
}

.zero {
  flex: 2;
}
</style>
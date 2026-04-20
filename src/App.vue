<template>
  <div class="calculator">
    <div class="display">
      <div class="display-value">{{ displayValue }}</div>
    </div>
    <div class="buttons">
      <div class="row">
        <button class="btn function">MC</button>
        <button class="btn function">MR</button>
        <button class="btn function">M+</button>
        <button class="btn function">M-</button>
      </div>
      <div class="row">
        <button class="btn function">%</button>
        <button class="btn function" @click="clearEntry">CE</button>
        <button class="btn function" @click="clear">C</button>
        <button class="btn function" @click="backspace">←</button>
      </div>
      <div class="row">
        <button class="btn function">1/x</button>
        <button class="btn function">x²</button>
        <button class="btn function">√x</button>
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
        <button class="btn function">+/-</button>
        <button class="btn number zero" @click="appendNumber('0')">0</button>
        <button class="btn number" @click="appendDecimal">.</button>
        <button class="btn operator equals" @click="calculate">=</button>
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
  margin: 0;
  padding: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.calculator {
  width: 320px;
  border: 1px solid #d4d4d4;
  border-radius: 6px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  background-color: #f5f5f5;
}

.display {
  background-color: #ffffff;
  padding: 20px 15px;
  text-align: right;
  border-bottom: 1px solid #d4d4d4;
}

.display-value {
  font-size: 32px;
  font-weight: normal;
  color: #000000;
  min-height: 40px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.buttons {
  display: flex;
  flex-direction: column;
  padding: 5px;
}

.row {
  display: flex;
  margin-bottom: 2px;
}

.btn {
  flex: 1;
  padding: 12px 10px;
  font-size: 16px;
  border: 1px solid #d4d4d4;
  border-radius: 2px;
  background-color: #ffffff;
  cursor: pointer;
  margin: 0 1px;
  transition: all 0.1s ease;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.btn:hover {
  background-color: #f0f0f0;
}

.btn:active {
  background-color: #e0e0e0;
  transform: scale(0.97);
}

.operator {
  background-color: #e6f7ff;
  color: #0078d7;
  border-color: #d4d4d4;
}

.operator:hover {
  background-color: #ccf0ff;
}

.operator:active {
  background-color: #b3e6ff;
}

.function {
  background-color: #f0f0f0;
  font-size: 14px;
  color: #333333;
}

.function:hover {
  background-color: #e0e0e0;
}

.function:active {
  background-color: #d0d0d0;
}

.number {
  font-weight: 500;
}

.zero {
  flex: 2;
}

.equals {
  background-color: #0078d7;
  color: #ffffff;
  border-color: #0078d7;
}

.equals:hover {
  background-color: #106ebe;
}

.equals:active {
  background-color: #005a9e;
}
</style>
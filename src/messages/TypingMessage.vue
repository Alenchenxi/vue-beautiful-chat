<template>
  <div class="sc-typing-indicator" :style="messageColors">
    <span></span>
    <span></span>
    <span></span>
  </div>
</template>

<script>
export default {
  props: {
    messageColors: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
.sc-typing-indicator {
  text-align: center;
  padding: 12px 18px;
  border-radius: 12px;
  border-bottom-left-radius: 4px;
  background: #fff;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.06);
  display: inline-flex;
  align-items: center;
  gap: 4px;
}

.sc-typing-indicator span {
  display: inline-block;
  background-color: #b0b8c4;
  width: 7px;
  height: 7px;
  border-radius: 100%;
  animation: bob 1.8s infinite ease-in-out;
}

/* SAFARI GLITCH */
.sc-typing-indicator span:nth-child(1) {
  animation-delay: -1s;
}
.sc-typing-indicator span:nth-child(2) {
  animation-delay: -0.85s;
}
.sc-typing-indicator span:nth-child(3) {
  animation-delay: -0.7s;
}

@keyframes bob {
  0%,
  60%,
  100% {
    transform: translateY(0);
    background-color: #c8cdd4;
  }
  30% {
    transform: translateY(-6px);
    background-color: #9ea6b0;
  }
}
</style>

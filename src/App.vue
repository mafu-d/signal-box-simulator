<script setup>
import Frontington from "./components/Frontington.vue";
import { onMounted, ref } from "vue";
import Tutherside from "./components/Tutherside.vue";
import Devices from "./components/Devices.vue";

const activeTab = ref(0);

const signalBoxes = ["Tutherside", "Frontington"];

const selectPrevious = () => {
  activeTab.value--;
  if (activeTab.value < 0) {
    activeTab.value = signalBoxes.length - 1;
  }
};
const selectNext = () => {
  activeTab.value++;
  if (activeTab.value > signalBoxes.length - 1) {
    activeTab.value = 0;
  }
};
</script>

<template>
  <div class="signal-box">
    <header>
      <div class="switcher" @keydown.left="selectPrevious" @keydown.right="selectNext">
        <button v-for="(tab, index) in signalBoxes" :key="index" :class="{ active: activeTab === index }"
          @click="activeTab = index">
          {{ tab }}
        </button>
      </div>
      <Devices />
    </header>
    <Tutherside :is-active="activeTab === 0" @arrow-left="selectPrevious" @arrow-right="selectNext" />
    <Frontington :is-active="activeTab === 1" @arrow-left="selectPrevious" @arrow-right="selectNext" />
    <footer>
      <div>
        <span>&copy; Matthew Dawkins 2022 - {{ new Date().getFullYear() }}. All
          rights reserved.</span>
        <a href="https://github.com/mafu-d/signal-box-simulator" target="_blank">Github</a>
      </div>
    </footer>
  </div>
</template>

<style>
@font-face {
  font-family: 'Jost';
  font-weight: 400;
  src: url(/jost.woff2) format('woff2');
}

:root {
  --signal: #d00;
  --point: #200;
  --fpl: #00e;
}

body {
  font-family: "Jost", sans-serif;
  line-height: 1;
}

header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.switcher {
  padding: 0 3rem;
  display: flex;
  justify-content: center;
  gap: 1rem;
}

.switcher button {
  font: inherit;
  font-size: 1.5rem;
  padding: 0.5rem 3rem;

  &.active {
    background: gray;
  }
}

footer {
  margin-top: 5rem;
  padding: 3rem;
  background: #eee;
  font-size: 0.8rem;
  display: flex;
  justify-content: space-between;
}

footer>div {
  display: flex;
  gap: 1rem;
}
</style>

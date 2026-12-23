<script setup>
import { ref } from "vue";
import SignalBox from "./SignalBox.vue";
import { Signal, FacingPointLock, Point } from "../Lever.class.js";
import Diagram from "../images/Tutherside Signal Box Plan v2.png";

defineProps({
  isActive: {
    type: Boolean,
    required: true,
  },
});

const levers = ref([
  new Signal(1, "Up Ptfm 2 Hdsh Disc", [], [15], 0),
  new Signal(2, "Up Loop Hdsh Disc", [], [8, 16], 0),
  new Signal(3, "Up Goods Disc", [9], [17, 20], 0),
  new Signal(4, "Up Loop Disc", [], [9, 17, 20], 0),
  new Signal(5, "Up Ptfm 2 Start", [10], [11, 13, 18], 0),
  new Signal(6, "Up Ptfm 1 Start", [13], [19]),
  new Signal(7, "Up Adv Start"),
  new Point(8, ["Down Ptfm 2", "Down Loop"], [], [1, 2, 15, 16], 0),
  new Point(9, ["Loop", "Goods"], [], [3, 4, 17, 20], 0),
  new Point(10, "Ptfm 2 Catch", [], [5, 13, 18], 0),
  new Point(11, ["Ptfm 2", "Loop"], [], [3, 4, 5, 12, 13, 17, 18], 0),
  new FacingPointLock(12, "FPL for 11", [], [18, 19], 0),
  new Point(13, ["Ptfm 2", "Ptfm 1"], [], [6, 14], 0),
  new FacingPointLock(14, "FPL for 13", [], [18, 19, 20], 0),
  new Signal(15, "Down Ptfm 2 Hdsh Disc", [], [1, 8], 0),
  new Signal(16, "Down Loop Hdsh Disc", [], [2], 0),
  new Signal(17, "Down Hdsh Disc", [], [3, 4, 11], 0),
  new Signal(18, "Down Ptfm 2 Home", [10, 12, 14], [5, 11, 13], 0),
  new Signal(19, "Down Ptfm 1 Home", [13, 14], [6], 0),
  new Signal(20, "Down Loop Home Disc", [11, 12, 14], [3, 4, 13], 0),
]);

const macros = [
  { keys: 'i1', levers: [13, 14, 19] },
  { keys: 'o1', levers: [13, 6] },
  { keys: 'i2', levers: [10, 12, 14, 18] },
  { keys: 'o2', levers: [10, 5] },
  { keys: 'il', levers: [11, 12, 14, 20] },
  { keys: 'ol', levers: [11, 4] },
  { keys: 'ig', levers: [9, 11, 12, 14, 20] },
  { keys: 'og', levers: [9, 11, 3] },
];
</script>

<template>
  <SignalBox v-show="isActive" :is-active="isActive" v-model="levers" :diagram-url="Diagram" :macros="macros" />
</template>

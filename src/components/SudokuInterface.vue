<script setup>
import  puzzleState  from './PuzzleState.js';

let gameConfig = {
  numberRange: [1, 9],
};

</script>

<template>
  <div>
    <h3>Sudoku Interface</h3>
    <div id="puzzle">{{ puzzleState[0] }}<br>{{ puzzleState[1] }}<br>###</div>
    <div id="controls"><button></button></div>
    <div id="numPanel">
      <button v-for="n in gameConfig.numberRange[1]">{{ n }}</button>
    </div>
  </div>
</template>

<style>
#puzzle, #controls {
  display: inline-block;
  padding: 2em;
}
</style>
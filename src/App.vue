<template>
  <div id="app">
    <LogViewer :rawLog="logContent" />
  </div>
</template>

<script>
import LogViewer from './components/LogViewer.vue';
export default {
  name: 'App',
  components: {
    LogViewer
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>

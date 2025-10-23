<template>
    <div class="list-group">
      <DestinationItem
        v-for="(destination, index) in destinations"
        :key="index"
        :destination="destination"
        :index="index"
        @toggleVisited="toggleVisited"
        @removeDestination="removeDestination"
      />
    </div>
  </template>
  
  <script>
  import DestinationItem from './DestinationItem.vue';
  
  export default {
    components: {
      DestinationItem
    },
    props: ['destinations'],
    methods: {
      toggleVisited(index) {
        this.$emit('toggleVisited', index);
      },
      removeDestination(index) {
        this.$emit('removeDestination', index);
      }
    }
  };
  </script>
  
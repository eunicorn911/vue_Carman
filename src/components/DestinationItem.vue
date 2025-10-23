<template>
    <div class="list-group-item d-flex justify-content-between align-items-center">
      <div>
        <h5>{{ destination.name }} - {{ destination.country }}</h5>
        <p v-if="destination.description">{{ destination.description }}</p>
      </div>
      <div>
        <button @click="toggleVisited" class="btn btn-info">
          {{ destination.visited ? 'Visited' : 'Mark as Visited' }}
        </button>
        <button @click="removeDestination" class="btn btn-danger ml-2">
          Remove
        </button>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    props: ['destination', 'index'],
    methods: {
      toggleVisited() {
        this.$emit('toggleVisited', this.index);
      },
      removeDestination() {
        this.$emit('removeDestination', this.index);
      }
    }
  };
  </script>
  
  <style scoped>
  .list-group-item {
    margin-bottom: 10px;
  }
  </style>
  
<template>
  <div class="container">
    <h1 class="mt-5 text-center">My Travel Bucket List</h1>
    <AddDestinationForm @addDestination="addDestination" />
    <DestinationList 
      :destinations="destinations"
      @toggleVisited="toggleVisited"
      @removeDestination="removeDestination"
    />
  </div>
</template>

<script>
import AddDestinationForm from './components/AddDestinationForm.vue';
import DestinationList from './components/DestinationList.vue';

export default {
  components: {
    AddDestinationForm,
    DestinationList
  },
  data() {
    return {
      destinations: JSON.parse(localStorage.getItem('bucketList')) || [],
    };
  },
  methods: {
    addDestination(destination) {
      this.destinations.push(destination);
      this.saveToLocalStorage();
    },
    toggleVisited(index) {
      this.destinations[index].visited = !this.destinations[index].visited;
      this.saveToLocalStorage();
    },
    removeDestination(index) {
      this.destinations.splice(index, 1);
      this.saveToLocalStorage();
    },
    saveToLocalStorage() {
      localStorage.setItem('bucketList', JSON.stringify(this.destinations));
    }
  }
};
</script>

<style scoped>
</style>

<template>
    <div class="mb-4">
      <h3>Add a New Destination</h3>
      <form @submit.prevent="submitForm">
        <div class="form-group">
          <label for="name">Destination Name</label>
          <input type="text" id="name" v-model="name" class="form-control" required />
        </div>
        <div class="form-group">
          <label for="country">Country</label>
          <input type="text" id="country" v-model="country" class="form-control" required />
        </div>
        <div class="form-group">
          <label for="description">Description</label>
          <textarea id="description" v-model="description" class="form-control"></textarea>
        </div>
        <button type="submit" class="btn btn-primary">Add Destination</button>
      </form>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        name: '',
        country: '',
        description: '',
      };
    },
    methods: {
      submitForm() {
        const newDestination = {
          name: this.name,
          country: this.country,
          visited: false,
          description: this.description
        };
        this.$emit('addDestination', newDestination);
        this.name = '';
        this.country = '';
        this.description = '';
      }
    }
  };
  </script>
  
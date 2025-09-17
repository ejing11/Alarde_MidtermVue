<template>
  <div>
    <div>
      <!-- Bootstrap Navbar -->
      <nav class="navbar navbar-expand-lg navbar-dark bg-primary mb-4">
        <div class="container-fluid">
          <a class="navbar-brand" href="#">Book Search App</a>
        </div>

      </nav>
      <div class="container">
        <h2 class="mb-3">Book Search</h2>
        <form @submit.prevent="searchBooks" class="mb-3">
          <div class="input-group">
            <input v-model="query" class="form-control" placeholder="Search books..." />
            <button type="submit" class="btn btn-primary">Search</button>
          </div>
          <div v-if="validationMessage" class="text-danger mt-2">{{ validationMessage }}</div>
        </form>
        <ul v-if="books.length" class="list-group">
          <li v-for="book in books" :key="book.key" class="list-group-item">
            {{ book.title }}<span v-if="book.author_name"> by {{ book.author_name[0] }}</span>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: 'BookSearch',
  data() {
    return {
      query: '',
      books: [],
      validationMessage: '',
    };
  },
  methods: {
    async searchBooks() {
      this.validationMessage = '';
      if (!this.query.trim()) {
        this.validationMessage = 'Please enter a search term.';
        return;
      }
      const response = await fetch(`https://openlibrary.org/search.json?q=${encodeURIComponent(this.query)}`);
      const data = await response.json();
      this.books = data.docs.slice(0, 10);
    },
  },
};
</script>
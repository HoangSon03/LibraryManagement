<script>
import { books } from '../data/books'

import BookRow from '../components/BookRow.vue'

export default {
  components:{
    BookRow
  },

  data() {
    return {
      books: books,
      selectedBook:null,
    }
  },
  
  methods:{
    editBook(book){
      this.selectedBook = {...book}
      console.log('Edit',this.selectedBook)
    }
  }
}
</script>

<template>
  <div class="book-page">
    <h1>Book Management</h1>

    <!-- Search and Filter -->
    <section class="toolbar">
      <input type="text" placeholder="Search books..." />
      <button>Add Book</button>
    </section>

    <!-- Book Table -->
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Title</th>
          <th>Author</th>
          <th>Category</th>
          <th>Quantity</th>
          <th>Actions</th>
        </tr>
      </thead>

      <tbody >
          <BookRow 
          v-for="book in books" 
          v-bind:key="book.id"
          v-bind:book="book"
          @edit-book="editBook"
          />
      </tbody>
    </table>

    <!-- Add/Update Book Form -->
    <section v-if="selectedBook" class="book-form">
      <h2>Book Information</h2>

      <input type="text" placeholder="Book title" v-model="selectedBook.title"/>
      <input type="text" placeholder="Author" v-model="selectedBook.author"/>
      <input type="text" placeholder="Category" v-model="selectedBook.category"/>
      <input type="number" placeholder="Quantity" v-model="selectedBook.quantity"/>

      <button>Save</button>
      <button>Cancel</button>
    </section>
  </div>
</template>

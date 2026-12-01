<script>
import AppHeader from './components/AppHeader.vue'
import AppSidebar from './components/AppSidebar.vue'

import DashBoard from './views/Dashboard.vue'
import BookList from './views/BookList.vue'
import ReaderList from './views/ReaderList.vue'
import BorrowingList from './views/BorrowingList.vue'

export default {
  components: {
    AppHeader,
    AppSidebar,
    DashBoard,
    BookList,
    ReaderList,
    BorrowingList,
  },
  data() {
    return {
      currentPage: 'booklist',
    }
  },
}
</script>

<template>
  <div class="app">
    <AppHeader />
    <div class="app-container">
      <AppSidebar />
      <main class="main-content">
        <DashBoard v-if="currentPage === 'dashboard'" />
        <BookList v-else-if="currentPage === 'booklist'" />
        <ReaderList v-show="currentPage === 'readerlist'" />
        <BorrowingList v-show="currentPage === 'borrowinglist'" />
      </main>
    </div>
  </div>
</template>

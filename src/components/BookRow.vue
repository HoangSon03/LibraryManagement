<script>
// import {emit} from 'vue'

export default {
    props:{
        book:{
            type: Object,
            required:true
        }
    },

    emits:['editBook'],
    
    methods:{
        editBook(){
            this.$emit('editBook',this.book)
        }
    }
}
</script>

<template>
 <tr>
    <td>{{ book.id }}</td>
    <td>{{ book.title }}</td>
    <td>{{ book.author }}</td>
    <td>{{ book.category }}</td>
    <td>{{ book.quantity }}</td>
    <td>
      <button v-on:click="editBook">Edit</button>
      <!-- <button @click="deleteBook">Delete</button> -->
    </td>
  </tr>
</template>
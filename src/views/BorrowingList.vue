<template>
  <div class="borrowing-page">
    <h1>Borrowing Management</h1>

    <!-- Search and Filter -->
    <section class="toolbar">
      <input type="text" placeholder="Search borrowing records..." />

      <select>
        <option value="">All Status</option>
        <option value="borrowing">Borrowing</option>
        <option value="returned">Returned</option>
        <option value="overdue">Overdue</option>
      </select>

      <button>Create Borrowing</button>
    </section>

    <!-- Borrowing Table -->
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Reader</th>
          <th>Book</th>
          <th>Borrow Date</th>
          <th>Due Date</th>
          <th>Return Date</th>
          <th>Status</th>
          <th>Actions</th>
        </tr>
      </thead>

      <tbody>
        <!-- Borrowing items -->
      </tbody>
    </table>

    <!-- Borrowing Form -->
    <section class="borrowing-form">
      <h2>Borrowing Information</h2>

      <label>Reader</label>
      <select>
        <option value="">Select Reader</option>
      </select>

      <label>Book</label>
      <select>
        <option value="">Select Book</option>
      </select>

      <label>Borrow Date</label>
      <input type="date" />

      <label>Due Date</label>
      <input type="date" />

      <button>Save</button>
      <button>Cancel</button>
    </section>
  </div>
</template>

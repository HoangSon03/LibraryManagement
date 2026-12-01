<template>
  <div class="reader-page">
    <h1>Reader Management</h1>

    <!-- Search and Filter -->
    <section class="toolbar">
      <input type="text" placeholder="Search readers..." />
      <button>Add Reader</button>
    </section>

    <!-- Reader Table -->
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Full Name</th>
          <th>Email</th>
          <th>Phone</th>
          <th>Address</th>
          <th>Actions</th>
        </tr>
      </thead>

      <tbody>
        <!-- Reader items -->
      </tbody>
    </table>

    <!-- Reader Form -->
    <section class="reader-form">
      <h2>Reader Information</h2>

      <input type="text" placeholder="Full name" />
      <input type="email" placeholder="Email" />
      <input type="text" placeholder="Phone number" />
      <input type="text" placeholder="Address" />

      <button>Save</button>
      <button>Cancel</button>
    </section>
  </div>
</template>

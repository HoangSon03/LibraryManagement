<template>
  <div class="dashboard">
    <h1>Dashboard</h1>

    <!-- Statistics -->
    <section class="statistics">
      <div class="stat-card">
        <h3>Total Books:</h3>
        <p>0</p>
      </div>

      <div class="stat-card">
        <h3>Total Readers</h3>
        <p>0</p>
      </div>

      <div class="stat-card">
        <h3>Borrowed Books</h3>
        <p>0</p>
      </div>

      <div class="stat-card">
        <h3>Overdue Books</h3>
        <p>0</p>
      </div>
    </section>

    <!-- Recent Activities -->
    <section class="recent-activities">
      <h2>Recent Activities</h2>

      <table>
        <thead>
          <tr>
            <th>Reader</th>
            <th>Book</th>
            <th>Borrow Date</th>
            <th>Status</th>
          </tr>
        </thead>

        <tbody>
          <!-- Activity items -->
        </tbody>
      </table>
    </section>
  </div>
</template>

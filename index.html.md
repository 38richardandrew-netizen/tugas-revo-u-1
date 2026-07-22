<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Expense & Budget Visualizer</title>
  <link rel="stylesheet" href="css/style.css" />
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
</head>
<body>
  <div class="app-wrapper">

    <!-- HEADER -->
    <header class="app-header">
      <h1 class="app-title">💸 Budget Tracker</h1>
      <button class="btn-icon" id="themeToggle" aria-label="Toggle dark/light mode" title="Toggle theme">
        <span id="themeIcon">🌙</span>
      </button>
    </header>

    <!-- TOTAL BALANCE -->
    <section class="balance-card" aria-label="Total balance">
      <p class="balance-label">Total Balance</p>
      <p class="balance-amount" id="totalBalance">Rp 0</p>
    </section>

    <!-- SPENDING LIMIT -->
    <section class="limit-card">
      <label for="spendingLimit" class="limit-label">⚠️ Spending Limit (Rp)</label>
      <div class="limit-row">
        <input type="number" id="spendingLimit" class="limit-input" placeholder="e.g. 500000" min="0" />
        <button class="btn-secondary" id="setLimitBtn">Set</button>
      </div>
      <p class="limit-status" id="limitStatus"></p>
    </section>

    <!-- ADD TRANSACTION FORM -->
    <section class="card form-card">
      <h2 class="section-title">Add Transaction</h2>
      <form id="transactionForm" novalidate>

        <div class="form-group">
          <label for="itemName">Item Name</label>
          <input type="text" id="itemName" placeholder="e.g. Lunch, Bus fare…" autocomplete="off" />
          <span class="error-msg" id="itemNameError"></span>
        </div>

        <div class="form-group">
          <label for="amount">Amount (Rp)</label>
          <input type="number" id="amount" placeholder="e.g. 25000" min="1" />
          <span class="error-msg" id="amountError"></span>
        </div>

        <div class="form-group">
          <label for="category">Category</label>
          <div class="category-row">
            <select id="category">
              <option value="">-- Select category --</option>
              <option value="Food">🍔 Food</option>
              <option value="Transport">🚌 Transport</option>
              <option value="Fun">🎉 Fun</option>
            </select>
            <button type="button" class="btn-icon btn-add-cat" id="addCategoryBtn" title="Add custom category">＋</button>
          </div>
          <span class="error-msg" id="categoryError"></span>
        </div>

        <button type="submit" class="btn-primary btn-full">Add Transaction</button>
      </form>
    </section>

    <!-- TRANSACTION LIST -->
    <section class="card list-card">
      <div class="list-header">
        <h2 class="section-title">Transactions</h2>
        <div class="sort-row">
          <label for="sortSelect" class="sort-label">Sort by:</label>
          <select id="sortSelect" class="sort-select">
            <option value="date-desc">Newest</option>
            <option value="date-asc">Oldest</option>
            <option value="amount-desc">Amount ↓</option>
            <option value="amount-asc">Amount ↑</option>
            <option value="category">Category</option>
          </select>
        </div>
      </div>
      <ul class="transaction-list" id="transactionList">
        <li class="empty-state" id="emptyState">No transactions yet. Add one above!</li>
      </ul>
    </section>

    <!-- CHART -->
    <section class="card chart-card">
      <h2 class="section-title">Spending by Category</h2>
      <div class="chart-wrapper">
        <canvas id="spendingChart" aria-label="Pie chart of spending by category" role="img"></canvas>
      </div>
      <p class="chart-empty" id="chartEmpty">Add transactions to see the chart.</p>
    </section>

  </div>

  <!-- CUSTOM CATEGORY MODAL -->
  <div class="modal-overlay" id="modalOverlay" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal">
      <h3 class="modal-title" id="modalTitle">Add Custom Category</h3>
      <div class="form-group">
        <label for="customCategoryInput">Category Name</label>
        <input type="text" id="customCategoryInput" placeholder="e.g. Health, Shopping…" maxlength="30" />
        <span class="error-msg" id="customCategoryError"></span>
      </div>
      <div class="modal-actions">
        <button class="btn-secondary" id="modalCancelBtn">Cancel</button>
        <button class="btn-primary" id="modalConfirmBtn">Add</button>
      </div>
    </div>
  </div>

  <script src="js/app.js"></script>
</body>
</html>

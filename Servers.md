# Blockhead Servers

Welcome to the Blockhead Server List. Here you'll find the current status of our servers, last updated on:
<div id="last-updated"></div>

<button onclick="sortTable(0)">Sort by Name 🠕</button>
<button onclick="sortTable(1)">Sort by Status 🠕</button>
<button id="toggle-sort" onclick="toggleSortOrder()">Switch to Z-A</button>

<table id="servers-table">
  <thead>
    <tr>
      <th>SERVER NAME</th>
      <th>SERVER ADDRESS/IP</th>
      <th>SERVER PORT</th>
      <th>WORLD SIZE</th>
      <th>RULES</th>
      <th>STATUS</th>
      <th>PING TIME</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>The Black Swan</td><td>theblackswan.devon.social</td><td>5151</td><td>x1</td><td>Survival</td><td>🔴 Offline</td><td>N/A</td></tr>
<tr><td>The Green Swan</td><td>thegreenswan.devon.social</td><td>5151</td><td>x4</td><td>Expert</td><td>🔴 Offline</td><td>N/A</td></tr>
<tr><td>The Grey Swan</td><td>thegreyswan.devon.social</td><td>5151</td><td>x16</td><td>Survival</td><td>🔴 Offline</td><td>N/A</td></tr>
  </tbody>
</table>

<script>
  let sortOrder = 'asc';

  function sortTable(n) {
    const table = document.getElementById("servers-table");
    let rows = Array.prototype.slice.call(table.tBodies[0].rows);

    rows.sort((a, b) => {
      let x = a.cells[n].innerText.toLowerCase();
      let y = b.cells[n].innerText.toLowerCase();
      if (x < y) { return sortOrder==='asc' ? -1 : 1; }
      if (x > y) { return sortOrder==='asc' ? 1 : -1; }
      return 0;
    });

    rows.forEach(row => table.tBodies[0].appendChild(row));
  }

  function toggleSortOrder() {
    sortOrder = sortOrder === 'asc' ? 'desc' : 'asc';
    document.getElementById('toggle-sort').innerText = sortOrder === 'asc' ? 'Switch to Z-A' : 'Switch to A-Z';
  }

  const lastUpdatedUTC = "Saturday, the 18th day of January 2025 at 03:56:16 UTC";
  const lastUpdatedDate = new Date(lastUpdatedUTC + ' UTC');
  document.getElementById('last-updated').innerText = lastUpdatedDate.toLocaleString();
</script>

<style>
  table {
    width: 100%;
    border-collapse: collapse;
  }
  th, td {
    border: 1px solid #ddd;
    padding: 8px;
    text-align: left;
  }
  th {
    background-color: #f2f2f2;
  }
  tr:nth-child(even) {
    background-color: #f9f9f9;
  }
  tr:hover {
    background-color: #f1f1f1;
  }
</style>
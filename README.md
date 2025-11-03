<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Product List Filter Demo</title>
  <style>
    body { font-family: sans-serif; padding: 20px; }
    select { margin: 10px 0; padding: 6px; width: 200px; }
    table { margin-top: 20px; width: 100%; border-collapse: collapse; }
    th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
    th { background: #f4f4f4; }
  </style>
</head>
<body>

  <h1>Product Catalog</h1>

  <label for="categorySelect">Filter by category:</label>
  <select id="categorySelect">
    <option value="All">All</option>
    <option value="Electronics">Electronics</option>
    <option value="Clothing">Clothing</option>
    <option value="Books">Books</option>
  </select>

  <table id="productTable">
    <thead>
      <tr><th>Name</th><th>Category</th><th>Price</th></tr>
    </thead>
    <tbody>
      <!-- rows will be dynamically inserted -->
    </tbody>
  </table>

  <script>
    // Example product data
    const products = [
      { name: "Smartphone",  category: "Electronics", price: 699 },
      { name: "Laptop",      category: "Electronics", price: 1299 },
      { name: "T-Shirt",     category: "Clothing",    price: 29   },
      { name: "Jeans",       category: "Clothing",    price: 59   },
      { name: "Novel Book",  category: "Books",       price: 19   },
      { name: "Cookbook",    category: "Books",       price: 25   }
    ];

    const selectEl = document.getElementById('categorySelect');
    const tbody    = document.querySelector('#productTable tbody');

    // Function to render table rows based on a list
    function renderList(list) {
      tbody.innerHTML = '';  // clear existing rows
      list.forEach(prod => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${prod.name}</td>
          <td>${prod.category}</td>
          <td>$${prod.price.toFixed(2)}</td>
        `;
        tbody.appendChild(tr);
      });
    }

    // Function to handle filter change
    function handleFilterChange() {
      const selected = selectEl.value;
      if (selected === 'All') {
        renderList(products);
      } else {
        const filtered = products.filter(prod => prod.category === selected);
        renderList(filtered);
      }
    }

    // Attach event listener
    selectEl.addEventListener('change', handleFilterChange);

    // Initial render
    renderList(products);
  </script>

</body>
</html>

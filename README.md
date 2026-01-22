# creative-quote-calcultor
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cloud-Ready Quote Calculator</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
<style>
  body { font-family: Arial, sans-serif; margin: 20px; }
  label { display: block; margin-top: 10px; }
  input, select { padding: 5px; margin-top: 5px; width: 220px; }
  button { margin-top: 15px; padding: 10px 15px; }
  table { margin-top: 15px; border-collapse: collapse; width: 100%; }
  table, th, td { border: 1px solid #ccc; }
  th, td { padding: 8px; text-align: center; }
  #result { margin-top: 20px; font-weight: bold; }
</style>
</head>
<body>
<h2>Cloud-Ready Quote Calculator</h2>

<label>Unit of Measurement:</label>
<select id="unit">
  <option value="m">Meters (m)</option>
  <option value="cm">Centimeters (cm)</option>
  <option value="mm">Millimeters (mm)</option>
  <option value="ft">Feet (ft)</option>
</select>

<label>Product Type:</label>
<select id="product">
  <option value="laminate">Laminate Flooring</option>
  <option value="carpet">Carpet</option>
  <option value="pvc">PVC Cladding</option>
  <option value="acoustic">Acoustic Panel</option>
  <option value="splashback">Splashback Panel</option>
  <option value="bamboo">Bamboo Charcoal Panel</option>
</select>

<label>Length:</label>
<input type="number" id="length" step="0.01" />

<label>Width:</label>
<input type="number" id="width" step="0.01" />

<label>Height (for panels/cladding):</label>
<input type="number" id="height" step="0.01" />

<label>Unit Price (£ per m² or per panel):</label>
<input type="number" id="price" step="0.01" />

<div id="underlay-section" style="display:none;">
  <label>Underlay Price (£/m²):</label>
  <input type="number" id="underlay" step="0.01" />
</div>

<label>Wastage % (for flooring):</label>
<input type="number" id="wastage" step="0.01" value="5" />

<button onclick="addItem()">Add Item to Quote</button>
<button onclick="exportPDF()">Export Quote as PDF</button>

<table id="quoteTable">
  <thead>
    <tr>
      <th>Product</th>
      <th>Dimensions</th>
      <th>Quantity</th>
      <th>Price (£)</th>
      <th>Underlay (£)</th>
      <th>Total (£)</th>
    </tr>
  </thead>
  <tbody></tbody>
</table>

<div id="result"></div>

<script>
const productSelect = document.getElementById('product');
const underlaySection = document.getElementById('underlay-section');

productSelect.addEventListener('change', function() {
  if (productSelect.value === 'laminate' || productSelect.value === 'carpet') {
    underlaySection.style.display = 'block';
  } else {
    underlaySection.style.display = 'none';
  }
});

function convertToMeters(value, unit) {
  switch(unit) {
    case 'm': return value;
    case 'cm': return value / 100;
    case 'mm': return value / 1000;
    case 'ft': return value * 0.3048;
    default: return value;
  }
}

let grandTotal = 0;

function addItem() {
  const product = document.getElementById('product').value;
  const length = parseFloat(document.getElementById('length').value);
  const width = parseFloat(document.getElementById('width').value);
  const height = parseFloat(document.getElementById('height').value);
  const price = parseFloat(document.getElementById('price').value);
  const underlayPrice = parseFloat(document.getElementById('underlay').value) || 0;
  const wastage = parseFloat(document.getElementById('wastage').value)/100;
  const unit = document.getElementById('unit').value;

  if (!length || !width || !price || ((product !== 'laminate' && product !== 'carpet') && !height)) {
    alert('Please enter all required fields.');
    return;
  }

  const lenM = convertToMeters(length, unit);
  const widM = convertToMeters(width, unit);
  const heiM = convertToMeters(height, unit);

  let quantity = 0;
  let totalCost = 0;
  let underlayCost = 0;
  let dims = '';

  switch(product) {
    case 'laminate':
    case 'carpet':
      const area = lenM * widM;
      quantity = area * (1 + wastage);
      totalCost = quantity * price;
      underlayCost = quantity * underlayPrice;
      totalCost += underlayCost;
      dims = `${length} x ${width} ${unit}`;
      break;

    case 'pvc':
      const panelWidth = 0.25;
      const panelsNeeded = Math.ceil(widM / panelWidth);
      const trimsNeeded = 2;
      quantity = panelsNeeded + trimsNeeded;
      totalCost = quantity * price;
      dims = `${height} x ${width} ${unit}`;
      break;

    case 'acoustic':
      const acousticWidth = 0.6;
      quantity = Math.ceil(widM / acousticWidth);
      totalCost = quantity * price;
      dims = `${height} x ${width} ${unit}`;
      break;

    case 'splashback':
      const splashWidth = 1.2;
      quantity = Math.ceil(widM / splashWidth);
      totalCost = quantity * price;
      dims = `${height} x ${width} ${unit}`;
      break;

    case 'bamboo':
      const bambooWidth = 1.2;
      quantity = Math.ceil(widM / bambooWidth);
      totalCost = quantity * price;
      dims = `${height} x ${width} ${unit}`;
      break;
  }

  const tbody = document.querySelector('#quoteTable tbody');
  const row = document.createElement('tr');
  row.innerHTML = `
    <td>${product}</td>
    <td>${dims}</td>
    <td>${quantity.toFixed(2)}</td>
    <td>${price.toFixed(2)}</td>
    <td>${underlayCost.toFixed(2)}</td>
    <td>${totalCost.toFixed(2)}</td>
  `;
  tbody.appendChild(row);

  grandTotal += totalCost;
  document.getElementById('result').innerHTML = `Grand Total: £${grandTotal.toFixed(2)}`;
}

function exportPDF() {
  const element = document.body;
  html2pdf().from(element).set({
    margin: 0.5,
    filename: 'Quote.pdf',
    html2canvas: { scale: 2 },
    jsPDF: { unit: 'in', format: 'a4', orientation: 'portrait' }
  }).save();
}
</script>
</body>
</html>

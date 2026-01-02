<table>
  <thead>
    <tr style="background-color: #f0f0f0;">
      <th>ID</th>
      <th>Title</th>
      <th>Description</th>
      <th>Environment</th>
      <th>Preconditions</th>
      <th>Test Data</th>
      <th>Steps to Reproduce</th>
      <th>Expected Result</th>
      <th>Actual Result</th>
      <th>Priority</th>
      <th>Severity</th>
      <th>TestCase</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #fce4ec; font-weight: bold;">
    </tr>
    <tr>
      <td>BCRT01-01</td>
      <td>Negative quantity input results in product removal without error</td>
      <td>Quantity field on the shopping cart page accepts negative values instead of returning a validation error. </td>
      <td>Windows 11 Pro - Google Chrome</td>
      <td>1. Website is opened: <a href="https://demo.opencart.com/">demo.opencart.com</a><br>2. User is on the "Shopping Cart" page<br>3. Product "MacBook" is present in the cart</td>
      <td>Payload: "-1" (Boundary negative value), "-1942" (Random negative value)</td>
      <td>1. Set product's quantity to a negative value<br>2. Click "Update" icon</td>
      <td>An error message is returned (e.g., "Product quantity cannot be negative")</td>
      <td>Product quantity is updated to "0", therefore the product is removed from the cart without any warning or error.</td>
      <td>Major</td>
      <td>Medium</td>
      <td>CRT01-05</td>
    </tr>
    <tr>
      <td>BCRT01-02</td>
      <td>Non-numeric quantity input results in product removal without error</td>
      <td>Quantity field on the shopping cart page accepts letters and symbols instead of returning a validation error.</td>
      <td>Windows 11 Pro - Google Chrome</td>
      <td>1. Website is opened: <a href="https://demo.opencart.com/">demo.opencart.com</a><br>2. User is on the "Shopping Cart" page<br>3. Product "MacBook" is present in the cart</td>
      <td>Payload: "asdfawd", "@$!%", "#$2321"</td>
      <td>1. Set product's quantity to a non-numeric value<br>2. Click "Update" icon</td>
      <td>An error message is returned (e.g., "Product quantity can't contain non-numeric values")</td>
      <td>Product quantity is updated to "0", therefore the product is removed from the cart without any warning or error.</td>
      <td>Major</td>
      <td>Medium</td>
      <td>CRT01-06</td>
    </tr>
  </tbody>
</table>

## Attachments
### BCRT01-01:
[Logs](https://github.com/user-attachments/files/24393685/NegativeBug.log) <br>
[Video](https://github.com/user-attachments/assets/9193477a-b754-4e5e-822b-848ff3de45ad)
### BCRT01-01:
[Logs](https://github.com/user-attachments/files/24393695/InvalidBug.log) <br>
[Video](https://github.com/user-attachments/assets/5dd84aae-78dd-4c8e-831a-69f51598453e)
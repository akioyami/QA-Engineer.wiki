> Global precondition: Website is opened - https://demo.opencart.com/en-gb?route=common/home
<table>
  <thead>
    <tr style="background-color: #f0f0f0;">
      <th>ID</th>
      <th>Title</th>
      <th>Preconditions</th>
      <th>Test Data</th>
      <th>Steps</th>
      <th>Expected Result</th>
      <th>Status</th>
      <th>Evidence</th>
      <th>Defect</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #fdf2e9; font-weight: bold;">
      <td colspan="9" style="padding: 10px;">Positive testing scenarios</td>
    </tr>
    <tr>
      <td>CRT01-01</td>
      <td>Adding product to the cart process is successful</td>
      <td>1. User is unauthorized<br>2. User is located on the Home/Product page</td>
      <td>Product: "MacBook"</td>
      <td>1. Add product to the cart by pressing "Add to Cart" button</td>
      <td>1. Cart has been updated with a chosen product<br>2. Quantity is set to 1 and the price is correct</td>
      <td>Passed</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>CRT01-02</td>
      <td>Notification is displayed upon adding product to the cart</td>
      <td>1. User is unauthorized<br>2. User is located on the Home/Product page</td>
      <td>Product: "iPhone"</td>
      <td>1. Add product to the cart by pressing "Add to Cart" button</td>
      <td>Pop-up message saying "Success: You have added iPhone to your shopping cart!" has been displayed</td>
      <td>Passed</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>CRT01-03</td>
      <td>The cart updates immediately without refreshing the page</td>
      <td>1. User is unauthorized<br>2. User is located on the Home/Product page</td>
      <td>Product: "MacBook"</td>
      <td>1. Add product to the cart by pressing "Add to Cart" button</td>
      <td>The cart has been updated without the page being refreshed</td>
      <td>Passed</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>CRT01-04</td>
      <td>Successful decrease/increase of product quantity in the cart</td>
      <td>1. User is unauthorized<br>2. User is located on the "Shopping Cart" page<br>3. Product is added to the cart</td>
      <td>Product: "iPhone"</td>
      <td>1. Set product's quantity to "3"<br>2. Set product's quantity to "2"</td>
      <td>Quantity has been successfully updated, and the original price has been multiplied by the chosen quantity</td>
      <td>Passed</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr style="background-color: #fdf2e9; font-weight: bold;">
      <td colspan="9" style="padding: 10px;">Negative testing scenarios</td>
    </tr>
    <tr>
      <td>CRT01-05</td>
      <td>Negative value in the quantity field returns an error</td>
      <td>1. User is unauthorized<br>2. User is located on the "Shopping Cart" page<br>3. Product is added to the cart</td>
      <td>Product: "MacBook"</td>
      <td>1. Set quantity to a boundary negative number ("-1") <br>2. Set quantity to a random negative number ("-1942") <br>3. Set quantity to "0"</td>
      <td>System prevents adding a negative quantity. Error message is returned. Product is removed if set to 0.</td>
      <td>Failed</td>
      <td>—</td>
      <td><a href="https://github.com/akioyami/QA-Engineer/wiki/Bug_Report_opencart">BCRT01-01</a></td>
    </tr>
    <tr>
      <td>CRT01-06</td>
      <td>Quantity field containing invalid value returns an error</td>
      <td>1. User is unauthorized<br>2. User is located on the "Shopping Cart" page<br>3. Product is added to the cart</td>
      <td>Product: "MacBook"</td>
      <td>1. Set quantity to "asdfawd"<br>2. Set quantity to "@$!%"<br>3. Set quantity to "#$2321"</td>
      <td>System prevents adding an invalid quantity. Error message is returned.</td>
      <td>Failed</td>
      <td>—</td>
      <td><a href="https://github.com/akioyami/QA-Engineer/wiki/Bug_Report_opencart">BCRT01-02</a></td>
    </tr>
  </tbody>
</table>
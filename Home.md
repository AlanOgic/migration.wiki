## **BEFORE** Import Sale Order Lines, (or both SO & SOLines at once):

### 1. To import directly with status as 'sale orders' (no 'quote' step)
Activate dev mode <br>
settings -> technical -> Actions -> user-defined defaults <br>
create : Status(sale.order) = "sale" <br>

### 2. Required fields SO (model:field_name = Field Label)
sale.order:Company_id = Company <br>
sale.order:create_date = Creation Date <br>
sale.order:name = Order Reference <br>
sale.order:partner_id = Customer <br>
sale.order:state = Status <br>

### 3. Required fields Sale Order lines
sale.order.line:customer_lead = Lead Time <br>
sale.order.line:name = Description <br>
sale.order.line:order_id = Order Reference <br>
sale.order.line:price_unit = Unit Price <br>
sale.order.line:product_uom_qty = Quantity <br>


### 4. NON NULL fields
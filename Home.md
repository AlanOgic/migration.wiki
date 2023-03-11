## **BEFORE** Import Sale Order Lines, (or both SO & SOLines at once):

I found in the PG_SQL to create the table : sales order line <br>
`COMMENT ON CONSTRAINT sale_order_line_accountable_required_fields ON sale_order_line IS 'CHECK(display_type IS NOT NULL OR (product_id IS NOT NULL AND product_uom IS NOT NULL))';
 
COMMENT ON CONSTRAINT sale_order_line_non_accountable_null_fields ON sale_order_line IS 'CHECK(display_type IS NULL OR (product_id IS NULL AND price_unit = 0 AND product_uom_qty = 0 AND product_uom IS NULL AND customer_lead = 0))';`

### 1. To import directly with status as 'sale orders' (no 'quote' step)
Activate dev mode <br>
settings -> technical -> Actions -> user-defined defaults <br>
create : Status(sale.order) = "sale" <br><br>
I found in the PG_SQL to create the table : sales order line <br>
`COMMENT ON CONSTRAINT sale_order_line_accountable_required_fields ON sale_order_line IS 'CHECK(display_type IS NOT NULL OR (product_id IS NOT NULL AND product_uom IS NOT NULL))';
 
COMMENT ON CONSTRAINT sale_order_line_non_accountable_null_fields ON sale_order_line IS 'CHECK(display_type IS NULL OR (product_id IS NULL AND price_unit = 0 AND product_uom_qty = 0 AND product_uom IS NULL AND customer_lead = 0))';` <br>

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
Welcome to the migration wiki!
# **BEFORE** Import Sale Order Lines, (or both SO & SOLines at once):

## 1. To import directly with status as 'sale orders' (no 'quote' step)
### Activate dev mode 
### settings -> technical -> Actions -> user-defined defaults  
### create : Status(sale.order) = "sale"

## 2. Required fields SO (model:field_name = Field Label)
### sale.order:Company_id = Company
### sale.order:create_date = Creation Date 
### sale.order:name = Order Reference
### sale.order:partner_id = Customer
### sale.order:state = Status 

## 3. Required fields Sale Order lines
### sale.order.line:customer_lead = Lead Time
### sale.order.line:name = Description
### sale.order.line:order_id = Order Reference
### sale.order.line:price_unit = Unit Price
### sale.order.line:product_uom_qty = Quantity


## 4. NON NULL fields
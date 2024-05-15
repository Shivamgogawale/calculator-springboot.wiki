## SQL Naming Conventions

### Consistency:
  > Apply naming conventions consistently across all database objects, including tables, columns, primary and foreign keys, stored procedures, functions, and views.

   **Example**:

   - `employee`
   - `employee_id`
   - `department`
   - `calculate_salary_bonus`
   - `employee_view`

### Start with a Letter:
   > Names should always begin with a letter, not a number or special character.

  **Example**:
   - `customer`
   - `customer_id`
   - `order`
   - `order_date`

### No Underscore at the End:
  > Avoid ending names with an underscore for improved readability.

 ** Example**:
   - `product`
   - `product_id`
   - `product_name`

### Alphanumeric Characters Only:
  > Limit names to letters, numbers, and underscores. Avoid special characters or spaces.

   **Example**:
   - `product_category`
   - `product_price`
   - `order_quantity`

### Lowercase for Column and Table Names:
   
   > Use lowercase letters for column and table names.
   > Separate words with underscores for better readability.

   **Example**:
   - `employee`
   - `employee_id`
   - `first_name`
   - `last_name`

### Avoid Multiple Consecutive Underscores:
   > Minimize the use of consecutive underscores to enhance readability.

   **Example**:
   - `employee`
   - `employee_id`
   - `department`
   - `department_id`

### Use Singular Nouns for Table Names:
   > Table names should use singular nouns to represent individual entities.

   **Example**:
   - `employee`
   - `employee_id`
   - `department`
   - `department_id`

### Be Descriptive:
   > Choose descriptive and meaningful names that accurately reflect the purpose or content of the database object.

   **Example**:
   - `order_status`
   - `customer_address`
   - `product_category`

### Abbreviate Thoughtfully:
   > If abbreviations are necessary, use commonly accepted abbreviations that are easily understandable.

   **Example**:
   - `qty` for quantity
   - `addr` for address

### Avoid Reserved Words:
   > Avoid using SQL reserved words as names for tables, columns, or other objects.

   **Example**:
   - Avoid using `SELECT`, `INSERT`, `UPDATE`, etc. as table or column names.


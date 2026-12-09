# Sample ETL source data

These are small raw CSV files for practicing an ETL pipeline.

## Files
- customers_raw.csv: customer details
- orders_raw.csv: customer orders
- products_raw.csv: product catalogue

## Suggested ETL practice
1. Extract all three CSV files from your source storage.
2. Transform:
   - Remove duplicate customer and order rows.
   - Trim whitespace from city names.
   - Standardize status/payment_status values (for example, Active/Inactive and Paid/Pending/Cancelled).
   - Normalize dates to YYYY-MM-DD.
   - Handle blank email, signup_date, and order_date values.
   - Validate that quantity is greater than 0 and unit_price is not negative.
   - Flag or quarantine orders whose customer_id is not present in customers.
3. Load clean records into your target/customer storage.

The files intentionally contain a few data-quality issues. Keep the raw files unchanged and write cleaned output to a separate target location.
All records are fictional sample data.

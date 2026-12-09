# Sauce Demo Test Project

Manual black-box testing of the Swag Labs web shop (https://www.saucedemo.com).

- Modules: Login, Product Sorting, Shopping Cart, Checkout
- 23 test cases: equivalence classes, boundary values, decision table,
  state-based, error guessing
- Result: 18 passed, 4 failed, 1 blocked (pass rate 78.3%)
- 5 defects found (3 Major, 2 Minor), for example an order can be
  completed with an empty cart and the zip code accepts special characters
- Environment: Windows 11 25H2, Chrome 158

## Files
- TestCase_ExecutionRecord_DefectReport.xlsx: test cases, execution records, defect report
- postman/: Postman collections for API tests of a weather web service

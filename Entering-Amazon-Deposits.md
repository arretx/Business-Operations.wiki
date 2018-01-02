All Amazon sales accumulate in the Seller Central account.  If the balance is positive, a deposit is made into the business checking account to zero it out.  If the balance is negative, a charge is applied to the business checking account.

## Creating a Sale for Deposits

### Verify Deposit Amount

1.  Login to Seller Central.
2.  Click the _View Payments Summary_ link in the Payments Summary widget on the upper right hand corner of the dashboard.  
3.  Click the _Previous_ link next to the date range drop-down list under the heading **Your Statement For:** until you find the dollar amount that matches the deposit downloaded in Quickbooks.  
4.  Copy the ACH Trace ID into the clipboard.  

### Enter Deposit into Quickbooks

We don't inventory Amazon items in Quickbooks.  We keep track of the inventory on Amazon and we utilize Inventory Lab <http://inventorylab.com> to monitor sales.  Often, Amazon items are purchased in bulk, and determining the cost per unit would be too time consuming to be profitable.  So when product is purchased it is purchased the using a single non-inventory item that posts to the main COGS account.  When we receive a deposit, we simply create a sales receipt using the Amazon Items product.

1.  In Quickbooks, create a new Sales Receipt  
2.  Choose Amazon Sales for the customer.  
3.  Set the Sale Receipt date to the same date as the bank deposit.
4.  Set the Deposit To so it reflects the correct account.
5.  In the Product/Service line number 1, add the item **Amazon Items**.
6.  Enter QTY 1 and set the rate to the amount of the deposit.
7.  Set the Class to SIFY.
8.  Click Save.

### Match the Deposit in the Banking Tab in Quickbooks

1.  Return to the Banking Tab in Quickbooks.
2.  Find the deposit that was downloaded from the bank.  It should now have a green **MATCH** in the Category Or Match column.  If it doesn't, you screwed up.
3.  Click the Match link on the right.

## Negative Deposits (Charges)

1.  Select the transaction in Banking.
2.  Set the Class to SIFY.
3.  Change the Category to Amazon Income.  This will place a negative entry on the income category / account.
4.  Save
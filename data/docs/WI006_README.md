# WI006 - Regional Customer Account Management and Data Import

## Scope & Target Object
- **Object:** `Account`
- **Imported Records:** 3 regional customer accounts (`RG-3001`, `RG-3002`, `RG-3003`)

## Field Mapping
| CSV Column | Salesforce Account Field | Notes |
|---|---|---|
| `Name` | `Name` (Account Name) | Regional customer name |
| `AccountNumber` | `AccountNumber` | Unique regional identifier (`RG-3001` to `RG-3003`) |
| `Type` | `Type` | `Customer - Direct` |
| `Industry` | `Industry` | `Manufacturing` |
| `Phone` | `Phone` | Regional contact number |
| `BillingCity` | `BillingCity` | Standard Billing Address city (`Ahmedabad`, `Pune`, `Bengaluru`) |
| `ShippingCity` | `ShippingCity` | Standard Shipping Address city (`Sanand`, `Chakan`, `Hosur`) |
| `Website` | `Website` | Customer domain URL |

## Address Field Usage
Standard `BillingCity` and `ShippingCity` fields on `Account` are used instead of custom city fields so standard Salesforce address handling and reporting remain consistent.

## Reconciliation Summary
- Imported regional customer accounts (`RG-3001`, `RG-3002`, `RG-3003`) and verified in `Account` records.
- Reconciled against exported `WI006 - Regional Customer Accounts` report.

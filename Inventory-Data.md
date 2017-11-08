# Link
http://quickstats.nass.usda.gov/results/84B2BF02-690C-3C71-850C-9DCFE381DE88

# Instructions
1. Go to https://quickstats.nass.usda.gov.
1. Select the following:

Field | Value
------|------
Sector | `ANIMALS & PROUCTS`
Group | `LIVESTOCK`
Commodity | `CATTLE` and `SHEEP`
Category | `INVENTORY`
Data Item | `CATTLE, INCL CALVES - INVENTORY` and `SHEEP, INCL LAMBS - INVENTORY`
Domain | `TOTAL`
Geographic Level | `STATE`
State | `COLORADO`, `IDAHO`, `MONTANA`, `OREGON`, `WASHINGTON`, `WYOMING`
Year | `1988` &ndash; Current

3. Click Get Data.
4. Click Spreadsheet to download the data.
5. Open the file in Excel.
6. Delete all columns except: Program, Year, Period, State, Commodity, Data Item, Value.
7. Format the value column as a number with no decimal places or thousands separators.
8. Save.
9. Import.

# Schema

Column | Type 
-------|------
program | enum('CENSUS', 'SURVEY')
year | year(4)
period | tinytext
state | tinytext
commodity | tinytext
data_item | tinytext
value | int(11)

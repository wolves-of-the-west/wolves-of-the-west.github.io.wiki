# Link
http://quickstats.nass.usda.gov/results/B2FEC19B-4DA9-33FD-955B-DBB71DE16A7E

# Instructions
1. Go to https://quickstats.nass.usda.gov.
1. Select the following:

Field | Value
------|------
Sector | `ANIMALS & PROUCTS`
Group | `LIVESTOCK`
Commodity | `CATTLE` and `SHEEP`
Category | `INVENTORY`, `CALF CROP`, `LAMB CROP`
Data Item | `CATTLE, INCL CALVES - INVENTORY`, `SHEEP, INCL LAMBS - INVENTORY`, `CATTLE - CALF CROP, MEASURED IN HEAD`, `SHEEP - LAMB CROP, MEASURED IN HEAD`
Domain | `TOTAL`, `INVENTORY OF CATTLE, INCL CALVES`, `INVENTORY OF SHEEP, INCL LAMBS`
Geographic Level | `STATE`
State | `COLORADO`, `IDAHO`, `MONTANA`, `OREGON`, `WASHINGTON`, `WYOMING`
Year | `1988` &ndash; Current
Period Type | `ANNUAL`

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

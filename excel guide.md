absolute references ($) make formulas easy to copy without breaking your links.

The CONCATENATE function joins multiple values together into one string:
=CONCATENATE("text1", "text2", "text3")

Use PROPER to standardize customer names and TRIM to remove leading, trailing, and repeated spaces from notes.
=PROPER(text)
Use PROPER to convert text to standard title case.

=TRIM(text)
Use TRIM to remove extra spaces from text while keeping single spaces between words.

LEFT extracts a set number of characters from the start of a text string:

=LEFT(text, num_chars)

text – the cell containing the text you want to extract from
num_chars – how many characters to take from the left

The IF function lets you add conditional logic to your spreadsheets. It checks a condition and returns one value if true, another if false:

=IF(logical_test, value_if_true, value_if_false)

DATEDIF returns the difference between two dates.
Syntax:
=DATEDIF(start_date, end_date, unit)
Unit can be "D" for days, "M" for months, or "Y" for years.

VLOOKUP searches for a value in the first column of a table, then returns a value from another column in the same row.

The syntax of VLOOKUP looks like this:

=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
you should use an exact match (FALSE).
Use VLOOKUP with approximate match (TRUE) so each weight picks the highest tier that is less than or equal to the weight.


XLOOKUP searches for a value in one column and returns a value from a different column in the same row.

The three required arguments are:

=XLOOKUP(lookup_value, lookup_array, return_array)

lookup_value: the value you want to find (a product code, a name, an ID, etc.)
lookup_array: the column to search in
return_array: the column to return a value from

Sometimes the value you want is to the left of the value you have. VLOOKUP cannot return left, but XLOOKUP can.

=XLOOKUP(lookup_value, lookup_array, return_array, "if_not_found")

nested XLOOKUP
=XLOOKUP(row_lookup, row_range, XLOOKUP(col_lookup, col_headers, data_range))

VLOOKUP searches down a column to find a match. HLOOKUP does the same thing, but searches across a row instead. It's the right tool when your reference data is laid out in rows rather than columns.

HLOOKUP syntax:

=HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])

lookup_value: the quarter name to search for
table_array: the range that contains both the header row and the values row
row_index_num: which row within the table to return a value from (1 = first row, 2 = second row)
range_lookup: use FALSE for an exact match

MATCH searches a single row or column for a value and returns its position as a number, not the value itself. 
=MATCH(lookup_value, lookup_array, [match_type])
On its own INDEX is handy when you already know a position. Its real power shows up when you pair it with MATCH, which finds a position for you. Together, INDEX and MATCH can look up values in any direction, including to the left, which is something VLOOKUP cannot do.
syntax: =INDEX(array, row_num, [column_num])

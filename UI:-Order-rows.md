## UI: Reordering Rows

To reorder rows via drag and drop.

### Table

This needs to have an `order` column of type `int`.

### Code

#### Table::generate method

Add `"order" => true,` and `"rel_table" => "the_table",` to the `Table::generate` method's `$options` array.

Next add a field to the `$rows` called `id` for the `row_id`.

Query: Make sure your `info` method as an `order_by` key for your **order** column.
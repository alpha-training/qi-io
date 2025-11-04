# qi-io

`qi-io` is the input/output module for the **qi** kdb+ helper library.  

It provides fast, schema-aware CSV loading (including `.gz`), file previewing,  
chunked/streaming reads for large datasets, basic validation, and simple CSV export.

## Preview
	q).io.preview`:data/trade.csv			/ Show the number of rows as set in \c
	q).io.preview`:data/large.csv.gz		/ Works for .gz
	q).io.preview(`:data/large.csv; 50)		/ preview first 50 rows
	
## Import

	q).io.import`:data/trades.csv			          / load full CSV
	q).io.import`data/trade.csv.gz		              / auto-detects gzip

We may want to load large files in chunks:

	q)quote:.io.import(`:data/quotes.csv.gz;(1#`chunkSize)!1#10000)    / options as a dict
	q)bars:.io.import(`:data/bars.csv.gz;"chunkSize=10000")           / options as "key1=value1 .." 
	
`.io.import` will automatically try and infer the types, but this is not an exact science. To specify types you can do

	.io.import(`:path/to/file.csv.gz;"types=PSIJJFF* header=1")

## Options

These options can be found in the config map `.io.cfg`

 Option        | Description 
|-------------|------
types | single character [types](https://code.kx.com/q/basics/datatypes/). A * means do not cast (leave as string)
| header | 0 or 1. Signifies if the first row is the table header
| infer | 0 or 1. 1 by default unless `types` option is provided
| useCols | e.g. `.io.import(filePath;"header=1 useCols=time,sym,size,price")`
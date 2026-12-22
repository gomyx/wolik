# wolik

CSV schema validator: wolik holds a spreadsheet export to a written contract and names the exact cell that breaks it.

## Writing a contract

A contract is a short text file kept beside the data:

```
column  sku        text     required unique  pattern=[A-Z]{3}[0-9]{4}
column  price      decimal  required         min=0
column  currency   enum     required         values=EUR,USD,INR
column  discontinued  bool  optional
rule    price > 0 when discontinued = false
```

Columns are matched by header name, so reordering them in Excel does no harm. Unlisted columns are tolerated unless you pass `--closed`.

## Running

```sh
pipx install ./wolik
wolik products.csv --contract products.wolik
```

```
products.csv:14:price: "12,50" is not a decimal (comma used as separator?)
products.csv:88:sku: "ABC0042" already used on line 12
products.csv:203:currency: "usd" not in EUR, USD, INR
3 problems in 5120 rows
```

Line numbers refer to the physical file, which stays correct even when a quoted field contains line breaks.

## Dialect detection and its traps

Before validating, wolik inspects the first 200 rows to decide on a delimiter and quote character. It then prints its decision on standard error so a wrong guess is visible. Override with `--delim ';'` for exports from locales that reserve the comma for decimals.

Three problems are reported as file level errors because no cell can be blamed for them:

- A byte order mark glued to the first header name.
- Rows with more or fewer fields than the header.
- Bytes that are not valid in the declared encoding.

## Options

| Option | What happens |
|---|---|
| `--max-errors 50` | stop reading once fifty problems are collected |
| `--encoding cp1252` | decode legacy Windows exports |
| `--rejects bad.csv` | copy failing rows to a second file |
| `--summary` | count problems per column instead of listing them |
| `--infer` | print a starter contract guessed from the data |

`--infer` is a starting point only. It will happily conclude that a column of zip codes is an integer, and you should change that to `text` before leading zeros disappear somewhere downstream.

## Use from a pipeline

Status 0 means the file honoured the contract, 1 means it did not, and 2 means the contract itself could not be understood. Keeping the last two apart lets a nightly job page the data team for bad data and the developer for a bad rule.

## Performance

Rows are streamed. The `unique` constraint is the exception, since it must remember every value it has seen; on a column of ten million short identifiers that costs close to a gigabyte. Pass `--approx-unique` to use a Bloom filter instead, accepting that roughly one in a million reports may be a false alarm.

## Deliberate omissions

wolik never edits the input. Silent repair of money columns is how a price of 1.250 turns into 1250, and a human should make that call.

It also refuses to guess the meaning of an empty cell: blank is blank, and a column marked `required` rejects it regardless of what the upstream system intended.

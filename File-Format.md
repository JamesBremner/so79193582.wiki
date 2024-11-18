A grid problem can be read from a space delimited text file with the format

## the grid

All lines must have same number of columns 

|column | data type | description
|---|---|---|
0 | char | 'r' row definition
1-colCount | char | 'L' or 'r' cell type

## start, finish

|column | data type | description
|---|---|---|
0 | char | 's' for start definition, 'f' for finish
1 | int | row zero based
2 | int | col zero based
3 | char | 't' or 'r' or 'b' or 'l'

# Example

```
r L -
r - L
s 0 0 l
f 1 1 r
```
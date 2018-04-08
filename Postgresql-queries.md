### list all elements from table
`select * from mytable;`
### list the different entries for a column
`select mycolumn from mytable group by mycolumn;`
### count elements with a specific value
`select count(*) from mytable where (mycolumn='myvalue');`
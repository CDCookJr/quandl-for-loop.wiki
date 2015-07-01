The objective is to import daily stock prices from the Quandl database to R in order to perform further analysis.

quandl.com is an online database with many free and paid data repositories. I have a key to the Quandl databases which enables API calls to pull data from their servers.

In this case, about 50 ticker symbols are involved with 5 x 43 data frame for each symbol. A single API call from R to Quandl with one ticker returns a 5 x 43 data frame. The date range for prices of the set of 50 tickers is the same for each ticker.

In order to collect the data for 50 tickers, I believe a loop is the best method to complete the task of importing daily price data.

The code for the working Quandl data call is here. This call returns daily AAPL pricing data for the date range specified.
```
temp.table<-Quandl("GOOG/NASDAQ_AAPL", collapse="daily", start_date="2011-03-29", end_date="2011-05-29", authcode=“**my_auth_code**”)
```

I have attempted to write a loop to collect the daily pricing data for my selected 50 tickers, however the format of the returned data is different that what I would like. Keep in mind:
* I have searched stack overflow and similar for answers. There probably was an answer but I was unable to understand it.
* I know about the idea of vectorized operations for loops and other manipulations. I am unsure how to exactly apply that idea in this example.
* The data size in question is smaller so a working loop is good and efficient working loop is better
* I probably have a misunderstanding about loops, R, vectorized operations that holds me back from completing this loop. Hopefully this misunderstanding will get cleared up.

The steps completed this far are as follows:

Get a vector of 50 stock symbols. TICK.S is the name of the vector. `NASDAQ_FUNC` is the first ticker in the list.

Write a function named Quandl_Call_G to do the API call.
 
``` 
Quandl_Call_G<-function(i){
  temp.table<-Quandl(paste("GOOG/", (i),sep=""), collapse="daily", start_date="2011-03-29", end_date="2011-05-29", authcode="**my_auth_code**")
}
```

Write the loop and test with a single ticker. The ticker symbol needs to be added in a new column to the daily pricing data retrieved from Quandl since there is no other way to identify the data. This loop has an "error trap" in the first part with the `"try"` and `"if(class....next`. This error trap is used in case Quandl has zero data for the ticker symbol for which we would like the data. In the case of these 50 tickers, I know that Quandl has data for the 50 tickers and will return only data and zero errors for the tickers so the error trap is unneeded. I kept it in this case since the loop should still work with the error trap.

```
# pre-allocate price table
price<-data.frame()
## loop with error trap
for(i in TICK.S){
  temp.table<-try(Quandl_Call_G(i), silent=T);
  if(class(temp.table)=="try-error") next;
  temp.table2<-cbind(temp.table, (i)) # adds ticker to daily pricing data
  price<-rbind.fill(price,temp.table2)
}
```
For clarity, here is the code for the loop without the error trap.
```
price<-data.frame()
for(i in TICK.S){
  temp.table2<-Quandl_Call_G(i)
  temp.table2$Ticker<-(i) # adds ticker to daily pricing data
  price<-rbind(price, temp.table2)
}
```

The resulting data frame for one ticker is exactly what I need.

(row #)|DATE|OPEN|HIGH|LOW|CLOSE|VOLUME|TICKER
|---|---|---|---|---|---|---|---
1|2011-05-27|5.40|5.54|5.27|5.35|6978|NASDAQ_FUNC
2|2011-05-20|and so on.. through 42 rows


I would like to stack the rest of the information "under" the first set of records so the resulting `price` data frame has 7 columns (plus row numbers).

When I run the loop with two (or 50) tickers, it misbehaves!  
The `price` table goes to 0 obs of 0 variables.
The `temp.table2` has data but it is in a different form than I would like.
It pulls the data but adds it across rather than down and the column headings change too.
Here is the sample data frame from the two ticker loop. 

(row #)|DATE|GOOG.NASDAQ_FUNC - Open|GOOG.NASDAQ_FUNC - High|GOOG.NASDAQ_FUNC - Low|GOOG.NASDAQ_FUNC - Close|GOOG.NASDAQ_FUNC - Volume|GOOG.NASDAQ_RMTI - Open|GOOG.NASDAQ_RMTI - High|GOOG.NASDAQ_RMTI - Low|GOOG.NASDAQ_RMTI - Close|GOOG.NASDAQ_RMTI - Volume
|---|---|---|---|---|---|---|---|---|---|---|---
1|2011-05-27|5.40|5.54|5.27|5.35|6978|14.34|15.22|14.30|14.94|247585
2|2011-05-20|and so on.. through 42 rows

The error message states: 
```
Error in `$<-.data.frame`(`*tmp*`, "Ticker", value = c("NASDAQ_FUNC",  : 
  replacement has 2 rows, data has 43
Error in .subset2(x, i, exact = exact) : subscript out of bounds
```

Any suggestions on how to add the new block of data from the second ticker stacked "under" the first ticker?

Thank you for your assistance!!... and let me know if you have any questions.

# Additional Information

Two ticker TICK.S vector (50 ticker vector is actual size). 
```
> str(TICK.S)
'data.frame':	2 obs. of  1 variable:
 $ Exchange_Symbol: chr  "NASDAQ_FUNC" "NASDAQ_RMTI"
```

And this is the result of the head(temp.table2). The info below is actually the table which wrapped around due to the display constraints of the console.
Another view of the temp.table2 (single row) is in the above table embedded in this wiki. This embed allows scrolling across but only has a single row.

```
> head(temp.table2)
         Date GOOG.NASDAQ_FUNC - Open GOOG.NASDAQ_FUNC - High GOOG.NASDAQ_FUNC - Low GOOG.NASDAQ_FUNC - Close
43 2011-05-27                    5.40                    5.54                   5.27                     5.35
42 2011-05-26                    5.51                    5.51                   5.26                     5.26
41 2011-05-25                    5.63                    5.65                   5.54                     5.54
40 2011-05-24                    5.80                    5.80                   5.55                     5.60
39 2011-05-23                    5.67                    6.00                   5.67                     5.77
38 2011-05-20                    5.02                    5.96                   5.02                     5.64
   GOOG.NASDAQ_FUNC - Volume GOOG.NASDAQ_RMTI - Open GOOG.NASDAQ_RMTI - High GOOG.NASDAQ_RMTI - Low
43                      6978                   14.34                   15.22                  14.30
42                      4030                   14.06                   14.40                  14.06
41                      3636                   14.00                   14.25                  13.83
40                      5043                   14.00                   14.39                  13.68
39                     15832                   13.94                   14.00                  13.33
38                     14100                   13.68                   14.39                  13.50
   GOOG.NASDAQ_RMTI - Close GOOG.NASDAQ_RMTI - Volume
43                    14.94                    247585
42                    14.33                     72355
41                    14.06                    124024
40                    13.98                    295918
39                    13.92                    109981
38                    14.09                    194574
```
 

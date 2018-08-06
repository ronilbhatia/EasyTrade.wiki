* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  
  * (if not logged in)
  * `Splash`

  * (if logged in)
  * `HistoryChartShow`
  * `NewsIndex`
    * `NewsIndexItem`
  * `StockIndex`
    * `StockIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
* `/users/userId`
  * `ProfileComponent`
  * `StockIndex`
    * `StockIndexItem`
* `/stocks/:stockTicker`
  * `StockShow`
* `/collections/:collectionName`
  * `CollectionShow`

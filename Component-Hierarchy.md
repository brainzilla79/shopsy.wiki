# React Component Hierarchy

## Functional Component hierarchy

* Root
 * App
   * NavBar
   * Main
   * Footer

## NavBar

  * NavBar
    * Components:
      * Search
      * SessionButtonsContainer + SessionButtons
      * State: session

## Products

  * ProductIndexContainer + ProductIndex
    * Route /#/
    * Components:
      * ProductIndexItem


  * ProductShowContainer + ProductShow
    * Route /#/products/:productId


  * ProductFormContainer + ProductForm

  * ProductSearchContainer + ProductSearchContainer
    Route /#/

## Session

  * SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup

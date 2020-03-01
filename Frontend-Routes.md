Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * main component
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * Home Page
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/users/:userId`
  * ProfileComponent
  * SneakerIndex
* `/listing/:id`
  * ListingShow
* `/cart`
  * CartComponent
    * CartIndexPage
* `/more`


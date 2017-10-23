# React Component Hierarchy

## Functional Component Hierarchy

* Root
    * App
        * NavBar
        * Feed
        * SideBar

## NavBar
* NavBar
    * Components
        * SessionButtonsContainer + SessionButtons
            * State: session

## Photos
* PhotoIndexContainer + PhotoIndex
    * Route: /#/photodashboard
    * State: photos, users
    * Components:
        * PhotoIndexItem
            * State: photos[:id], users[:id], ui
* ProileIndexContainer + PhotoIndex
    * Route: /#/users/:userId
    * State: photos, users
    * Components:
        * PhotoIndexItem
            * State: photos[:id], users[:id], ui
* PhotoShowContainer + PhotoShow
    * Route: /#/photos/:photoId
    * State: photos[:id], users[:id], ui
*PhotoFormContainer + PhotoForm
    * Route: /#/photos/new
    * State: errors.photoForm

## Session
* SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login

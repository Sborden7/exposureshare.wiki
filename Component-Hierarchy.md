# Functional Component Hierarchy
* Root
    * App
        * NavBar
        * MainPage
        * Footer

# NavBar
*NavBar
    * Components
        * SessionButtonsContainer + SessionButtons
            State: session

# Photos
* PhotoIndexContainer + PhotoIndex
    * Route: /#/dashboard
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


# Session

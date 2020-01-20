route accessibility depends on how many user types you have + 2

In eCommerce app w have at least two types of user: buyer and seller

But for sake of simplicity, we discuss only 1 type, in total we have three types of accessibility 

1. Public (only for non signed in user eg: sign up route, sign in route)
2. Private (only for signed in user eg: setting route, account route)
3. Free (can be accessed for both signed in or non signed in user, eg: index route, help route)

The last location (last route before current route) is also going to affect your routing

## If Last Location Not Exist or Free or Public
| current location versus state | Public | Private | Free|
| :----------------------------------------------------: | :---------------: | :--------: | :--------: |
| logged in | replace to Index route*| no action| no action|
| logged out | no action| push to sign in route or show him sign in pop up** | no action|


* *If we are currently login and try to navigate Public route, we should replace the current route with Last Free Location route (if not exist then Index route). Why replace but not push? Because there is no point for a logged in user has the possibility go back to Public route (which is a sign in route), he has no such need. And if he logged out and try to navigate Private route, still he has no need to go back to the sign in route, because he will automatically enter the next routing procedure, which means replacing the Public Route totally make sense.
* ** If a logged out user try to visit a Private, then push him to Sign In route or show him sign in pop up.

## If Last Location is Private
| current location versus state | Public | Private | Free|
| :----------------------------------------------------: | :---------------: | :--------: | :--------: |
| logged in | replace to Last Location***| no action| no action|
| logged out | no action| push to sign in route or show him sign in pop up | no action|

* *** in case Last Location exist and is Private, then the logged in user should visit the Private Last Location if the current route is Public. This usually happens when logged out user try to visit Private route and push to Public sign in route(which described in above), after he logged in, then redirect him back to the Private route. However such case wont exist if you show sign in pop up instead.

TLDR:
1. If logged in and if current route is Public, best **replace** the current route with Last FREE/PRIVATE Location, if Last Location is not exist, **replace** to Index route 
2. If logged out and if current route is Private, show sign in pop up or **push** to sign in route which is Public.

TLDR's TLDR
1. logged in -> replace
2. logged out -> push
# Walk through

This article speaks about the structure, inter-relation, code style and code practices used and learnt during the development.

---

Firstly, the packages used are : 
+ Provider : For state management and notifying listeners
+ Get it : For having a global variable bucket to put socket.io-client and http object into it.
+ Shared_preferences : To persistently store login information for login-free next startup.
+ Http : For sending requests to RESTful backend API.
+ Socket.io-Client : For connecting and working with the backend socket.io.

<br>

+ Dev dependencies : 
  + Flutter_launcher_icons : To change the app's icon
  + Flutter_app_name : To change the app's name

---


## App flow

+ The app is divided into loading logic, signIn, signUp, home(aka chatlist of existing conversation) and search(For getting user list and initiating(new / existing) conversations).
+ In a services directory, httpRequests and socketIo classes are implemented so as to consolidate all the respective logic and code into a single place.
+ These two classes' objects are then instantiated and supplied to the main function's runApp so that every widget will get access to these classes.
+ Firstly, loading screen is loaded, it checks if user's auth are available in persistent storage.
    + If yes, then it fetches user details and other user details from backend and stores it in provider's central data store's store.
    + Else it diverts the user to sign-in.
+ Sign In screen log's in user and stores auth info in persistent storage and then navigates to loading screen.
+ Home screen fetches room details from backend server.
    + Socket listeners are set up in initState to update the respective UI upon requests.
+ Same is the case with Chat screen
+ In search screen, when user initiates chat, this search screen is replaced with chat screen(underlying home screen is still present)

---
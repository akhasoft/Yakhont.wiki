# Yakhont: the list of available features

## Callback components
- developer-defined callbacks to customize lifecycles of Activities and Fragments

## Location component
- extremely easy to use - just annotate your Activity
- both new and old Google Location API support
- _Rx_ support
- auto handling of dynamic permissions
- build-in conversion to DMS format (something like _5°31′08″ N 87°04′18″ W_)

## Loader component
- build-in cache
- build-in swipe-to-refresh
- fully asynchronous 
- forced timeouts 
- _Retrofit_ support
- _Rx_ support
- device orientation changing support
- fully customizable progress GUI
- possibility to cancel data loading (also with customizable GUI)
- extendable (support for non-Retrofit components can be added)

## Retrofit components
- both [Retrofit](http://square.github.io/retrofit/1.x/retrofit/) and [Retrofit 2](http://square.github.io/retrofit/2.x/retrofit/) support
- HTTP headers and cookies (Retrofit 2 only) support
- local clients (in demo)

## Rx components
- both [RxJava](https://github.com/ReactiveX/RxJava/tree/1.x) and [RxJava 2](https://github.com/ReactiveX/RxJava) support
- build-in error handlers
- _SafeSubscriber_ wrappers

## Adapter component
- automatic (but fully customizable) data binding
- build-in cache support
- _RecyclerView_, _ListView_ and _GridView_ support

## Cache component
- automatic and absolutely transparent
- creates tables and adds columns "on the fly"
- BLOB support
- transactions support (including bulk insert)
- database copy support (for debugging)

## Permissions component
- completely auto handling of permission requests and system responses: just define "on granted" and / or "on denied" callbacks
- fully customizable GUI

## GUI component
- progress and alert dialogs (fully customizable via [Dagger 2](http://google.github.io/dagger/))
- context-independent _Snackbars_ and _Toasts_ (required _Context_ defines automatically)

## Dagger 2 component
- GUI and location clients customization

## Logging component
- auto-disabled in release builds
- stack traces for logging records (customizable)
- supports sending logs and screenshots via e-mail (just shake device); any _logcat_ command can be used
- extendable (supports 3rd-party logging components)

## System component
- possibility to check either application coming to the foreground or going to the background
- methods to find out current Application, Activity and default View for the given Activity
- e-mail support
- zip support

## Reflection component
- advanced method finding: auto unboxing, supertypes and nulls support  
- invocation with or without exceptions
- useful setters and getters for fields

## Debug components
- Application, Activities and Fragments lifecycle logging support (can be enabled even for 3rd-party components)
- more than 40 build-in debug classes (in _full_ version only)
- StrictMode support

## Preprocessor component
- generates sources for _support_ and _full_ versions (including debug classes, customizable)

## Weaver component
- manipulates the compiled Java bytecode, fully customizable

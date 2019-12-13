To initialize the FlowNav library, we need to put the `@FlowNavMain` annotation on our Application class in the app module.

```kotlin
@FlowNavMain
class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()
        FlowNavApp.start(navActivityMap(), navFragmentMap())
    }
}
```

> The `@FlowNavMain` helps to identify the Application class to the library.

To initialize the library, we will call the `start` function from `FlowNavApp`, who will receiver `navActivityMap()` and/or `navFragmentMap()`. 

> `navActivityMap()` is an extensions that provides the activity map annotated with `@EntryFlowNav`

> `navFragmentMap()` is an extensions that provides the fragment map annotated with `@EntryFragmentFlowNav`.
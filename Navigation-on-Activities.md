## Declare your entry point activities

On each feature-module on your project, you need to add `EntryFlowNav` annotation to inform what activities are the feature-module entry point. The annotation receives a string to identify the activity.

>`@EntryFlowNav("feature_one")`

We recommend that you create constants on navigation module for reuse these strings and prevent typo errors.

```kotlin
@EntryFlowNav(FEATURE_ONE)
class MyFirstOneActivity : AppCompatActivity() { ...
```

## Create your Router class

On the navigation module, create one class extending `FlowNavRouter` who is responsible to export navigation functions. 

In this example, we use an `object`, but other class could be used too.

>`object ActivityRouter: FlowNavRouter() { ...`

Each function needs to receive a `Context`, and if needed, you can pass an `arg` on functions arguments.

>`fun startFeature(context: Context)`
>
>`fun startFeature(context: Context, arg: Any)`

To get the expected intent for the navigation, we need to use a context extension function named `start` who expects the same string used on `@EntryFlowNav`.

* `context.start(FEATURE_ONE)` call `startActivity(...)`
* `context.startForResult(FEATURE_ONE)` call `startActivityForResult(...)`

If you need to pass some arguments to the intent, we will open lambda on second param.

```kotlin
context.start(FEATURE_TWO) { 
    putString("key", arg)
}
```

In the end, you will build a code similar to this:

```kotlin
object ActivityRouter : FlowNavRouter() {

    fun startFeatureOne(context: Context) = context.start(FEATURE_ONE)

    fun startFeatureOneForResult(context: Context, code: Int) {
        context.startForResult(FEATURE_ONE, code)
    }

    fun startFeatureTwo(context: Context, arg: String) { 
        context.start(FEATURE_TWO) { 
            putString("key", arg)
        }
    }
}
```

And then, we can call...

```kotlin
myButton.setOnClickListener {
    ActivityRouter.startFeatureOne()
}
```

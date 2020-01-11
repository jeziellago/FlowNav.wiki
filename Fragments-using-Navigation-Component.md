# Fragment Usage

> The FlowNav library for now only support work with fragment when used with Navigation Component

Working with a fragment is similar to activity. We need to annotate our fragment with `EntryFlowNav`, who receives two parameters: the first is a constant to identify the fragment destination, and the second is the name identifier to resource ID for the fragment. The resource ID should be created on the `navigation module`. 

>`@EntryFlowNav(DESTINATION_NAME, FRAGMENT_ID)`

Add `@EntryFlowNav` annotation on fragment

```kotlin
@EntryFlowNav(DESTINATION_NAME, FRAGMENT_ID)
class SampleFragment: Fragment() { ...
```

> The `FRAGMENT_ID` should be a string with the name of the resource ID that you created, see the sample project for more details


## Create your Fragment Router class

On the navigation module, create your router extending  `FlowNavFragmentRouter` that router is used to export navigation functions.

>`object FragmentRouter : FlowNavFragmentRouter() { ...`

The FlowNav expose an extension function called `workWithNavGraphOf` for `FlowNavFragmentRouter`, this function receive the `navHost resource id`, an `activity` and a DSL for `FlowNavFragmentRouter's functions`.

The `workWithNavGraphOf` will add new destinations on `navHost graph` or if the `navHost` don't have a `navGraph` he will create a `navGraph`  and inflate on `navHost`

The `FlowNavFragmentRouter` expose an function called `addDestination`, this function receive the flag `isStartDestination`, `isTopLevelDestination` and the `destinationKey`.

You will use the `addDestination` function when you need to create a new destination for the navGraph. The flag `isStartDestination` is to inform if the destination is the `startDestination` of the navGraph, the flag `isTopLevelDestination` is to inform if the destination is an top level destination to configure the AppBarConfiguration, the `destinationKey` is a constant that you used on `@EntryFlowNav` annotation to identify the destination of the fragment.

```kotlin
object FragmentRouter : FlowNavFragmentRouter() {

    fun initNavGraphOn(activity: FragmentActivity, @IdRes navHost: Int) {
        workWithNavGraphOf(navHost, activity) {
            addDestination(
                isStartDestination = true,
                isTopLevelDestination = true
                destinationKey = DESTINATION_NAME
            )
        }
    }
}
```

If you need to create an action for the destination you will use `withActions` infix fun, the function is a HashMap where you will pass the fragment of the origin and the fragment destination, in both you will pass the constant that you used on `@EntryFlowNav` annotation to identify the destination of the fragment.


```kotlin
addDestination(...)?. withActions {
        put(FRAGMENT_ONE, FRAGMENT_TWO)
 }
```

You can pass as many destinations as you wish 

```kotlin
...

addDestination(
    ...
)
addDestination(
    ...
)
addDestination(
    ...
)
```

### Using NavigationFragmentRouter initNavGraphOn function on navHost Activity

```kotlin
@EntryFlowNav(FEATURE_THREE)
class ActivityStart : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_start)

        initNavGraphOn(this, R.id.navhostMain)
    }
}

```

To navigate between the fragments, we need to use an extension function for `FlowNavFragmentRouter` called `navigateTo` who receive the constant that you used on `@EntryFlowNav` annotation to identify the destination of the fragment and a lifecycleOwner.

In the end, you will build a code similar to this.

```kotlin
object FragmentRouter : FlowNavFragmentRouter() {
    ...

    fun navigateToDestinationFragment(lifecycleOwner: LifecycleOwner) {
        navigateTo(DESTINATION_NAME, lifecycleOwner)
    }
}
```

And then, we can call any fragment from the router:

```kotlin
class OriginFragment : Fragment() {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        ...

        buttonGoToDestination.setOnClickListener {
            FragmentRouter.navigateToDestinationFragment(this)
        }
    }
}

```

To check the Support on navigation Up from the destinations graph we can call a extension function at FlowNavFragmentRouter called `navigateUp(...)`, we need to pass the lifecycleOwner to this function, for example, lets create a function on FragmentRouter who will get the value of `navigateUp`

``` kotlin
...
fun isNavigateUp(lifecycleOwner: LifecycleOwner) = navigateUp(lifecycleOwner)
```

On Our activity we need to configure the support navigate up. 

``` kotlin
override fun onSupportNavigateUp() = isNavigateUp(this)
```
## Declare your entry point fragments

On each feature-module on your project, you need to add `EntryFlowNav` annotation to inform what fragments are the feature-module entry point. The annotation receives a string to identify the fragment.

>`@EntryFlowNav("feature_one")`

We recommend that you create **constants** on _navigation module_ for reuse these strings and prevent typo errors.

```kotlin
@EntryFlowNav(FEATURE_ONE)
class MyFirstOneFragment : Fragment() { ...
```

## Start Fragments 

To get the expected fragment for the navigation, we need to use a LifeCycleOwner extension function named `startFragment` and who expects the same string used on `@EntryFlowNav` and the container `id` to put the fragment.

```kotlin
startFragment(R.id.container, FEATURE_ONE)
```
or
```kotlin
startFragmentByReplace(R.id.container, FEATURE_ONE)
```
or
```kotlin
createFragment(R.id.container, FEATURE_ONE)
    .add(...)
    .commit()
```

If you need to pass some arguments to the fragment, we will open lambda:

```kotlin
startFragment(R.id.container, FEATURE_ONE) { 
    putString("key", arg)
}
```

And then, we can call...

```kotlin
myButton.setOnClickListener {
    // redirect to "FEATURE ONE"
    startFragment(R.id.container, FEATURE_ONE)
}
```

## Using FragmentFactory
```kotlin
class MyActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        // set fragment factory
        setupFlowNavFragmentFactory(myFragmentFactory)
        // or 
        setupFlowNavFragmentFactory(supportFragmentManager.fragmentFactory)

        super.onCreate(savedInstanceState)
        ...
    }
}
```
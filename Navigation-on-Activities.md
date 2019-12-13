## Declare your entry point activities

On each feature-module on your project, you need to add `EntryFlowNav` annotation to inform what activities are the feature-module entry point. The annotation receives a string to identify the activity.

>`@EntryFlowNav("feature_activity")`

We recommend that you create constants on navigation module for reuse these strings and prevent typo errors.

```kotlin
@EntryFlowNav(FEATURE_ONE_ACTIVITY)
class MyFirstOneActivity : AppCompatActivity() { ...
```
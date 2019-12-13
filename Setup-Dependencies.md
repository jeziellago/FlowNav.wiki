# Setup

FlowNav is a mobile library for Android that helps and provider a better way to make multi-modules navigation.

>**FlowNav is an annotation processor and tool to make navigation simple**.


## Current Stable Version

```gradle
// latest stable
flownav_version = '0.3'
```

## Gradle

### Enable Kotlin Kapt

```groovy
apply plugin: 'kotlin-kapt'
```

### Dependencies

#### Processor

```groovy
dependencies {

    kapt "com.flownav:processor:$flownav_version"
}
```

#### Annotation

```groovy
dependencies {

    implementation "com.flownav:annotation:$flownav_version"
}
```

#### Router

```groovy
dependencies {

    api "com.flownav:router:$flownav_version"
}
```

>**`Router` dependency is imported only on the `navigation module`**.
>
>**The `app module` only needs `Annotation` dependency**
>
>**All `feature-module` will import the `Processor` and `Annotation` dependencies**
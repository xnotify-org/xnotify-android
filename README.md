# XNotify Android SDKs

Maven repository: https://maven.xnotify.ai

## Versions
<!-- versions:start -->
| Artifact | Latest |
| --- | --- |
| `ai.xnotify:events-global` | 1.1.3 |
| `ai.xnotify:events-pk` | 1.0.5 |
| `ai.xnotify:events-staging` | 1.2.11 |
| `ai.xnotify:push-global` | 4.2.8 |
| `ai.xnotify:push-pk` | 4.1.5 |
| `ai.xnotify:push-staging` | 4.3.11 |
| `ai.xnotify:store` | 1.10.1 |
<!-- versions:end -->

## Setup
In `settings.gradle.kts`, inside `dependencyResolutionManagement { repositories { ... } }`:

```kotlin
exclusiveContent {
    forRepository { maven { url = uri("https://maven.xnotify.ai") } }
    filter { includeGroup("ai.xnotify") }
}
```

Then add the Push and Events artifacts for your environment. The Store comes in by itself.

## Signing keys
Releases are signed by one of these keys (keys.openpgp.org):
- Nasir: E815 A58D 53E1 E15B 3A1B 8E88 04F3 8E4A 5870 7AEA
- Talha: 373C AB69 68D3 1D50 971D 7FC0 88C3 D5AA 552A 07D1

## License
Use of these SDKs is covered by the [XNotify SDK License Agreement](LICENSE).

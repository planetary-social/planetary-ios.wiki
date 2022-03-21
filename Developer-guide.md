# Developer guide

```mermaid
flowchart LR
A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
```

## Creating a Swift Package

Planetary is organized around [local Swift packages](https://developer.apple.com/documentation/swift_packages/organizing_your_code_with_local_packages). In order to create a new one, follow these steps:

1. In Xcode, select File > New > Package...
2. Give it a name and be sure to select the Planetary workspace under `Add to` and `Group`
3. Add the package in `Framework, Libraries, and Embedded Content` under the `Planetary` target (in the `General` tab) and under `Link Binary with Libraries` under the `UnitTests` target (in the `Build phases` tab)
4. Be sure to make tests _execute in parallel_ and _in random order_ by turning on both options in Edit scheme > Test > Info
5. Be sure to enable _code coverage_ when running tests by turning on that option in Edit scheme > Test > Options
6. Add a new job in `.github/workflows/main.yml` just like the other packages

You are ready to go. Please, use other local swift packages like `Analytics` or `Logger` as a model to develop the new package and **write tests**, we are aiming to a code coverage of more than 90% in our packages.

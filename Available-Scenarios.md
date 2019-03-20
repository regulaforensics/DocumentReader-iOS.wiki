**Scenario** is the **main setting** for DocumentReader SDK. It controls all scanning process of Core framework. Depending on the selected scenario Core can work in different ways. You can get all available scenarios **after initialization** in code:

### Swift
```swift
for scenario in docReaderInstance.availableScenarios {
    print(scenario.identifier)
    print(scenario.scenarioDescription)
}
```

### Objective C
```objective-c
for (Scenario *scenario in docReaderInstance.availableScenarios) {
    NSLog(@"%@ - %@", scenario.identifier, scenario.scenarioDescription);
}
```

`Scenario` class contains two main properties:
* **identifier** - string identifier, you should use it to set a scenario for DocumentReader SDK.
* **scenarioDescription** - description of the scenario that describes how a scenario can be used.
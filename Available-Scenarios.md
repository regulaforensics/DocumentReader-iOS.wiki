**Scenario** is the **main settings** for DocumentReader SDK. It controls all scanning process of Core framework. Depending on the selected scenario Core could working in different ways. You could get all available scenario **after initialization** in code:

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

Class `Scenario` contains two main properties:
* **identifier** - string identifier, you should use it to set scenario for DocumentReader SDK.
* **scenarioDescription** - description of scenario that describe how that scenario could be used.
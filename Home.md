## 
# Home
share here long-form content about the project, such as how to use it, how it's designed it, or its core principles
Task/Feature:

- A rule dependencies are the fields referenced in the rule expression of an element.
- Resolving and caching dependencies after the first lookup, if form is large, dependency resolution might get kicked frequently. Improving performance and reduce redundant lookups.

### Key Design Decisions:

- Each element holds a list of its dependencies’ latest updated values, and Evaluation context is derived selectively per changing dependency.

```dart
Map<String, dynamic> get evalContext {
    return {
      for (final dependency in _dependencies) dependency.name: dependency.value
    };
}

List<Rule> rulesToEvaluate(String dependencyName) =>
      template.rules
          .where((rule) => rule.dependencies.contains(dependencyName))
          .toList();
```

Binding during registration and selectively evaluate per changing dependency:

```dart
void useRegisterDependencies(FormElementInstance<dynamic> element) {
  // resolve and cache dependencies
  final resolvedDependencies = useMemoized(() {
    final List<FormElementInstance<dynamic>> resolved = [];
    final List<String> unresolved = [];

    for (final dependencyName in element.requiredDependencies) {
      final dependency = element.findElementInParentSection(dependencyName);
      if (dependency != null) {
        resolved.add(dependency);
      } else {
        unresolved.add(dependencyName);
      }
    }

		// for debugging and logging
    if (unresolved.isNotEmpty) {
      element.setUnresolvedDependencies(unresolved);
    }
    return resolved;
  }, [element.requiredDependencies]);

  // bind resolved dependencies and rule actions behaviours.
  useEffect(() {
    for (final dependency in resolvedDependencies) {
      element.registerDependency(dependency);

      final actionsBehaviours = element
          .rulesToEvaluate(dependency.name)
          .map((rule) => ActionBehaviourFactory.createAction(rule))
          .toList();

      final ruleEvaluator = RuleEvaluator(actionsBehaviours);

      dependency.elementControl!.statusChanged.listen((value) {
        ruleEvaluator.evaluateAndApply(element);
      });
    }
  }, [resolvedDependencies]);
}
```

### Issues Encountered:

*List any challenges, bugs, or roadblocks.*

## Overview
The current dependency look up look for parent after reaching the element root parent it doesn't go down to look into siblings (not in the same path of the element), what I want to do regarding the look-up is implement something like Scope-based Dependency Lookup: Dependencies should follow a scoped lookup model, similar to variable scopes in programming languages, it starts by looking for the dependency in the local section, moves up to the parent, and finally checks global scope (siblings and root level).

Currently, I construct the elements from which I construct the widgets in a map `Map<String, FormElementInstance<dynamic>> formElement.` [FormInstance](https://github.com/DataRun-ye/data-run-mobile/tree/27ea60eef7c7baa4555248bf7a3c8db658a9f80e) is the whole form model, containing different helper methods

```dart
class FormInstance {
	Map<String, FormElementInstance<dynamic>> formElements; // we iterate over and construct the widgets
	FormGroup form; // root form's formGroup, which all elements reference
}
```

The current implementation of [FormInstance](https://github.com/DataRun-ye/data-run-mobile/blob/27ea60eef7c7baa4555248bf7a3c8db658a9f80e/lib/data_run/screens/form/element/form_instance.dart) doesn’t consolidate elements into a single root, I need creating a unified tree structure with all elements starting from a single root node and traversing the tree both upwards and downwards from and to any node.

## Tasks

1. organize the hierarchy in a way that supports navigating through different levels of scope while maintaining efficient access to sibling elements. A common root parent for all elements, A `SectionInstance`, with parent = null, name =empty
2. implement a tree-walking algorithm to go beyond immediate siblings:

### Issues Encountered:

- `SectionInstance` as a root parent, representing the form, it has properties that are required like name, `FieldTemplate`, which only elements of the form have. Temporarily assigning name to empty, `FieldTemplate` to a new `FieldTemplate` with random value.
- repeat sections item load lazy, registering for their dependencies outside the repeat and listening for their changes.

### Improvements/Next Steps:

- think of a better way of introducing a common root parent.

### Key Design Decisions:

- [**repeat sections**](https://www.notion.so/114478a2374e80f7a29cc1361c37e8d7?pvs=21) need special handling: the lookup should prioritize dependencies inside the same repeated instance before looking upwards or globally. Incorporate indexed lookup. *(e.g `0.dependencyName`, `1.dependencyName`...)*
- [**Caching resolved dependencies**](https://www.notion.so/Resolving-dependencies-bind-evaluation-context-Action-behaviors-114478a2374e80e981dcd8b7c0fd1bca?pvs=21)

### Dependencies/References:

*Note any other elements, libraries, or tools that this task depends on or interacts with.*

- [current commit](https://github.com/DataRun-ye/data-run-mobile/tree/27ea60eef7c7baa4555248bf7a3c8db658a9f80e)

- [*Abstract Form elements model**](https://www.notion.so/Abstract-Form-elements-model-964684b1314345d8aa9a3754b00894b8?pvs=21)
- [*Resolving dependencies | bind evaluation context | Action behaviors*](https://www.notion.so/Resolving-dependencies-bind-evaluation-context-Action-behaviors-114478a2374e80e981dcd8b7c0fd1bca?pvs=21).
- [*Dependencies listening and registration*](https://www.notion.so/Dependencies-listening-and-registration-114478a2374e80d6af54deb055b42b7b?pvs=21)

### Related Tasks/Dependencies/References: 

*Note any other elements, libraries, or tools that this task depends on or interacts with.* Some Referencing My Quick unorganized-unfiltered notes at notion.. preparing them to a more coherent narrative that i will share in this wiki.

- **[Abstract Form elements model](https://www.notion.so/Abstract-Form-elements-model-964684b1314345d8aa9a3754b00894b8?pvs=21)**
- **[Scopped Depenedncis lookup](https://github.com/DataRun-ye/data-run-mobile/wiki/Scoped-Dependency-lookup)**
- **[Resolving dependencies | bind evaluation context | Action behaviors](https://www.notion.so/Resolving-dependencies-bind-evaluation-context-Action-behaviors-114478a2374e80e981dcd8b7c0fd1bca?pvs=21)**
- **[Dependencies listening and registration](https://www.notion.so/Dependencies-listening-and-registration-114478a2374e80d6af54deb055b42b7b?pvs=21)**
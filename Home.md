# Home
Rearranging the progress log as a wiki, sharing here long-form content about the project, such as how to use it, how it's designed, decisions made along the way, or its core principles

## Current Status

### What Works

* Form creation and submission are working.
* Common field types (text, number, etc.) are supported.
* Basic validation is in place.

### Before we do anything else:**

* **Form Element Modeling:** Refine the modeling of form elements for better structure and maintainability.

## Problems with the current way we do things
1. entangled:
	* dependencies, hierarchy, and sibling relationships, which involves writing so many loops.
	* Rules can get really complicated, especially when they involve referencing elements across multiple levels of the form.
	* Handling reactivity across different sections, especially for deeply nested elements (I need to keep track of various dependencies).
2. Adding new types of form elements or changing how dependencies are handled requires significant refactoring. 

## Important Considerations

* **Data Flow Analysis:**
    * Understand how data is entered into the app, including user interactions.
    * Analyze how data is processed, validated, transformed within the app. Evaluated, calculations.

![373048984-26553f0f-9ae6-4102-965b-05c745d1ed88](https://github.com/user-attachments/assets/4068250b-2087-45b6-a29a-d429ed62206a)


![373481113-4b8cd519-ff36-4afe-a1a7-4c2b4503d7a9](https://github.com/user-attachments/assets/1e01f368-c5c2-4d39-9b79-cb2205accf1b)

### Related Tasks/Dependencies/References: 

*Note any other elements, libraries, or tools that this task depends on or interacts with.* Some Referencing My Quick unorganized-unfiltered notes at notion.. preparing them to a more coherent narrative that i will share in this wiki.

- **[Scopped Depenedncis lookup](https://github.com/DataRun-ye/data-run-mobile/wiki/Scoped-Dependency-lookup)**
- **[Resolving dependencies | bind evaluation context | Action behaviors](https://shadowed-duke-071.notion.site/Resolving-dependencies-bind-evaluation-context-Action-behaviors-114478a2374e80e981dcd8b7c0fd1bca).**
- **[Dependencies listening and registration](https://www.notion.so/Dependencies-listening-and-registration-114478a2374e80d6af54deb055b42b7b?pvs=21)**
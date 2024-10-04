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
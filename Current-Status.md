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


```json
{
    "name": "inventoryForm",
    "fields": [
        {
            "name": "regionInfo",
            "type": "Section",
            "fields": [
                {
                    "name": "region",
                    "type": "SelectOne",
                    "listName": "regions"
                },
                {
                    "name": "country",
                    "type": "SelectOne",
                    "listName": "countries",
                    // country will listen to region
                    "choiceFilter": "regionFilter == #{region}"
                }
            ]
        },        
        {
            "name": "transactionInfo",
            "type": "Section",
            "fields": [
                {
                    "name": "transaction",
                    "type": "SelectOne",
                    "listName": "transactions"
                },
                {
                    "name": "voucherId",
                    "type": "Integer",
                    "rules": [
                        {
                            // voucherId will listen to transaction
                            "expression": "#{transaction} == 'supply' || #{transaction} == 'dispense' || #{transaction} == 'return'",
                            "action": "Show"
                        }
                    ]
                }
             // .. other elements
            ]
        },
        // repreatSection
        {
            "name": "stockItems",
            "type": "RepeatableSection",
            "fields": [
                {
                    "name": "itemType",
                    "type": "SelectOne",
                    "listName": "stockItems"
                },
                {
                    "name": "quantityReceived",
                    "type": "Integer",
                    "rules": [
                        {
                            "expression": "#{transaction} == 'supply'",
                            "action": "Show"
                        },
                        {
                            "expression": "#{transaction} >= 10",
                            "action": "Error",
                            "errorMessage": "Quantity must be less than or equal to 10"
                        }
                    ]
                }
            ]
        }
    ],
    "optionSets": [
        {
            "listName": "regions",
            "options": [
                {
                    "name": "northAmerica"
                },
                {
                    "name": "europe"
                }
            ]
        },
        {
            "listName": "countries",
            "options": [
                {
                    "name": "us",
                    "regionFilter": "northAmerica"        
                },
                {
                    "listName": "countries",
                    "name": "ca",
                    "regionFilter": "northAmerica"        
                },
                {
                    "listName": "countries",
                    "name": "de",
                    "regionFilter": "europe"                
                },
                {
                    "listName": "countries",
                    "name": "fr",
                    "regionFilter": "europe"                   
                }
            ]
        }
        //.. other options
    ]
}
```
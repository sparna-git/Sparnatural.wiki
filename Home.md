# Components

What are comcept on this code ? We have define any coponents for construct this GUI.
Here is the structure to relate the components raltionships.

![](https://github.com/sparna-git/SimSemSearch/blob/master/wiki/structure-components.png)

# Components properties

## CriteriaGroup
Group componement for create any criteria to search.
### Component statements
* HasAllComplete : true if all sub component are completed
* IsOnEdit : if sub element is IsOnEdit statement
### Events
* Completed : All sub element values are selected
* Created : Before sub elements are édited on new criteria création

## Group contenairs
This first subs elements of criteriaGroup that contain selctor for Class, objectProperties and selected values for Class
### Component statements
* HasInputsCompleted
* IsOnEdit
### Events
* StartEdit
* EndEdit
* Completed

## Inputs type componement
In the group containers inout type are interactive eelement to select values of criteria (Class, ObjectProperty, Value of Class
### Component statements
* IsCompleted
* IsOnEdit
### Events
* StartEdit
* EndEdit
* Completed

## Contextual component
To retrive where the CriteriaGroup is use for apply any rules for construct criteria
ChidrensCriteriaGroup and Context are instance of corresponding CriteriaGroup


Requirements that a meal demo client or server needs to implement.

# Contents
* [User Interface] (Meal-Planner-Requirements#User Interface)
* [REST Web Service] (Meal-Planner-Requirements#REST Web Service)

----

## User Interface

### General
* Any server communication errors should shown in a short-lived notification format

### Navigation
* Contains application title
* Contains button to get to "Meals" maintenance screen

### Meals Maintenance
* The screen shows a list of the meals
* Each meal has an id number & name
* Each meal row will have a buttons to edit & delete
* Clicking the edit button will show the meal editor dialog 
* At the top of the list are buttons to refresh the list and create a new meal
* Clicking the new button will show the meal editor dialog 
* The meal editor dialog allows the new meal name to be edited
* The meal editor will have save & close buttons

## REST Web Service

The following HTTP methods will be supported:
* POST
* GET
* PUT
* DELETE

### Meals (_/meals_)

 {
  "id" : 1,
  "name" : "foo"
 }
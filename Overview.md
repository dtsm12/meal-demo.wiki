This repo is to build example implementation of rich web applications and REST web services.
Applications & services are all built to the same requirements for an application to help a family plan their meals for next week.

* [[Meal Planner Requirements]]
* [[Rich Web Applications]]

# Meal Planner Requirements

## User Interface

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
* The meal editor will have save & cancel buttons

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

# Rich Web Applications

## Sencha ExtJS v6.0

## AngularJS v1.4.0
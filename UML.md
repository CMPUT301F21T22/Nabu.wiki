## Model

The following UML class diagram demonstrates the semantic relationship between the three primary model classes: `User`, `Habit`, and `Event`. It also relates these classes to the classes responsible for providing read operations to these objects.

![](https://github.com/CMPUT301F21T22/Nabu/blob/main/doc/model_basic.png)

The following UML class diagram shows the relationship between the Command objects and the Controllers they manipulate.

![](https://github.com/CMPUT301F21T22/Nabu/blob/main/doc/model_commands.png)

## ViewModel

The following UML class diagram shows the View-ViewModel design of the UI:

![](https://github.com/CMPUT301F21T22/Nabu/blob/main/doc/view_models.png)

## Example: My Day

The following sequence diagrams demonstrate data and interaction flows of the My Day page.

The first shows the My Day page attaching to data repositories, and awaiting/receiving changes:

![](https://github.com/CMPUT301F21T22/Nabu/blob/main/doc/sequence_my_day_initialisation.png)

The second shows the sequence in which changes are propagated to the controllers when a habit is marked as complete for the day:

![](https://github.com/CMPUT301F21T22/Nabu/blob/main/doc/sequence_my_day_tap_incomplete_card.png)

The third shows the sequence of controller actions when a habit that has already be completed for the day is uncompleted:

![](https://github.com/CMPUT301F21T22/Nabu/blob/main/doc/sequence_my_day_tap_complete_card.png)
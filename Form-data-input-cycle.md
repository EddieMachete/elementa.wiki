## Proposed structure for web applications supporting data entry

### Core objects

* `Form` - Electronic representation of a project's paper form.  It is made of one or more form sections;
* `FormField` - Represent the data being collected by a form, and the questions related to them;
* `FormFieldValue` - Holds an answer to a form field;
* `FormSection` - Group of form fields.  A form contains one or more form sections;

### Use cases

* `UpdateFormFieldUseCase` - Contains the business logic needed to apply a change, or group of changes, to form field values;

### App related classes

* `FormProvider` - Handles the communication between the application and back-end when retrieving and persisting data;
* `FormStoreProvider` - Data store for the form and form field values;

A form contains one or more sections.  Sections have one or more form fields.  Form fields describe the data being collected and the questions associated to them.  It is suggested to use form field values to capture the the responses from participants.  While the form objects are used to describe the form itself and help in the generation of the front end, the actual answers are stored as a collection of form field values associated to the form fields.  These groups of form field values would represent the actual form instances.

At the application level, the form data and form field values are stored on a data store, the `FormStoreProvider`.  Changes to the answers are to be persisted to the data store which will propagate the modifications to the different classes and interfaces using the data.  When loading a form, the application requests the data from the back-end through the `FormProvider`.  It generates the core objects needed and stores them in the data store for the interfaces to use.  When persisting changes, the communication with the back-end is also done through the provider.

The `UpdateFormFieldUseCase` deals with the logic needed to update one or more form field values.  During the process of changing values it is suggested that the modified values are tracked to allow the application to only update the parts needed, like interface elements currently being displayed associated to the values that changed.


## Flow when capturing data

1. A respondent captures data into a form field;
2. The system listens to the changes and adds them to a dictionary using the form field name as key;
3. The system calls the _update form field use case_ where:
   a. The system sets the _edit-form-state_ to _updating-values_;
   b. The system validates the values;
   c. The system updates the calculated fields.  Calculated fields are dealt with first as they could trigger skip logic changes;
   d. The system runs the skip logic;
   e. The system pushes the changes to the API;
   f. The system updates the application state and sets the edit-form-state to _ready_;

## Detailed example

1. A respondent loads a form for data entry;
2. The system retrieves the form related data and previously stored answers through the `FormProvider`;
3. The system builds the form and form field values, using the data retrieved, and pushes it to the application data store (through the `FormStoreProvider`).  The form class should keep track of the fields affected by skip logic or calculations to speed up the process of applying changes;
4. The interfaces use the information added to the data store and update the interfaces to allow the respondent to enter data;
5. The respondent enters data into a field;

   [[images/form-data-input-cycle-1.png]]

6. The field broadcasts a _change_ event which is captured by the system;
7. The system creates a dictionary where it stores a clone of the form field value associated to the change and applies the input change to it;
8. The system executes the `UpdateFormFieldUseCase` which requires the dictionary containing the changed form field value;
9. The use case sets the _edit-form-state_ to _updating-values_.  The reason behind having a state variable that shows a value is being updated is to allow the system deal with concurrent requests or to disable parts of the interface that need to wait for the use case to complete;
10. The use case performs the validation checks.  As an optimization to the system, only validation for the fields modified is done;
11. The use case retrieves the form field values associated to calculations affected by the changes.  Just as it was done with the initial form field change, the system clones the form field values, applies the changes to the clones, and adds the cloned form field values to the dictionary containing the modified values;
12. Just as with the calculated fields, the use case retrieves the form field values associated to skip logic affected by the changes.  The system clones them, applies the changes, and adds the to the dictionary with the modified values;
13. The use case persists the changes to the back-end (autosave) through the `FormProvider`;
14. Finally, the use case updates the application state and sets the edit-form-state to _ready_;
15. The system updates the interfaces.  Changes to fields affected by skip logic or calculations refresh.  Since we kept track of the form field values that were modified, refreshing the UI should be performant;
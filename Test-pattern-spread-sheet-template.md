# Test pattern spread sheet template

First, you must create a test pattern spread sheet has template like below link: [Test pattern template](https://docs.google.com/spreadsheets/d/1es49-XMXjFLLKxtm1Te0kUTWxGGbbQPliaSq-6ku2RI/edit#gid=244159565)

The test case's structure has 3 main parts as below:
- [Feature information part](#feature-information-part)
- [Initial data information part](#initial-data-information-part)
- [Test procedure and expectation result information part](#test-procedures-and-expectation-results-information-part)

Parts must be seperated by **1 blank line**.

<img src="https://raw.githubusercontent.com/ThuBM/turnip_support/master/images/main_structure.png" alt="Main structure of test case" title="Main structure">



## Feature information part

The feature information part contains first 3 lines. You must set values for 3 cells:
  - **B1** : Name of feature.
  - **B2** : Link of task.
  - **B3** : Status

<img src="https://raw.githubusercontent.com/ThuBM/turnip_support/master/images/feature_structure.png" alt="Feature information structure" title="Feature information structure">


## Initial data information part

The initial data information part must be start from line 5. The structure is:
  - Column **B** : Model name.
  - Column **D** : Object ID. This is the id that will be set to the object when creating object.
  - Column **E** ~ last column: Object's attributes. This informations will be set to object as attributes when creating object.

You can custom the column for each information. See [Configuration]()

The objects list should be grouped by model name. When you want to create objects of a new model, please input to the start line below informations:
  - column **B**: The model name. Example: `Company`
  - column **E** ~ : The model attributes name you want to change.

<img src="https://raw.githubusercontent.com/ThuBM/turnip_support/master/images/init_data_structure.png" alt="Initial data information structure" title="Initial data information">

In above sample, I want to:
- create objects of model `Company` and custom `name` attribute of each object.
- create objects of model `Role` and custom `name` attribute of each object.
- create objects of model `AdminUser` and custom `loginid`, `password`, `password_confirmation`, `role_id` and `company_id` of each object. ...



## Test procedures and expectation results information part

The test procedures and expectation results information part must be start from line that distances the initial data information part by 1 line.

<img src="https://raw.githubusercontent.com/ThuBM/turnip_support/master/images/procedures_structure.png" alt="procedures structure" title="Procedures structure">

- The structure of each action part:
  - Column **A** : Procedure order number (ID).
  - Column **B** : Scenario name.
  - Column **C** : Branching ID.
  - Column **D** : Action name. See [All support actions](#all-support-actions).
  - Column **E** ~ last column: The params corresponding with each action.

You can custom the column for each information. See [Configuration]()

- The structure of each expectation result part:
  - Column **C** : Branching ID.
  - Column **D** : Expectation method name. See [All support expectation methods](#all-support-expectation-methods)
  - Column **E** ~ last column: The params corresponding with each expectation method.
  - Column **I** : The default column of test result.
  - Column **J** : The default column of test image.

You can custom the column for each information. See [Configuration]()
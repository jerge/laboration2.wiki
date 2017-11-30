What we have done:
**CREATED PACKAGES!!!!**

* Made all variables private and introduced a bunch of getters
* CarView no longer has any dependency on the base package.
* Created a VehicleModel to interact with the base package according to the MVC style.
* Fixed direct dependency in:
    1. CarView on submodels to Vehicle by creating interfaces 
    2. and CarController by creating a factory
* Moved out of bounds from CarView to the new VehicleModel, as well as added functionality to not go outside the bounds of the universe.
* Broke down initComponents and actionPerformed into multiple smaller methods according to functional decomposition
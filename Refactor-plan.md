0. Replace usage of ACar to AMotorisedVehicle
1. Replace TimerListener with a Timer object
2. Remove CarView's field containing a CarController
3. Move Listeners from CarView to CarController
4. Remove CarController's dependency on the SubClasses of ACar
5. Fix CarController's dependcency on the Interfaces, i.e. fix instanceOf with other solution (e.g. polymorphism)

(6.) Fix the twofold delegation to the CarList

Hard to work parallell for this purpose, since it's not about code volume, more about small fixes. Possibly the solution to #4 can be done separately from the rest with smart constructors.

Responsibility for files: 
CarController handles listening and calls to action when something is heard
CarView creates what you see on the screen, including the controller buttons, including the ->
DrawPanel that has a single responsibility to paint out the cars by their current position and image

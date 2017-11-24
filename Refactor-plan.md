1. Replace TimerListener with a Timer object
2. Remove CarView's field containing a CarController
3. Move Listeners from CarView to CarController
4. Remove CarController's dependency on the SubClasses of ACar
5. Fix CarController's dependcency on the Interfaces, i.e. fix instanceOf with other solution (e.g. polymorphism)
(6.) Fix the twofold delegation to the CarList
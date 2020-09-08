# Basic coding conventions we use
### SOLID principles
Using solid principles is quite important to us.
A brilliant guide to them can be found [here](https://www.baeldung.com/solid-principles).

### Nullable handling
#### @NonNull
All parameters of public methods that may not take in a null value must be annotated with lomboks' [@NonNull](https://projectlombok.org/features/NonNull).
#### Optional
All public methods that must return an optional instead. 
A reference to the java.lang.Optional can be found [here](https://www.baeldung.com/java-optional)
#### @Nullable
All parameters that might take in a null value must be annotated with JetBrains @Nullable annotation.



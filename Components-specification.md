## Why do we need a separate specification as a wiki page

* Because it's easier to read on a phone
* Because it's not worth it to setup the whole doc-generation stuff just for this specification
* To keep the thing safe from git-related fuckups


## The idea
The module-related documents are meant to define the nessesary interfaces that each team will implement. While the internal details are left for the teams, all members must be aware of the public APIs and know how they behave, in order to build a interconnected architecture of components.

# When you're writing a module, think about:

### A clean API
Your code might be spaghetti, but the outside interface **must be** a pleasure to work with.

### UAV Medical Rescue rules compliancy
Each module must respect the subset of the competition rules restricting its domain.

Writing a navigation-related module? **Care about the flight-related rules**

Writing an image-recognition module? **Care about the shed-location-related rules**

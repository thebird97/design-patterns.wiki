## Other Design Patterns

As we hinted at above, there are now at least hundreds, and perhaps thousands, of design patterns being used by software developers. Many of them apply to very specific situations and are of little interest outside a particular field of endeavor. But there are also quite a number of additional design patterns of general applicability. We may add to the list given below, from time to time, as we encounter new patterns that are of some use or interest.

### Architectural Patterns
This group of design patterns deals with the coupling of subsystems of a system, and tends to promote loose coupling of those subsystems. Thus these patterns specify how these subsystems interact with one another.
Model-View-Controller
This design pattern separates application data (contained in the Model) from graphical or other presentation components (the View) and the input-processing logic (the controller).
Layers
This design pattern divides the functionality of a system into different layers. Each layer contains a set of system responsibilities and depends only on the "services" provided by the next lower layer. The idea is that a designer should be able to modify one layer without having to modify any of the other layers. A typical (and common) example of this is the so-called three-tier application model, in which
The "top tier" or "client tier" is the application's user interface, and might be something like a web browser.
The "bottom tier" or "information tier" maintains information for the application, usually storing it in a database of some kind.
The "middle tier" acts as an intermediary between the client tier and the information tier. This middle tier processes client requests and, based on these requests, reads data from and writes data to the information tier. Then the middle tier processes data from the information tier and presents the results to the client tier.
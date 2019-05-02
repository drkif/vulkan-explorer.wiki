Vulkan-Explorer consists of C++, Vulkan/vulkan.hpp and makes use of the DearImGUI provided on ocornut's GitHub [ImGUI (ocornut)](http://github.com/ocornut/imgui)

The first prototype will consist of a proof-of-concept skeletal application providing forms to create and further manage / manipulate / destroy vulkan objects, and to some extent allow for future development to facilitate operations / activities, and ordering of activities, to support the generated template 'application' (think a starting point for the eventual render-engine powering the desired application). 

Any project file(s) produced will require some consistency and serialization (and in all likelihood a file format will emerge elsewhere that it will be better to be compliant with instead of reinventing the wheel).

The four main paths in VExp will be to DO! LEARN! CODE! PLAY! where play implies choosing a pre-existing tutorial, optionally filtering by selecting desired concepts to be demonstrated, or if possible excluding concepts not currently of interest.

DO! leads to a project form (once project instance, layers+extensions, which physical device, and device creation along with queues requested have been specified) allowing for all activities.

LEARN! avoids any emphasis on coding concentrating instead on introducing concepts gently and allowing for comparing project in development against the patterns of resources / objects / interactions / approaches etc of available tutorial projects.

CODE! will both teach and aid developing an approach to coding the project, generating template code along the way and for the whole project (assuming that is possible - to some extent the end result ought only be considered guide code as opposed to production)

In order to allow testing out of rendering for example vertices or dispatching compute work and for seeing results, some test objects, models, textures, shaders to use as starting points and so on will need to be included, however one further intended use, even with the proposed initial prototype, is for the end-user to be able to merge VExp with their own code and thus test what they intend to do with what they intend to do it with.

Later the other coding options such as c, C++ without using the vulkan.hpp, C#, Java, Javascript(?), Python etc could each be added, but it feels at this point like one of each would be needed, as opposed to continuing to develop until the code is no use to any end-user persuing a single approach.

Built simply with C++, vulkan.hpp and DearImGui it should be as easy to adapt (and even use as an optional UI on top of user's own apps being developed!) as existing tutorial code is to adapt. Admittedly that does not yet help those avoiding this combination.

Synchronization, and seeing under the hood (internal results / metrics eg through queries and the new GPU-assisted validation layer, what compute shaders get up to) is a key part of understanding and working with the Vulkan API, and about the most complicated part of the proposed app. Instead of trying to do everything, the road-map will be focused more on providing for simple tutorials, and teaching accordingly. 

The first prototype only allows for compute (as a proof-of-concept, this approach allows much of the app and most of the forms involved and handling logic etc to be kept to a minimum).

Heavy use is being made of the macro/typedef approach outline by Casey Muratori in his 'special filters' and lister panel blogs for the game "The Witness" [The Witness - Lister Panel](https://caseymuratori.com/blog_0021)
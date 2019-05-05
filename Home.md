# Welcome to YATM!

## What is YATM?

YATM is short for **Y**et **A**nother **T**ask **M**anager. Our goal in building YATM was to provide users with a simple, useful tool for organizing and prioritizing their To-Do lists. All graphics-support for YATM relies on the C++ SFML and Dear ImGui libraries.

## How does it work?

The design for YATM is based on the idea that user-defined tasks have two time-related fields that determine their scheduling order: importance, and urgency. Importance as a factor represents the relative impact of getting a task done _on time_ (e.g. meeting a deadline), while urgency represents the need to get a task done soon, regardless of potential deadlines.

## How do I interact with it?

In the graphical implementation of YATM these factors are represented on an X-Y plane, each from 0 to 10, with importance mapping to the Y axis and urgency mapping to X. Users can create a new task by clicking anywhere in the plane they feel their tasks belong, and then filling out the task details dialog box. Scaling factors can be manually adjusted here, as well!

Adjacent to the graphical interface is the stack interface. This shows the user's live schedule, sorted by evaluated priority of tasks. Just like the graphical interface, users can select tasks here and re-define their characteristics (which may adjust their place in the stack!).

## How does YATM know what matters most?

YATM's priority scheduling is based largely on principles developed for manufacturing processes. In YATM's case, the user is treated as the resource constraint, and tasks are just what they process! Our particularly implementation develops weights based on user input for Importance and Urgency, in addition to making weight considerations based on other defined factors like due dates and estimated task duration.

If you would like to learn more about scheduling algorithms and heuristics, [check out](http://sal.aalto.fi/publications/pdf-files/thas17_public.pdf "Optimal Work Shift Scheduling") [the papers](https://www.researchgate.net/publication/310486959_Scheduling_Heuristics "Scheduling Heuristic") [we used](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.77.5579&rep=rep1&type=pdf "Simple and Integrated Heuristic Algorithms for Scheduling Tasks with Time and Resource Constraints") to develop YATM!

## What's next for YATM?

While YATM was primarily developed for an educational project, there is still much we can do to improve it. Cleaning up classes, resource ownership, simplifying some of the graphics resources, and algorithm enhancements would all be great starting points. Adding features like task categories and tagging with user-defined scaling were also high on our list of to-dos.

At this time, YATM's developers do not have plans for future maintenance... but you never know when plans might change.
The turn component provides control and insight into what is going to happen during the upcoming resolution.

Resources Include:

* (External) Initial Conditions
* (External) Game Stats
* Command Queue

The turn component scenes include:

* Main
* Battlefield View
* Command GUI
* Command Validator

Controls (TBD):

* 'End Turn' button
* Turn Overview Control
* Unit Overview Control

##### Turn Overview Control

The turn overview provides context to the battlefield.
It has markers for major events, and can scrub through the expected resolution, and it can be used to preview all battlefield motion at once.
The previews occur as ghosts on the battlefield.
Any commands beyond the 1 turn of resolution are grayed out, and not considered.

A major event would be a timing factor such as a charge or ranged attack command.

##### Unit Overview Control

The unit overview allows for fine-tuning of a unit's command within a turn.
It provides the time perspective to the battlefield's position perspective, and allows for previewing of commands independent of other units.
The preview occurs as ghosts on the battlefield.

Suggested options include:

* Minimize Effort, take longer but use least energy possible
* Minimize Time
* Insert delay between commands


#### Component I/O

I/O From Server:

* Initial turn state

I/O To Server:

* Turn commands

#### Main

The main scene controls all of the others, everyone talks to main and no other scene.
Multiple scenes use the Game Stats resource however.

Does Selection need to be a thing?
What about hover menus?

#### Battlefield View

The battlefield is the primary turn interface, the renderer of the commands, and is the backdrop of the entire turn component.
It also provides mouse-over information.

* Main inserts initial conditions
* Add new commands as they are finalized
* Main controls render logic, highlights, warnings, etc.

##### Display Initial Conditions

Displays the initial conditions for the turn:

* Unit Placement/Base
* Terrain

##### Display Commands

Displays current commands with an interface to add new commands to display

##### Controllable Rendering

Proposed render commands include:

* Add command node
* Add movement line/arc
* Highlight
* Warning
* Outside of Turn
* Mark Transition in Speed
* Add terrain
* Add tooltip region
* Translate node and children
* Add unit marker
* Denote Speed
* Show ghosts

Want to be able to partially recolor movement paths, be able to recursively translate.

##### Provide Feedback on Object Hovering

Provide signals for when things are hovered over

#### Command GUI

Provides icons for command selection and previews movement commands.

1. Main tells it when to show up and where to be and the stat_id to reference.
1. While active, it captures input.
1. Once a command is finalized, it reports it to main.

##### Position Node

Nodes surrounded by icons for adding commands

* Halt - If selected, no further march movement following node, otherwise always going forward as default
* Reposition
* Rotate
* Wheel - two separate icons
* Arc - Two Separate icons
* Future Action - a future action could be shown in a uniform place

##### Move Edge

Has Speed selector

Speed choices limited by start speed, time on edge, move type, and unit stats.

#### Command Validator

1. Main asks it to review command queue, and possible preview command
1. It reports any warnings
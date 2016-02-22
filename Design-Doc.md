#ASQ Question Editor Design document

##Goals
* **Create questions through a Graphical User Iterface for all existing ASQ question types**
* **Generate HTML for the created questions**
* **Save questions to ASQ**. This about POSTing the created questions to ASQ.



##Requirements
* **Easy to extend for new question types**
* **Allow to manually tweak the HTML** Nothing offers more control than raw HTML and CSS, so it should be easy to:
	* Edit the auto-generated HTML
	* Preserve manually edited code. This is not trivial and it's something that for example TinyMCE messes up all the time.	
* **Automate the process of creating a GUI for question type parameters**. Each question type has one more parameters. For example an `asq-text-input-q` question can have a *stem*, a *solution*, and a *placeholder* text. An `asq-highlight-q` question type has a *stem*, one or more *highlight tasks*, the *code* to highlight and a *solution*. We should create the necessary abstractions that allow us to model both question types' parameters so that the editor automatically generates as much of the UI as possible.
* **Manually override automated UI generation for more complex tasks**. An example can be `asq-highlight-q` which needs both 
* **Automatically Inject HTML** Instead of having the authors to manually copy paste the auto-generated HTML, it would make much more sense to inject it to the presentation. If the presentation is a PDF, it could generate an ID for ASQ and then ASQ would inject it.


##Existing solutions
* [Polymer Designer](https://github.com/Polymer/designer/). Unfortunately it's not yet ported to Polymer 1.0
* [asq-highlight-q editor](http://asq.inf.usi.ch/elements/asq-highlight-q-editor/editor.html). GUI editor for the `asq-highlight-q` question type.
* [google forms](https://www.google.com/forms/about/)
* [ASQ-Editor](https://github.com/ASQ-USI/ASQ-Editor)

## Nice to have

* Collaborate with a presentation authoring GUI Editor.
* Packaged as both a Web app and a standalone app (electron)

## State of the art survey
* Look for other existing solutions

## Proof Of Concept Apps
* Demo with the most important question types:
 * [`asq-text-input-q`](https://github.com/ASQ-USI-Elements/asq-text-input-q) 
 * [`asq-multi-choice-q`](https://github.com/ASQ-USI-Elements/asq-multi-choice-q) 
 * [`asq-js-function-body-q`](https://github.com/ASQ-USI-Elements/asq-js-function-body-q) 
 * [`asq-highlight-q`](https://github.com/ASQ-USI-Elements/asq-highlight-q) 
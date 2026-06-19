We are reviewing [ATAG2.0](https://www.w3.org/TR/ATAG20/) section by section to understand what areas need revision for ATAG 2.0, what still holds true, and what new areas require documentation as we incubate the next version of ATAG. 

## General Notes (unrelated to a specific section)

* May need to follow the review of ATAG 2.0 with a review of the WCAG 3.0 Draft in order to see where the documents align, overlap, or where there might be missing considerations on either side. 
* Need to explore the concept of error prevention/communication of cost or change as a guideline. 
* Concept of transparency of the authoring workflow.

## Part A: Make the authoring tool user interface accessible

The following are notes or recommendations for each principle discussed in Part A. 

### Principle A.1 - Authoring tool user interfaces follow applicable accessibility guidelines

ATAG 2.0 Revisions:
* Update link references from WCAG 2.0 to WCAG 2.2.
* Add reference to Principle A.3 to introductory notes when third-parties are mentioned to clarify that user preferences will be explained and are separate from third-party tools.

Future ATAG Considerations: 
* Add an additional criteria for AI-based authoring tools clarifying what the editing interface is and any accessibility implications. This needs to consider both the chat interface, the output, and communication of the process of authoring in an accessible way. 
* Need a clear definition of authoring tools under the new authoring models, and likely clear definitions of content, authoring, etc. 
* Proposal (from Miriam): "Guideline A.1.3: (For the authoring tool user interface) Ensure that conversational and generative AI functionality is accessible and that AI content/output can be part of the interface and make the interface change dynamically" (potentially helpful to reference [Natural Language Interface Accessibility User Requirements](https://www.w3.org/TR/naur/) for conversational UIs).

### Principle A.2 - Editing-views are perceivable

Future ATAG Considerations:
* Combining A.1 and A.2 since many tools now conflate the authoring interface and the editing interface into a single experience, and it would be more accurate to explain these as a single unit. 
* Adding a guideline for making the process AI/LLMs go through to generate content perceivable (see Miriam's suggestion above)

### Principle A.3 - Editing-views are operable

Group feels this principle is mostly covered by WCAG, some more discussion to have whether we refer directly to WCAG or provide an "ATAG" interpretation of WCAG principles. 

Future ATAG Considerations: 
* What do we need to add to include cognitive disabilities, particularly around areas like session time outs or the cognitive aspects of using authoring tools? 
* May need to add considerations for AI/LLM authoring tools that include notifications or information on status, available memory/context, steps in the process, etc. 
* Do we need a secondary definition of content that distinguishes content generated automatically by a computer process and content generated through human means?
* For timing, LLM interfaces can sometimes move quite quickly, are there consideration for how to manage that for accessibility? 
* Error prevention in terms of communicating cost or cost implications of a decision or workflow (tokens used for example). 
* Considerations for user preference settings and how to communicate different needs for transparency or information. 
* Accessibility of version control and document history 
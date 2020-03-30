# Structured Assurance Case Metamodel Editor

The Structured Assurance Case Editor provides a graphical editor for easier specification of of [SACM](https://www.omg.org/spec/SACM/) instances and editor support for the correct usage of SACM model patterns. The editor mostly conforms with the concrete syntax for the argumentation metamodel defined in the [official specification](https://www.omg.org/spec/SACM/2.1/Beta1/PDF).

- [Structured Assurance Case Metamodel Editor](#structured-assurance-case-metamodel-editor)
  - [Getting Started](#getting-started)
    - [Requirements](#requirements)
    - [Installation](#installation)
  - [Project Structure and Cohesiveness](#project-structure-and-cohesiveness)
  - [Concepts and Extensions](#concepts-and-extensions)
  - [Usage](#usage)

## Getting Started

### Requirements

At least the following plugins and features should be installed in your eclipse instance before launching the SACM editor is possible:
 - Eclipse Sirius >= 6.3.1
 - Eclipse Modeling Framework (EMF) + Ecore >= 2.17
 - Eclipse OCL >= 5.10
 - Eclipse GEF

A basic understanding of the Eclipse Sirius Project can be helpful when using or modifying this project. Therefore reading the ["Get Started" Sirius guide](https://www.eclipse.org/sirius/getstarted.html) is recommended.

### Installation

To use the SACM Sirius Editor in Eclipse, you either have to build and install the packages: *sacm*, *sacm.edit*, *sacm.editor*, *sacm.design* and *sacm.design.extensions* or open these projects in an eclipse instance and start them in a Eclipse Application Runtime instance.

Before building the project most of the code for the SACM Metamodel has to be generated. For this open the SACM Genmodel at: */sacm/model/sacm.genmodel*, perform a right click on the topmost element ("Sacm") and select the "Generate All" option from the context menu. After Eclipse is finished with the generations the projects sacm.editor and sacm.tests should have been created automatically and the sacm project will most likely report a problem such as: "The type SACMElementImpl is already defined".
This problem occurs because of a custom SACMElementImpl in *src/org.omg.sacm.impl/*. To resolve simply **delete the *generated* SACMElementImpl.java file** at: *src-gen/org.omg.sacm.impl/*. This should resolve all problems with the generated code and the project should be ready for usage.

## Project Structure and Cohesiveness
 
 This project is structured in three main parts:

 | Projects & Contents| Description |
 | ------------------- | :----------- |
 | Sacm Metamodell:<br>- sacm (Metamodel)<br>- sacm.edit (part-generated)<br>- sacm.editor (generated)<br>- sacm.test (generated) | The SACM Metamodell as an Ecore EMF Metamodel<br> with generated model editors and representations.|
 | Sacm Sirius Diagram Description:<br>- sacm.design | This project contains the Sirius Viewpoint<br> descriptions of the SACM Editor.|
 | Sacm Sirius Extension Classes and Type:<br>- sacm.design.extension| Here additional Graphical Editing Framework (GEF)<br> extensions for the editor are supplied to Sirius via the <br>appropiate Eclipse extension points. This includes<br> specific node implementations for AssertedRelationships<br> as a custom edge implementation to extend the <br>decorator types possible with Eclipse Sirius |

The projects Sacm Sirius Diagram Description and Sacm Sirius Extension classes both depend on the Sacm Metamodel and therefore need this project either installed in the current Eclipse instance or provided on the workspace. Apart from that both projects don't depend on each other, albeit the changes of the Extension project don't become visible without the Diagram Description being deployed.

## Concepts and Extensions

The main component of the SACM diagram editor is the diagram description at */sacm.design/description/sacm.odesign* where two different diagram types are described, the Assurance Case Diagram and the Argumentation Diagram. While the nodes and edges in the Assurance Case Diagram are solely defined and styled within the diagram description, the Argumentation Diagram defines all needed elements in the diagram description but relies on the *sacm.design.extension* for additional style and behavior adaptions.
This is achieved by introducing custom diagram element implementations to Sirius using the *org.eclipse.gmf.runtime.diagram.ui.editpartProviders* extension point. The so provided EditPartProvider implementation is then called by Sirius on each diagram element creation and can determine the type of class that should be instantiated for the given diagram element. This way the extension project can substitute all nodes that represent an AssertedRelationship and all edges representing a connection to any AssertedRelationship with the respective custom node/edge implementation.

The custom node type supplied is the *sacm.design.extensions.parts.CustomRelationshipNode*. It extends the Sirius *DNodeEditPart* and only adapts the NodeFigure with a custom paint routine and the anchor provider for all types of connections. To adapt either the representation or the calculation of anchor points of any AssertedRelationship shape the respective RelationshipShape in *sacm.design.extension.parts.shapes.\** can be adapted. The current shapes are by default oriented to the right (if no target is connected) and are otherwise rotated in the direction of the target and scaled to fit the area of the node. Further shapes could theoretically be added simply by implementing the RelationshipShape interface and adapting the RelationshipFactory.

As Sirius currently only provides 11 arrow decorators to choose from (which do not satisfy the SACM requirements) and no straightforward way to provide additional decorators via extension points or description modelling, custom GEF Edges were implemented to match the SACM depiction requirements (*sacm.design.extensions.parts.CustomSACMEdge*). The custom edge basically defines multiple different arrow decorators and overrides the default source or target decorator upon refresh with a custom one fitting relation type and the *isCounter* Boolean attribute.

To add further elements to the existing diagrams or create new SACM diagrams, the *sacm.odesign* diagram description can simply be extended by the appropriate description.
To adapt or extend the "import from Library/Package" mechanics the *sacm.design.SACMElementCopier* can be modified.

## Usage

After successfully installing the SACM metamodel editor, create a new eclipse modeling project, open the representation *.aird* file (preferably in the Sirius perspective) and create a new *sacm::package::AssuranceCasePackage*. A new Assurance Case Diagram can then be created either with the *New...* Representations Button or by right clicking the AssuranceCase Package and selecting *New Representation->new Assurance Case Diagram*. 

![Representation of an Assurance Case Diagram](./img/AssuranceCaseView.png)
*Representation of an Assurance Case Diagram*

The Assurance Case Diagram Editor allows the simple creation of Argument Packages as well as Bindings and Interfaces with the package tools on the right hand side of the editor. To comfortably alter the descriptive labels of a package element simply click the text label twice (with a small delay in between) and type a new description. Bindings in-between multiple packages are displayed as an *ArgumentPackageBinding* that has directed associations towards all packages references in it's "*Participant Package*" attribute. With a double click on an existing package a new Argumentation Diagram is created if none exists or otherwise an existing representation is opened. A package with an existing diagram is denoted by a small diagram icon on the bottom right corner of the ArgumentPackage symbol.

![Representation of an Argumentation Package Diagram](./img/ArgumentationPackageView.png)
*Example of an Argumentation Package Diagram*

The Argumentation diagram provides a number of tools to make argumentation structuring as easy as possible. The first section of the tools palette (on the right hand side of the diagram) contains all of the "Model Elements Creation" tools, meaning these tools create new elements on the canvas. With these tools ArgumentAssets such as *Claim*, *Artifact Reference* and *Argument Reasoning* elements can be created as well as all types of *AssertedRelationships* of the SACM Metamodel. All AssertedRelationships are by default initialized with the *AssertionDeclaration::asserted* status, meaning they are represented with a circle on the canvas upon creation. All properties of the Argumentation diagram elements can also be adapted in the eclipse properties tab, as is customary within  the eclipse modeling framework tools.

The "Asserted Relationships" tools concern all associations in the argumentation diagram. With the "Set Target" and "Add Source" tools the *target* attribute of an AssertedRelationship element can be set or replaced and an additional element can be added to an AssertedRelationship's *sources* attribute. To use the tool after activating it, first the AssertedRelationship element, where the attributes shall be modified, has to be clicked before the new target/source element can be selected (by click). If an edge from an AssertedRelationship element to a target has to be re-routed, instead of deleting and re-creating the edge, the endpoint of the edge can simply be grabbed and assigned to a new element (by dropping it there). The "Set MetaClaim" tool sets the *metaClaim* attribute of a *Claim* element. It is used by first selecting the Claim element where the attribute should be modified and then any Assertion element. The MetaClaim edges can be re-reroutes similar to the  AssertedRelationship target edges. The "Set Reasoning" tool allows to connect an AssertedRelationship with an additional ArgumentReasoning element. Fist select the Asserted Relationship before clicking the desired ArgumentReasoning to add it as reasoning to the association.

![The AssertedRelationship elements are always rotated towards the target.](./img/RelationshipRotation.gif)
*The AssertedRelationship elements in the argumentation diagram are always rotated along the connecting edges and pointing towards the target element*

Finally the  "Import" tools palette provides the possibility to import selected or grouped elements from other packages/libraries. This feature is provided to make referencing and implementing predefined SACM patterns as easy as possible. To import (or implement) a number of predefined elements from the same SACM Assurance Case Package simply click the "Import from Package" tool and select a number of elements from the presented List.

![Import dialog for "Import from Package".](./img/ImportFromPackage.png#)
*Exemplary import dialog for the tool "Import from Package"*

The selected SACM elements will then be copied into the current diagram and modified according to the SACM specification: the attribute isCited is set to true and the reference citedElement refers to the original element the copy was derived from. Imported elements can then be implemented and adapted with all the other tools of the Argumentation diagram. All Groups and ArgumentationPackages that are selected in the wizard ("Import from Package") are not copied directly into the current diagram but all their aggregated SACM elements will be copied, meaning elements that were grouped within an ArgumentGroup can be imported by simply selecting the ArgumentGroup in question. The "Import from Library" tool differs from the "Import from Package" functionality only by asking for an external model instance or library from where elements should be imported before the selection wizard is displayed. Using this tool patterns can not only be referenced/implemented from within the same package but also external pattern libraries.

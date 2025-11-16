# Introduction

This document is about explaining and understanding the conceptual limitation of ontology, in particular due to some identified conflation when trying to capture system design of a product in OWL, which lead to non decidability because of constraints put on meta classes.

This conflation is explained in the first chapter explaining an exercise performed with an LLM in order to produce an ontology.

The next chapters are then exploring the reasons and origines of such a conflation, in order to make emerge what can be done when having to deal with interoperability of applications involve in PLM, MBSE or EA, in close relationship with complexity, holons and whole part capture in system/product modeling.

# An attempt for creating an ontology in OWL for car product

...

With such a response, we are facing conflation, in theory, related to the class concept. Something playing a role become often an instance of this role. "C'est en forgeant qu'on devient forgeron": it is by forging that one becomes a blacksmith.

This is all about the  "Role-as-Class Debate", with two ontological perspectives:

1. Role as Relationship (what I did)

Person --playsRole--> Blacksmith

John --playsRole--> Blacksmith

Blacksmith is NOT a class

It's a role that persons play

One entity, multiple roles simultaneously

2. Role as Class

Person ⊆ Entity

Blacksmith ⊆ Person

John : Blacksmith

By forging, John BECOMES a Blacksmith (instance of Blacksmith class). Role is reified as a class and we have the ontological commitment: John IS-A Blacksmith


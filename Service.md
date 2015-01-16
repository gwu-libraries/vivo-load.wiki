Service data
------------

Committees, consulting, and other service will not be processed.

**Need to find/create mapping for media appearances.**

Professional membership
=======================
* _Service Name_ are modeled as Organizations.
* _Position CD_ is used to determine the label of the Service Provider Role.
* _Contribution End Year_ contains a large number of "1900" values.
* _Contribution Type_ is ignored.
* Entries without a _Service Name_ or _Position CD_ are ignored.

Editorial service
=================
* All editorial service is modeled as Reviewer Role, regardless of whether editor, reviewer, or other.
* _Service Name_ are modeled as Journals.  Most of these appear to be journals, but some clearly are not (e.g., NSF, DOE).
* _Position CD_ is used to determine the label of the Reviewer Role.
* _Contribution Type_ is ignored.
* Entries without a _Service Name_ or _Position CD_ are ignored.

Awards
======
* _Title_ is used as the name of the Award.  Some of this data is inconsistent (e.g., "Awarded the title of Senior Research Fellow").
* _Service Name_ is modeled as the name of the Organization conferred the award. The values in this field are inconsistent (e.g., "Doctorate Research, University of Toronto" and "Ultrasound Detection System for Shoe Explosive").

Presentations
=============
* _Title_ is used as the name of the Presentation.
* _Service Name_ is used as the name of the Conference.  Many of the values are not conferences.
* _Collaborators_ has some values, but is ignored.
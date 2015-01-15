Service data
------------

So far, only professional membership and editorial service is handled.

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


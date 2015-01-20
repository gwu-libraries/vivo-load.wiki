Research data
-------------

So far, only books, academic articles, patents, and grants are handled.

Documents
=====
* The faculty is added as an author (even though that may not be the correct role).  No other contributors are known.
* _Title_ is used as the label of the Document.
* When present, _Contribution Start Year_ and _Contribution Start Month_ are used as the DateTimeValue of the Document.
* _Additional Details_ contains some potentially useful information (e.g., ISBN), but the field appears to be unstructured.
* __No other information about the Document is known__.  This includes critical metadata like the name of the journal or any sort of identifier.

###Books
* Books have a _Research Group CD_ of LIT_BOOK.  All books are mapped to Book, regardless of _Contribution Type_.

###Academic articles
* Academic articles have a _Research Group CD_ of LIT_PUBLICATION and _Research Group CD_ of GW_RESEARCH_TYPE_CD1 (refereed article) and GW_RESEARCH_TYPE_CD8 (other).  Other values of _Research Group CD_ are not handled.

Patents
=======
* The faculty is added as assignee of the Patent.
* _Title_ is used as the label of the Patent.
* When present, _Patent_ is used as the patent number.
* Only patents with a _Patent Status CD_ of "GW_PATENT_STATUS_CD1" (Accepted) are used.  All others (Submitted, Pending, Other, and blank) are ignored.

Grants
======
* Based on _Grant Status CD_, only awarded or closed grants are included.
* The faculty is added as assigned a Role on the Grant based on _Grant Role CD_.  No other collaborators on the grant are known.
* _Contribution Type CD_ is ignored.
* When present, _Contribution Start Year_ and _Contribution Start Month_ are used as the Start of the DateTimeInterval of the Grant.  _Contribution End Year_ and _Contribution End Month_ are always blank.
* _Award Amount_ is uncontrolled, but is normalized by extracting only digits.
* __No other information about the Grant is known__.  This includes critical metadata like the organization that awarded the grant.
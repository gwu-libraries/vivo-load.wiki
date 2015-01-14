Research data
-------------

So far, only books, academic articles, and grants are handled.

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
* Academic articles have a _Research Group CD_ of LIT_PUBLICATION and _Research Group CD_ of GW_RESEARCH_TYPE_CD1.  Other values of _Research Group CD_ are not handled.

Grants
======
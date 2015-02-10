Research data
-------------

So far, only books, academic articles, patents, and grants are handled.

Documents
=====
* The faculty is added as an author (even though that may not be the correct role).
* Contributors to the document may be listed in _Authors_. However, this data is uncontrolled and formatted in multiple ways and therefore is not modeled.
* _Title_ is used as the label of the Document.
* When present, _Contribution Start Year_ and _Contribution Start Month_ are used as the DateTimeValue of the Document.
* _Additional Details_ contains some potentially useful information (e.g., ISBN), but the field appears to be unstructured.
* __No other information about the Document is known__.  This includes critical metadata like the name of the journal or any sort of identifier.

###Books
* Books have a _Research Group CD_ of LIT_BOOK.  All books are mapped to Book, regardless of _Contribution Type_.
* _Named_ generally contains the publisher.  However, the data often contains other values (e.g., "Boulder, CO: Westview Press" and "5th Ed). Philadelphia, PA: Lippincott.").  

###Academic articles
* Academic articles have a _Research Group CD_ of LIT_PUBLICATION and _Research Group CD_ of GW_RESEARCH_TYPE_CD1 (refereed article) and GW_RESEARCH_TYPE_CD8 (other).  Other values of _Research Group CD_ are not handled.
* _Named_ generally contains the journal.

Patents
=======
* The faculty is added as assignee of the Patent.
* _Title_ is used as the label of the Patent.
* When present, _Patent_ is used as the patent number.
* Only patents with a _Patent Status CD_ of "GW_PATENT_STATUS_CD1" (Accepted) are used.  All others (Submitted, Pending, Other, and blank) are ignored.

Grants
======
* Based on _Grant Status CD_, only awarded or closed grants are included.
* The faculty is added as assigned a Role on the Grant based on _Grant Role CD_.
* Contributors to the grant may be listed in _Authors_. However, this data is uncontrolled and formatted in multiple ways and therefore is not modeled.
* _Contribution Type CD_ is ignored.
* When present, _Award Begin Date_ and _Award End Date_ are used as the interval of the Grant.
* _Award Amount_ is uncontrolled, but is normalized by extracting only digits.

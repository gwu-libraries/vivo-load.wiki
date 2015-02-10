Faculty data
------------

* The Faculty spreadsheet may contain multiple entries for a faculty member, with most information being duplicated.
* _Faculty ID_ is used as an identifier for a faculty.  _Faculty ID_ is available in all of the other tables.
* When present, _Department_ is associated the Home Department property in the local ontology.
* Departments and Colleges are created from _College Name_ and _Department Name_.
* _Personal Statement_ is sparsely populated.
* The data in _Room Number_ is uncontrolled (e.g., "601 U", "601U", "601-U", "Suite 601U").
* The data in _Building Name_ is uncontrolled (e.g., "Funger Hall", "Funger").
* The data in _Address_ is inconsistent.
* The data in _City_ is uncontrolled (e.g., "Washington", "WASHINGTON", "Washington, DC", "Washington DC", "DC").
* The data in _State_ is uncontrolled (e.g., "DC", "D.C.", "D. C.", "District of Columbia", "District of Colombia").
* The data in _Country_ is uncontrolled and sparsely populated (e.g., "USA", "U.S.A.", "United States").
* _Email_ is ignored.  _User Name_@gwu.edu is used as the email.
* Formatting of _Fixed Line_ and _FAX_ is inconsistent (e.g., "(202)994-3234", "202.994.3234").
* The data in _Area of Scholarly Interest_ is uncontrolled.  It is often a list, but the list delimiter is indeterminate (for example, "Northern European Art (Late Gothic-18th Century), Art of Portugal, Spain, and their Colonial Dominions" or "Medical imaging and image analysis; pattern recognition and computer vision; applications").  A Concept is created for each entry and is associated as a research area of the Faculty.
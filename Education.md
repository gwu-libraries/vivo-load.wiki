Education data
--------------

So far, only degree conferring education (undergrad, grad, doctoral) is handled.  Non-degree conferring education (post-grad, post-doc, clinical, other, blank) is not yet handled.

Degree conferring education
===========================
* Degree conferring education has a value of GW_DEGREE_TYPE_CD1, GW_DEGREE_TYPE_CD2, or GW_DEGREE_TYPE_CD3 for _Degree Type CD_.
* Entries without a value for _Institution_ are ignored.
* The data for _Institution_ is uncontrolled.  Some entries include location in addition to the organization name.
* All entries in _Institution_ are treated as Organizations, since the specific type of Organization (e.g., College, University, School) is not known.
* The Major is taken from _Program_ if _Major_ is not provided.
* _Degree Type_ is ignored.
* _Additional Details_ is ignored.
* The data in _Degree_ is uncontrolled.  An Award Degree is created for each unique value of _Degree_ (rather than mapping to VIVO's Award Degree instances.
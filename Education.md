Education data
--------------

* Entries without a value for _Institution_ are ignored.
* The data for _Institution_ is uncontrolled.  Some entries include location in addition to the organization name.
* All entries in _Institution_ are treated as Organizations, since the specific type of Organization (e.g., College, University, School) is not known.
* _Degree Type_ is ignored.
* _Additional Details_ is ignored.


Non-degree conferring education
===========================
* Non-degree conferring education has a value of GW_DEGREE_TYPE_CD4, GW_DEGREE_TYPE_CD7, or GW_DEGREE_TYPE_CD8 for _Degree Type CD_.
* All non-degree conferring education is modeled as PostdoctoralTraining, since specific type (e.g., MedicalResidency) cannot be determined.
* The description of the education is taken from _Program_ if _Degree_ is not provided.

Degree conferring education
===========================
* Degree conferring education has a value of GW_DEGREE_TYPE_CD1, GW_DEGREE_TYPE_CD2, or GW_DEGREE_TYPE_CD3 for _Degree Type CD_.
* The Major is taken from _Program_ if _Major_ is not provided.
* The data in _Degree_ is uncontrolled.  An Award Degree is created for each unique value of _Degree_ (rather than mapping to VIVO's Award Degree instances.
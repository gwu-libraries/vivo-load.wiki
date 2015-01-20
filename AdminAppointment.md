Administrative appointment data
-------------------------------

* _College Name_ or _Department Name_ may be blank.  _Department Name_ may contain the value "No Department".
* The Organization that the appointment is related to taken to be the Department if _Department Name_ is provided, otherwise College if _College Name_ is provided, otherwise GWU.
* _Title_ may be blank.  When present, it is used as the label if the appointment.  When blank, the _Rank_ is used as the label.
* _Appointment Type_ is ignored, because it does not seem to accurately correlate with the organization that the appointment is related to.
* _Start Term_ and _End Term_ is used to determine the interval of the appointment.  Only values in the format "Spring|Summer|Fall YYYY" are parsed.
* _Additional Details_ is ignored.
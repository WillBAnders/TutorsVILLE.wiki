`Member(name, email*, phone, password, galleons)` <br>
`Tutoring(id*, email, classCode, className, price, rating, availability)` <br>
`Class(code*, name*)` <br>


Notes:
* Asterisk is for unique identifier 
* Class codes are not unique (thinking of special topics) and class names are not unique (masters vs bachelors classes)
* Galleons is in place of what the currency will be called, just a placeholder
* Since a person can be a student and a tutor, they can have both roles, everyone is a member, but only some are in the tutoring table as a tutor
* Tutoring id is for the class+tutor combo, not unique to the class or tutor themselves
* Class table will have the list of all classes, although I may see reason to cut it if it becomes obsolete without extra attributes

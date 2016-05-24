Scipion objects can be composed of several attributes and when an object is stored in the database it is necessary to store every attribute of the object. The attributes of an object can be single python objects (such integer or float) or other objects that are also composed of several attributes (that is, objects can be nested). This mapper is meant to store objects that can be thought of as structures with fields or other structures inside it.

Every subclass (set, list, pointer, etc...) of the class object has its own attributes, and also new attributes can be added dynamically to any instance of a subclass. If a new attribute is added to the subclass it is treated as it was declared in the subclass definition. When an object is stored in the database, all its attributes are “discovered” from the object instance and stored one per row in the database.

The image shown below describes the object structure:



All object attributes are stored in the same database and every object attribute is stored in a single row. For every row a set of fields are stored for every attribute:
	
* _id_: unique identifier of the attribute.	
* _parent_id_: parent identifier of the attribute.
* _name_: name of the attribute in the object. If the attribute is a child then this field is built concatenating the ancestors of the attribute and ending with its name (see figure below). If the attribute is the root (first row in the 	image) then the name of the object is stored.	
* _classname_: class type of the attribute.
* _value_: value of the attribute.
* _label:free_ text to tag the attribute.
* _comment_: free text to describe the attribute.
* _creation_: creation date of the object.

When storing the object, the value of the column “name” of a child attribute is built dynamically to keep trace of the child-parent relationship.

The image depicted below shows the structure of the table and an object stored in it:

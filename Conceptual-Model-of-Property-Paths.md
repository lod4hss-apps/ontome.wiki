
![conceptual_model_paths](https://github.com/geovistory/ontome/assets/22451515/4fa834f0-b62f-42b3-a978-609d1b2b172b)

Le fichier Drawio
[conceptual_model_paths.zip](https://github.com/geovistory/ontome/files/14052348/conceptual_model_paths.zip)



# Classes with Relationhips

Relationships will be associated to their domain class 

## Domain

Domain of discourse of collections of classes and properties. For instance: biographical information about persons; enconomic activity, etc.

A domain comprises sets of application profiles or of property paths that provide classes and properties allowing to model the domain of discourse under consideration.

A domain has no versions but a description, one or more labels, etc.

A domain belongs to one and only one project. It can be used and added to different projects.

A domain comprises subdomains that can be mor specific. And also defined in other projects (?). A property 'domain type' could be used to distinguish them.



### belongs to project

Associates the domain to the project it belongs to.


### used by project

Associates the domain to one or more projects using it.


### has subdomain

Associates a more specific domain to a more general one. 


## Property Path

A property path is a collection of properties starting from a class and leading to another class in a unique walk. 

They are _versioned_ and have a similar function as profiles have.

Paths belong to projects.

### path belongs to project

Associates a property path to the project it belongs to


## Property Path Version

A property path version, used to associate classes and properties.





## Class Version in Path

This class comprises associations of class versions to paths.

A property with integer value can state the position in path (not necessarly needed).


### class version belongs to path version

Associates the Class in Path to the Path Version


### refers to class version

This property associates a Class in Path



## Property Version in Path

This class comprises associations of property versions to versions of paths.



### property version belongs to path version

Associates the Class in Path to the Path Version


### refers to property version

This property associates a Property Version to the Property Version in Path class


### has class in path domain

This property associates a Property Version in Path to its domain class

### has class in path range

This property associates a Property Version in Path to its range class


## Mapping to Path

This class expresses the association between different property paths. 

This can be applied to different use cases and to different projects:

* map shortucts
* express equivalence of paths in different namespaces
* ...

The use cases should be further discusses and defined


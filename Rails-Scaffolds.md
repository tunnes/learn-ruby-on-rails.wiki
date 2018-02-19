**Rails Scaffolds**

To expedite the CRUD process the framework Rails uses rake tasks the generate scaffold is one like meta programing the creates by command line the models, views, controllers and tables of application. To make this Rails needs that you use CoC correctly with the names in plural or singular see bellow:

````shell
rails generate scaffold <model-name-in-plural-and-camel-case> <attribute>:<type-of-attribute> ...
````
````shell
rails generate scaffold Contact name:String
````
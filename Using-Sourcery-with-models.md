## Introduction

[Sourcery](https://github.com/krzysztofzablocki/Sourcery) is a code generator for Swift, built on top of Apple's own SourceKit. It’s an open-source project created by Krzysztof Zabłocki 

Sourcery allows you to generate boilerplate code automatically. 
It parses your code and gives you detailed information about it (variables, methods, their types, names, etc.), that can be used to generate boilerplate code and to get rid of repetitive tasks.

Sourcery works with stencil templates. (also with swift and javascript)

## Why we use it

Because Vapor models have a lot of convenient protocols that they can conform, there’re a lot of same code, that could be generated for us automatically. 

`AutoModelGeneratable.stencil` template has been created for that purpose.

## Installation

Open terminal and run this command to install Sourcery using brew.

<!-- Separate code from list -->

Download Mint Package manager
<!-- Separate code from list -->
`brew tap yonaskolb/Mint https://github.com/yonaskolb/Mint.git`
<!-- Separate code from list -->
`brew install mint`
<!-- Separate code from list -->
Download latest Sourcery package with Mint
<!-- Separate code from list -->
`mint install krzysztofzablocki/Sourcery`

## Usage

Sourcery uses annotations for passing arguments in template.
This makes using sourcery really flexible. 

In order to tell sourcery that we want to generate code for our Vapor model, add this annotations above class definition:
<!-- Separate code from list -->
    // sourcery: AutoModelGeneratable
    // sourcery: toJSON, fromJSON, Updateable, Preparation
    class SomeClass: Model {

    }

**`AutoModelGeneratable`** annotation is required and will generate code for `Keys` structure, `static var entity` property(for DB table name) and `RowRepresentable` protocol.
**`toJSON`**, **`fromJSON`**, **`Updateable`**, **`Preparation`**,  **`ResponseRepresentable`**, **`Timestampable`** are optional and will generate appropriate protocols for each annotation.


If model has relations we need to tell our template what relation is used on variable(because relations can't be automated). Under variable add annotation:

- For parent relation 
<!-- Separate code from list -->
     // sourcery: relation = parent, relatedModel = User, unique = true 
     var userId: Identifier 

- For foreignKey relation 
<!-- Separate code from list -->
    // sourcery: relation = foreignKey, relatedModel = City 
    var cityId: Identifier

`relatedModel` is required annotation, other annotations are optional and has default values(defaut for `relation` is `foreignKey`, for `unique` is `false`)

**Handling nested JSON Fields**

Model JSON representation can have nested JSON fields for its relations. 
For this purpose we have `nestedJSONField` annotation. Template will use `city` as field name and use `city()` function in your model for getting related model. If function is called `registrationForm`, field name will be snake case automatically(`"registration_form"`)
<!-- Separate code from list -->
    // sourcery: relatedModel = City, nestedJSONField = city
    var cityId: Identifier

**Auto enum generation support**

Also if model has enums they can also be generated. For example, enum variable with two cases: video and slide, would be annotated like this: 
<!-- Separate code from list -->
    // sourcery: enum, video, slide 
    var type: ContentType

**Time to generate code**

After this, run `SourceryGenerator.command` script that will generate code in new file and will place it in model's folder.(Model must have necessary variables and initializer for them)

If you use Xcode, do not forget to add generated file to project and choose `App` as target membership for it. 
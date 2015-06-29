Inselect supports user-defined templates using [YAML](https://en.wikipedia.org/wiki/YAML) - a format that is relatively easy to understand and edit.

Some example templates for current NHM projects are available in a [GitHub repository](https://github.com/NaturalHistoryMuseum/inselect-templates). 

You can get the latest release of all these templates from [GitHub](https://github.com/NaturalHistoryMuseum/inselect-templates/releases) - simply download the latest zip file and extract it to somewhere convenient. In Inselect - 'Edit' / 'Select template’ allows you to pick a .inselect_template file.  ‘Edit' / 'Default template’ selects the built-in ‘Simple Darwin core terms’ template that was used in previous release of Inselect.

## Contributing template files
For the same reasons as making our software open-source, we think that there is great benefit in having the template files public and easily accessible and we propose to add templates for your workflows, should you require them, to the [GitHub repository](https://github.com/NaturalHistoryMuseum/inselect-templates/releases). Having all the template files in this repository makes it possible for a future release of Inselect to connect to the GitHub repository and directly fetch the current versions of templates, which will make it easier to disseminate changes in templates and to keep computers in sync.

## Core Template Data
There are five top level keys:
* **Name** - the name of the template as it will appear in Inselect
* **Thumbnail width pixels**
* **Cropped file suffix**
* **Object label** - the naming convention of cropped files (which can refer to field values)
* **Fields** - data entry fields for the Inselect user (see *[Fields](#fields)

## Fields
Fields allow a user to record data about an image in the Objects view. They can consist of the following:
* Name - **(Mandatory)**
* Label - **(Mandatory)**
* [URI](https://en.wikipedia.org/wiki/Uniform_resource_identifier) - **(Optional)** Used for defining a specific syntax or a namespace (e.g. Darwin Core classes)
* Mandatory - **(Optional)**
* Choices with data - **(Optional)**
* Regex parser - **(Optional)**
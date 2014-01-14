subrecord models
* which are visible on which views?
* list view
* detail view
  * different for different tags?

subrecord fields

* validation
  * some fields might need to be validated specially
* serialization
  * s/validated/serialized to JSON/
* display
  * in table
  * in modal
  * sorting

    This is implemented as a _sort attribute on the model.
    https://github.com/openhealthcare/elcid/blob/master/elcid/models.py#L45

adding new records
* workflow
* UI

search
* which fields are searched, and how?

tagging
* should these be in the database?

discharge
 * Custom discharge workflow
   Implementations can include their own Angular application files indicated in [settings](https://github.com/openhealthcare/opal/blob/master/opal/views.py#L227)

visibility of records

when are records visible?

deployment name
(Passed through from [settings](https://github.com/openhealthcare/opal/blob/master/opal/views.py#L226))

Brand 
* stylesheets
* Brand name 
  Comes from OPAL_BRAND_NAME [setting](https://github.com/openhealthcare/elcid/blob/master/elcid/settings.py#L211)
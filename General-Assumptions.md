The follow is a list of general (non-security) assumptions that have been made as part of the project's architectural design:

- **Dictionary**
  - The number of items in the dictionary will never be longer than the maximum allowable limit in a query by Supabase
  - The dictionary can be extended, but at minimum, must contain certain required terms (e.g. protocols or types) which the front-end requires to function
- **Places** and **Events**
  - GeoJSON is the primary field, with a geometry auto-generated and stored for the purposes of geospatial indexing and analyses
  - Originally this was the the other way around (geography (geometry) as primary, with an auto-modified GeoJSON)
  - However, as the front-end is most likely the primary way to interface with this data, it made sense to have easily usable and modifiable GeoJSON.
  - The main downside is that it's harder to edit geospatial information at a database level, e.g. natively QGIS or similar on the database
  - This decision could be revisited again if the use case for direct geography/geometry modification becomes apparent
- General
  - "initialValues" provided for forms use the TypeScript "Partial" utility type, enabling the creation of initial values that aren't possible to submit (as in, user action is required to make the form possible to submit because one or more fields are missing)
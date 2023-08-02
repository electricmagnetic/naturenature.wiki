The follow is a list of general (non-security) assumptions that have been made as part of the project's architectural design:

- **Dictionary**
  - The number of items in the dictionary will never be longer than the maximum allowable limit in a query by Supabase
  - The dictionary can be extended, but at minimum, must contain certain required terms (e.g. protocols or types) which the front-end requires to function
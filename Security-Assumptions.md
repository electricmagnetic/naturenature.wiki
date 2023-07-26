This list contains security assumptions made about the privacy of data contained within NatureNature. It can be subject for change, but it is to try and avoid situations where data that was not intended to be made public ended up being public.

## Principles

- From a **human** privacy perspective, the only private information NatureNature collects is full names and email addresses. Full names should be considered to be public (consistent with the Kea Database), email addresses should only be available to authenticated users.
  - Note that public/citizen observations could be made from homes, but people should be aware that their contributed observations will be public.
- From a **nature** privacy perspective, the most sensitive information is likely to be that of locations, e.g. for individuals at risk of poaching. Other sensitive information could include medical details (e.g. details of treatments, necropsies) due to the their sometimes gruesome (but factual) nature.

## Assumptions

- July 2023: **Dictionary**
  - The 'dictionary' table (a list of terms and their meanings) is considered to be public, and is accordingly stored in the browser's localStorage to improve website performance. It can be cleared manually using a button currently on the 'Account' page.
  - **Considerations** nothing in the table is private information
- July 2023: **Public Events/Records**
  - Basic functionality was enabled to make certain records/events visible to anonymous users (through the use of an is_public boolean column). This is to enable sharing of relevant information to public-facing (i.e. citizen science) websites.
  - **Considerations** by default events are private, and it is displayed on the user interface if this is not the case 
  - _May wish to introduce more fine-grained control (at a record level) and consideration must be given to hiding contributor information (i.e. email address)_
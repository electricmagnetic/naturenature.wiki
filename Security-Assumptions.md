This list contains security assumptions made about the privacy of data contained within NatureNature. It can be subject for change, but it is to try and avoid situations where data that was not intended to be made public ended up being public.

- July 2023: **Dictionary**
  - The 'dictionary' table (a list of terms and their meanings) is considered to be public, and is accordingly stored in the browser's localStorage to improve website performance. It can be cleared manually using a button currently on the 'Account' page.
  - *Consideration* nothing in the table is private information
- July 2023: **Public Events/Records**
  - Basic functionality was enabled to make certain records/events publicly visible (through the use of an is_public boolean column)
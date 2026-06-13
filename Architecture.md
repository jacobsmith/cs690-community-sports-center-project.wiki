## Class Diagram

<img width="788" height="542" alt="Screenshot 2026-06-13 at 11 33 23 AM" src="https://github.com/user-attachments/assets/0d35ec0a-12ea-4112-81d0-bc3aea4185f6" />

This is the class diagram. Each piece of equipment may have many reservations and many damage reports. The application will have the responsibility for ensuring that items are not double-booked.

## Activity Diagram

<img width="1181" height="1008" alt="image" src="https://github.com/user-attachments/assets/6a43d317-f911-49f6-8c1d-27a69d6cc8ad" />
This is the activity diagram walking through expected actions. It is the culmination of many of the below Activity Diagrams. Many of the actions are small and self contained, but a user may jump between these small activity paths in order to finish a full transaction. (i.e., the user may create a borrower first, then jump to check out equipment - each one is a self-contained activity that all flow back to the main menu after each sub-action completes).

<img width="457" height="1103" alt="5_Checkout_Equipment" src="https://github.com/user-attachments/assets/f04e8a75-1fb9-4bcd-a0d1-5811fccecd48" />
Checkout Equipment Activity Diagram

<hr />
<img width="200" height="1103" alt="4_Add_Equipment" src="https://github.com/user-attachments/assets/e5529c18-d67b-4378-954b-0ac63f96a042" />
Add Equipment Activity Diagram

<hr />
<img width="242" height="1103" alt="3_Add_Borrower" src="https://github.com/user-attachments/assets/aa569033-6154-4d20-8876-7899b42025a6" />
Add Borrower Activity Diagram


<hr />
<img width="242" height="1103" alt="2_Check_in_Equipment" src="https://github.com/user-attachments/assets/5c3958ac-c57b-40e1-bf1d-a5b3fd9a1dd8" />
Check in equipment Activity Diagram


<hr />
<img width="242" height="1103" alt="1_View_Equipment_Inventory" src="https://github.com/user-attachments/assets/7a73e5f2-dc85-49c0-aca7-5b5dcb4e012e" />
View Inventory Diagram



## Architecture

<img width="646" height="198" alt="image" src="https://github.com/user-attachments/assets/6ff43791-3871-4993-a0a8-ea9b1163ead4" />
This is a brief overview of the architecture. Because this has lots of data search requirements, I'm planning to use SQLite for the backend datastore instead of flat text files.

<img width="1418" height="486" alt="image" src="https://github.com/user-attachments/assets/46310a8f-63d6-4062-a534-796a157c250d" />
This is an example of part of the UI. I'm trying to keep the interface clear of distractions, while also making the most common tools prominent and easy to find. This interface will be simplified to work inside the terminal.
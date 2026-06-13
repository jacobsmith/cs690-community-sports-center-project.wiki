<img width="788" height="542" alt="Screenshot 2026-06-13 at 11 33 23 AM" src="https://github.com/user-attachments/assets/0d35ec0a-12ea-4112-81d0-bc3aea4185f6" />

This is the class diagram. Each piece of equipment may have many reservations and many damage reports. The application will have the responsibility for ensuring that items are not double-booked.


<img width="1181" height="1008" alt="image" src="https://github.com/user-attachments/assets/6a43d317-f911-49f6-8c1d-27a69d6cc8ad" />
This is the activity diagram walking through expected actions.

<img width="646" height="198" alt="image" src="https://github.com/user-attachments/assets/6ff43791-3871-4993-a0a8-ea9b1163ead4" />
This is a brief overview of the architecture. Because this has lots of data search requirements, I'm planning to use SQLite for the backend datastore instead of flat text files.

<img width="1418" height="486" alt="image" src="https://github.com/user-attachments/assets/46310a8f-63d6-4062-a534-796a157c250d" />
This is an example of part of the UI. I'm trying to keep the interface clear of distractions, while also making the most common tools prominent and easy to find. This interface will be simplified to work inside the terminal.
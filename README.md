 Java File I/O – Notes App

Objective
A simple text-based Notes Manager built using Java File I/O concepts.  
You can add notes and view saved notes using `FileWriter` and `BufferedReader`.

--

---

Features
- Add a note (saved in a text file).
- View all saved notes.
- Persistent storage – data is stored even after closing the program.
- Exception handling for safe file operations.
- Uses `try-with-resources` for automatic resource management.

---


- Writing: Uses `FileWriter in append mode to add notes without overwriting.
- Reading: Uses `BufferedReader` to display notes line by line.
- Storage: Notes are saved in `notes.txt` file in the same folder as the program.
 
   ```bash
   javac Not

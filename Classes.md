The main process’s responsibility is to bridge the communication between different render processes. The main process's backend logic is divided up into different typescript classes. These are `Session.ts`, `System.ts`, and `Import.ts`.

<ul>
  <li>
   <h2>Session</h2>
   The session class is responsible for handling session related processes, such as creating session files or performing analysis computations.
  </li>
  <li>
   <h2>Import</h2>
   The import class is used during the import process to create the initial dataframe for a created session.
  </li>
  <li>
   <h2>System</h2>
   The system class is mostly used as a wrapper for the Node library file system (fs) to manage the user’s file system for sessions.
  </li>
</ul>

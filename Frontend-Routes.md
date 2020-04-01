### Component Organization
* Root
  * App
   * Nav (All Notes / Notebooks / Tags)
   * [Main component rendered here]

### Routes & Components
* /
  * Home
* /login
  * SessionForm
* /signup
  * SessionForm
* /notebooks
  * NotebookIndex
* /notebooks/:notebook_id/notes
  * Sidebar -- render list of notes in notebook
  * NoteDetail - render first note in notebook
* /notebooks/:notebook_id/notes/:note_id
  * Sidebar -- render list of notes in notebook
  * NoteDetail -- render selected note
* /notes
  * Sidebar -- render list of all notes
  * NoteDetail -- render selected/new note

_Note: Sidebar results can be filtered by tag query_

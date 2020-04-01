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
* /notes
  * Sidebar -- render list of all notes
  * NoteEditor -- render nothing/previously selected note
  * Sidebar -- render list of all notes
* /notebooks
  * NotebookIndex
* /notebooks/:notebook_id/notes/:note_id
  * Sidebar -- render list of notes in notebook
  * NoteEditor -- render selected note


_Note: Sidebar results can be filtered by tag query_

_Questions: Can /notes/new and notebooks/:notebook_id/notes/new be handled by creating a new, blank note and rendering that in NoteEditor?_

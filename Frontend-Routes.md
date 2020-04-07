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
* /demo
  * DemoLogin -- logs in as demo user
* /notes
  * Sidebar -- render list of all notes
  * NoteEditor -- render nothing/previously selected note
* /notes?tag=:tag_id
  * Sidebar -- render list of all notes filtered by tag
  * NoteEditor -- render nothing/previously selected note
* /notebooks
  * NotebookIndex
* /notebooks/:notebook_id/notes/:note_id
  * Sidebar -- render list of notes in notebook
  * NoteEditor -- render selected note
* /notebooks/:notebook_id/notes?tag=:tag_id
  * Sidebar -- render list of notes in notebook filtered by tag
  * NoteEditor -- render selected note

_Questions: Can /notes/new and notebooks/:notebook_id/notes/new be handled by creating a new, blank note and rendering that in NoteEditor?_

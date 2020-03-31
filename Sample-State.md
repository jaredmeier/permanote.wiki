```
{
   entities: {
      users: { 
        5: { 
          id: 5,
          username: "fifthelement",
          notebookIds: [7, 9], 
          noteIds: [11, 12], 
          tagIds: [8, 9]
        },
        15: { 
          id: 15,
          username: "quixote",
          notebookIds: [23], 
          noteIds: [30], 
          tagIds: [15]
        }
      },
      notes: { 
        11: {
          id: 11,
          title: 'some colors',
          body: 'blue red green orange black and yellow',
          notebookId: 7,
          tagIds: [8, 9]
        },
        12: {
          id: 12,
          title: 'some numbers',
          body: 'one three four and twenty two and fifty five",
          notebookId: 9,
          tagIds: [9]
        },
        30: {
          id: 30,
          title: 'favorite days of the week',
          body: 'sunday',
          notebookId: 23,
          tagIds: [15]
        } 
      },
      notebooks: {
        7: {
          id: 7,
          name: 'notes about words',
          noteIds: [11]
        },
        9: {
          id: 9,
          name: 'notes about numbers',
          noteIds: [12]
        },
        23: {
          id: 23,
          name: 'lists of my favorite things',
          noteIds: [30]
        }
      },
      tags: { id, name
      }
      note_tags: { id, noteId, tagId
      }
   },

  ui: {
  },

  errors: {
  },

  session: {
      currentUserId: 1
  }
}
```
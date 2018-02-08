Use case description

# Start
User chooses to add writer

# Flow
1. System displays form
1. User enters writer name
1. System warns if the name is not unique, but allows user to save (there can be two writers with the same name)
1. System generates writer id.

# End
User goes back to add title, and when the title is saved the writer is also saved. This is because we don't want writers without a title. This is just to make implementation i bit more difficult :-)

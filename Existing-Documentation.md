The legacy codebase for this version of BattleShips does in fact contain some documentation. It exists predominantly in the form of comments inside the source files, which are used to explain various sections of code.

## Comments
These comments were written as XML, so that when the project is compiled, a complete XML document is produced.

### Example
Most comments are placed before functions. They explain the purpose of the function, as well as the list of parameters used.
~~~~
''' <summary>
''' Draw the buttons associated with a top level menu.
''' </summary>
''' <param name="menu">the index of the menu to draw</param>
Private Sub DrawButtons(ByVal menu As Integer)
    DrawButtons(menu, 0, 0)
End Sub
~~~~
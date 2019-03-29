The legacy codebase for this version of BattleShips does in fact contain some documentation. It exists predominantly in the form of comments inside the source files, which are used to explain various sections of code.

## Comments
These comments were written as XML, so that when the project is compiled, a complete XML document is produced.

### Example
`
    ''' <summary>
    ''' Draw the buttons associated with a top level menu.
    ''' </summary>
    ''' <param name="menu">the index of the menu to draw</param>
    Private Sub DrawButtons(ByVal menu As Integer)
        DrawButtons(menu, 0, 0)
    End Sub
`
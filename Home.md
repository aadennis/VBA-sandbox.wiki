## MainModule.bas
### Functional
* Sub ReplaceText(textToFind As String, replacementText As Collection)
* Sub InsertText(replacementText As Collection)
* Sub InsertContent()
* Sub InsertNarrative()
* Sub AddRecordToNarrative()
* Function ReadFileIntoCollection2(filePath As String) As Collection
* Function ReadFileIntoCollection(file As fileType) As Collection
* Function TruncateContent(startTag As String, endTag As String)
* Function GetWordDelimitedRange(startTag As String, endTag As String)
* Function CheckIntegrity()
* Function ConvertFacetedCodeToNarrative(code As String)

### Helpers
* Sub DoStyles()
* Sub SelectCurrentParagraph()
* Sub ApplyStyleToCurrentParagraph(styleName)
### Tests
* Sub TestGetWordDelimitedRange()
* Sub TestCheckIntegrity()
* Sub TestForIntegration()
* Sub TestConvertFacetedCodeToNarrative()
* Sub TestInsertNarrative()
* Sub TestDoStyles()
* Sub TestGotoBookmark()
* Sub TestApplyStyle()





# oddball-code-challenge-repo-1757958823496-smith-power-platform-engineer

# Coding Challenge

## Problem Description
John, you are applying for the Power Platform Engineer position, and we have an intermediate level coding challenge for you. Your task is to build a simple Power Apps application that connects to a SharePoint list, allowing users to create, read, update, and delete (CRUD) items. This challenge is designed to assess your understanding of Power Platform capabilities, including Power Apps and SharePoint integration.

## Requirements
1. Create a Power Apps application that interacts with a SharePoint list.
2. The application should have a user interface that allows users to:
   - View all items in the SharePoint list.
   - Add new items to the list.
   - Update existing items in the list.
   - Delete items from the list.
3. Ensure proper validation for data input.
4. Implement error handling for user interactions.
5. Include comments in your code to explain the functionality.

## Technical Specifications  
- The SharePoint list should have the following columns: 
  - Title (Single line of text)
  - Description (Multiple lines of text)
  - Status (Choice: "Pending", "In Progress", "Completed")
- Use Power Apps to build the application interface.
- The application should be responsive and user-friendly.
- The expected completion time for this challenge is 90 minutes.

## Starter Files

### File 1: `App.ps1`
```powershell
# This script connects to SharePoint and fetches list items
$siteUrl = "https://yourtenant.sharepoint.com/sites/yoursite"
$listName = "YourListName"

# Connect to SharePoint Online
Connect-PnPOnline -Url $siteUrl -UseWebLogin

# Get items from the SharePoint list
$items = Get-PnPListItem -List $listName

# Output items
foreach ($item in $items) {
    Write-Output "Title: $($item.FieldValues.Title), Status: $($item.FieldValues.Status)"
}

# Intentional bug: Missing error handling for connection failure
```

### File 2: `MainForm.msapp`
```json
{
  "version": "1.0",
  "controls": [
    {
      "controlType": "Gallery",
      "dataSource": "YourListName",
      "itemTemplate": {
        "title": "Title",
        "description": "Description",
        "status": "Status"
      }
    },
    {
      "controlType": "Button",
      "text": "Add Item",
      "onSelect": "Patch(YourListName, Defaults(YourListName), {Title: TitleInput.Text, Description: DescriptionInput.Text, Status: StatusDropdown.Selected.Value})"
    }
  ],
  "appName": "PowerApps Sample App"
}

# Intentional bug: Missing validation for TitleInput and DescriptionInput
```

### File 3: `ValidationLogic.js`
```javascript
function validateInput(title, description) {
    if (title === "" || description === "") {
        return false; // Validation fails
    }
    return true; // Validation passes
}

// Call this function before submitting the form
let isValid = validateInput(titleInput.value, descriptionInput.value);
if (!isValid) {
    alert("Title and Description cannot be empty.");
}
```

## Sample Data
```csv
Title,Description,Status
"Task 1","Description for Task 1","Pending"
"Task 2","Description for Task 2","In Progress"
"Task 3","Description for Task 3","Completed"
```

## Evaluation Criteria
- Correctness: Does the application perform CRUD operations as required?
- Code Quality: Is the code well-structured and commented?
- User Experience: Is the application intuitive and user-friendly?
- Error Handling: Are edge cases and errors handled gracefully?

## Submission Instructions
Please submit your Power Apps application file (`.msapp`), the PowerShell script (`.ps1`), and the JavaScript file (`.js`) as a zipped folder. Ensure that your code is clean and properly commented. Use the format: `John_PowerPlatformChallenge.zip` for your submission.
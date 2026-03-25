## 1. Title & Objective
**Title:** To-Do List Web App  
**Objective:**  
Create a simple web application where users can add, delete, and manage tasks. The app helps organize daily activities and demonstrates basic HTML, CSS, and JavaScript functionality.  

**Technology Used:** HTML, CSS, JavaScript  
**Reason:** These are the core web technologies suitable for a simple interactive app.  
**End Goal:** Render a functional and styled To-Do List interface with task management features.  


## 2. Quick Summary of the Technology
**HTML:** Structures the content of the web page (input box, buttons, list).  
**CSS:** Styles the page with colors, spacing, hover effects, and completed task styling.  
**JavaScript:** Handles dynamic functionality—adding, marking, and deleting tasks.  

**Example in real life:** To-Do apps like Microsoft To Do or Google Tasks rely on similar HTML/CSS/JS logic to manage tasks dynamically in the browser.  


## 3. System Requirements
- **OS:** Windows / Mac / Linux  
- **Tools/Editors:** Visual Studio Code, Browser (Chrome)  
- **Packages:** None

## 4. Installation & Setup Instructions
1. Download the project files.  
2. Open the folder in Visual Studio Code.  
3. Open `index.html` in a web browser to run the app.  


## 5. Minimal Working Example

**Description:**  
This JavaScript code adds functionality to a To-Do List app. Users can add tasks, mark tasks as completed by clicking, and delete tasks by double-clicking.  

**JavaScript Code with Inline Comments:**

```javascript
function addTask() {
    // Get the input element
      let input = document.getElementById("taskInput");
      // Get the value entered by the user
      let task = input.value;

      // Check if input is empty
      if (task === "") {
        alert("Please enter a task"); // Alert user
        return; // Stop function
      }

      // Create a new list item element
      let li = document.createElement("li");
      li.innerText = task; // Set task text

      // Click on task to mark as completed
      li.onclick = function() {
        li.classList.toggle("completed"); // Toggle completed class
      };

      // Double-click on task to delete it
      li.ondblclick = function() {
        li.remove(); // Remove task from list
      };

      // Append the new task to the task list
      document.getElementById("list").appendChild(li);

      // Clear input box
      input.value = "";
}
```

**Expected Output:**  
- User enters a task → clicks **Add** → task appears in the list.  
- Clicking a task → marks it completed.  
- Double-clicking a task → deletes it.  


## 6. AI Prompt Journal
1. **Testing**

Prompt used:
Give me ways to test my JavaScript To-Do List app to make sure adding, completing, and deleting tasks works correctly

Link to curriculum:
Module – JavaScript Testing

AI response summary:
The AI suggested manual testing steps and simple unit tests using JavaScript, including checking that tasks appear when added, strike-through works when clicked and tasks delete on double-click.

How it helped me:
It guided me to systematically check each feature of my app and ensured my code worked as expected.

2. **Refactoring**

Prompt used:
Refactor my To-Do List JavaScript code to make it cleaner and more maintainable.

Link to curriculum:
Module– Code Optimization

AI response summary:
The AI suggested separating repeated logic into functions, using const instead of let where possible, and adding comments. It also recommended clearing the input value in a separate helper function.

How it helped me:
I was able to make my code shorter, more readable, and easier to maintain.

3. **Debugging**

Prompt used:
My tasks are not appearing when I click Add. How can I fix my JavaScript code?

Link to curriculum:
Module–Root cause analysis

AI response summary:
AI explained common mistakes like mismatched IDs, incorrect script placement, and forgetting to append the new list item to the UL element.

How it helped me:
I quickly found and fixed the error, ensuring that tasks now display properly.

4. **Documenting**

Prompt used:
How can I write inline comments and a Minimal Working Example for my To-Do List JavaScript project?

Link to curriculum:
Module-Code Documentation

AI response summary:
AI showed how to write inline comments for each part of the code, explained how to describe the example’s functionality, and how to present expected output clearly.

How it helped me:
I could prepare a clear Minimal Working Example with comments, making my assignment more professional and easier to understand.

5. **Interactive Tools for Learning**

Prompt used:
Suggest interactive ways to learn JavaScript DOM manipulation using my To-Do List app

Link to curriculum:
Module– Hands-on DOM Exercises

AI response summary:
AI suggested experimenting with tasks like adding new event listeners, changing task colors, and creating a live preview of task changes. It also recommended using browser developer tools to inspect DOM changes.

How it helped me:
I was able to test my code in real-time, understand how events work, and practice adding new features interactively.


## 7. Common Issues & Fixes

**1. Tasks not appearing when clicking Add**  
- **Problem:** Tasks didn’t show up.  
- **Fix:** Verified UL ID and used `appendChild()` correctly.  
- **Reference:** [W3Schools – appendChild()](https://www.w3schools.com/jsref/met_node_appendchild.asp)  

**2. Empty tasks being added**  
- **Problem:** Clicking Add without typing added blank tasks.  
- **Fix:** Added input check: `if(task === "") { alert("Please enter a task"); return; }`  

**3. Clicking didn’t mark tasks completed**  
- **Problem:** Tasks didn’t get strike-through.  
- **Fix:** Assigned `onclick` to each `li` and toggled `.completed` class.  
- **Reference:** [W3Schools – classList.toggle()](https://www.w3schools.com/jsref/prop_element_classlist.asp)  

**4. Double-click delete didn’t work**  
- **Problem:** Tasks were not removed.  
- **Fix:** Added `li.ondblclick = function() { li.remove(); }` for each task.  


## 8. Testing Plan.

**Test Cases:**  
- Add task → task appears  
- Add empty task → alert shows, no task added  
- Click task → strike-through  
- Double-click task → deletes task  

**Environment:** Desktop, Chrome/Firefox/Edge  

**Expected Results:** All tasks added, completed, and deleted correctly without errors  

## 9. References

**Official Docs:**  
-N/A
**Tutorials**
-YouTube – JavaScript To-Do List Tutorial.
**Helpful blog posts**
-W3Schools – JavaScript HTML DOM

**Author name**
Dorothy Chemutai


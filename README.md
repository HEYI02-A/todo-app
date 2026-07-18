# To-Do List Application

A clean, modern to-do list application with local storage functionality. Built with vanilla HTML, CSS, and JavaScript.

## Features

✅ **Add Tasks** - Easily add new tasks to your to-do list

✅ **Mark Complete** - Check off tasks as you complete them

✅ **Delete Tasks** - Remove individual tasks from your list

✅ **Filter Tasks** - View all tasks, active tasks, or completed tasks

✅ **Clear Completed** - Bulk delete all completed tasks

✅ **Local Storage** - Your tasks are automatically saved to your browser's local storage

✅ **Task Statistics** - View the total number of tasks and how many you've completed

✅ **Responsive Design** - Works great on desktop, tablet, and mobile devices

✅ **Clean UI** - Modern, intuitive interface with smooth animations

## How to Use

1. **Open the Application**: Open `index.html` in your web browser

2. **Add a Task**: 
   - Type your task in the input field
   - Click "Add Task" or press Enter

3. **Mark Complete**:
   - Click the checkbox next to a task to mark it as complete
   - Completed tasks will show a strikethrough

4. **Delete a Task**:
   - Click the "Delete" button on any task to remove it

5. **Filter Tasks**:
   - Click "All" to see all tasks
   - Click "Active" to see only incomplete tasks
   - Click "Completed" to see only completed tasks

6. **Clear Completed**:
   - Click "Clear Completed" to remove all completed tasks at once

## Technical Details

### Local Storage
- All tasks are automatically saved to browser local storage
- Data persists even after closing and reopening the browser
- Storage key: `todos`

### Data Structure
Each todo object contains:
- `id` - Unique identifier (timestamp)
- `text` - Task description
- `completed` - Boolean status
- `createdAt` - Creation timestamp

### Technologies Used
- HTML5
- CSS3 (with Flexbox and Gradient backgrounds)
- Vanilla JavaScript (no frameworks or dependencies)

## Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## File Structure
```
├── index.html    - HTML structure
├── styles.css    - Styling and animations
├── script.js     - JavaScript logic and local storage
└── README.md     - Documentation
```

## Features Explained

### Add Tasks
Enter a task description and click "Add Task" or press Enter. Tasks are added to the top of the list.

### Filter System
- **All**: Shows all tasks regardless of status
- **Active**: Shows only incomplete tasks
- **Completed**: Shows only completed tasks

### Local Storage Implementation
- Tasks are saved automatically whenever you:
  - Add a new task
  - Complete/uncomplete a task
  - Delete a task
  - Clear completed tasks

- Data is loaded from local storage when the page loads
- Uses JSON serialization for data persistence

### Statistics
- Total task count updates in real-time
- Completed task count shows progress

## Tips

- Use keyboard shortcuts: Press Enter to add a task instead of clicking
- Clear your browser's cache if you want to reset all tasks
- Tasks are stored locally, so they won't sync across devices
- The app uses XSS protection to safely display user input

## Future Enhancements

Possible improvements for future versions:
- Task categories/tags
- Due dates and reminders
- Task priority levels
- Cloud sync across devices
- Dark mode
- Task editing
- Recurring tasks
- Drag and drop to reorder

## License

Free to use and modify.
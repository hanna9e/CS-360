# CS-360: Mobile Architect and Programming

Portfolio artifacts for Weight Tracker, an Android app (Java, SQLite) built in CS 360.

## What's in this repo

- `HannaAlemu_CS360_Project3_WeightTracker.zip`: the full Android Studio project from Project Three. The layouts in `app/src/main/res/layout` are the finished UI design from Project Two.
- `WeightTracker_Launch_Plan.docx`: my plan for releasing the app on Google Play.

## Reflection

### Requirements, goals, and user needs

Weight Tracker is for someone who wants to log their weight every day and see whether they're heading toward a goal, without signing up for a big fitness app. The requirements were a login screen that lets new users create an account, a grid that shows weight history with add, edit, and delete, a goal weight, and an optional text message when the goal is reached. Everything is stored in a local SQLite database, so weights never leave the phone. For health data, that felt like a real need on its own, not just a technical detail.

### Screens and features, and keeping users in mind

The app has five screens: login, create account, an SMS opt-in screen, the weight history screen, and a goal screen. Adding and editing a weight happen in a dialog, so you never leave the history. The history screen puts your latest weight and your goal in two cards at the top, and the grid underneath lists your entries newest first, with edit and delete icons on each row.

Most of the design decisions came from thinking about what would trip someone up. The create account screen shows the username and password rules right under each field, so you see them before you get an error. The add dialog fills in today's date, since that's what most people log. Deleting asks you to confirm because there's no undo. Errors are written in plain words that tell you how to fix the problem, like "You already logged a weight for this date. Edit that entry instead." The SMS screen explains exactly what the text is for before Android asks for permission, and saying no is treated as a normal choice. The rest of the app works the same either way. I think the design worked because each screen has one job and the main action is always obvious.

### How I approached coding the app

I used the Project Two layouts as the baseline and built the app one screen at a time, getting each one working before moving to the next. The biggest decision was keeping all the SQL in one class, `DatabaseHelper`. The screens call methods like `addWeight()` or `getGoal()` and never touch tables directly. Input checks live in `InputHelper` so the add dialog and the goal screen accept the same weights, and everything about SMS lives in `SmsHelper`. I also wrote comments that explain why something is done rather than what the line does. That habit, plus keeping data access separate from the screens, carries over to any app I build. If I later swapped SQLite for Room or a server, the screens shouldn't have to change much.

### Testing

I tested on the Android emulator by running through every flow: signing up, logging in, adding, editing, and deleting weights, setting a goal, and both allowing and denying SMS. Then I went after edge cases on purpose, like duplicate usernames with different capitalization, two weights on the same day, empty or out-of-range weights, and badly formatted dates. Testing matters because a lot of bugs only show up when you use the app the way a real person would.

Testing turned up a few real problems. Dates saved as MM/dd/yyyy sorted wrong across a year boundary, so the database now stores yyyy-MM-dd and converts for display. The add dialog closed even when there was an error to fix, so I gave the Save button its own click handler that only closes the dialog when the input is valid. Registering the SMS permission request inside a click handler crashed the app, so it's registered as a field when the screen is created.

### Where I had to innovate

The goal feature needed more thought than I expected. "Reaching your goal" means something different if you're trying to lose weight versus gain it, and the app has no way of knowing which one you mean. My solution was to save your latest weight as a starting point when you set the goal, then compare the two to figure out the direction. The other challenge was making SMS fully optional. Texts only count as on when a number is saved and Android has granted permission, and that's checked right before every send. If either is missing, or the send fails because of something like airplane mode, you still get the on-screen message.

### Where I was most successful

I'm proudest of the database layer. Each user's weights and goal are tied to their user ID, so two accounts on one phone stay separate. Every query uses `?` placeholders, so typed input can't change what the SQL does. Passwords are stored as SHA-256 hashes instead of plain text, and the code includes a note that a real store release should add a salt and use a slower hash like PBKDF2. The rule of one weight per day is enforced in the database helper, so every screen follows it. That class is where I felt I was using what I actually know about building software, not just getting a feature to work.

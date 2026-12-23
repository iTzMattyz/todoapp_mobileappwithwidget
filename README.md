# To-do app with a widget

An Android to-do list with a home screen widget, written in Kotlin. You
can tick off tasks from the widget without opening the app.

## The app

- Add, edit and delete tasks
- Active and completed tasks in separate tabs
- Hold and drag a task to change the order
- Delete all completed tasks at once

## The widget

- Shows the active tasks and how many are left
- Tick a task to complete it
- The add button opens the app ready for a new task
- Tap the header to open the app

## How it works

- `TaskManager.kt` keeps the tasks. The app and the widget both use it, and it
  saves them as JSON in `SharedPreferences`.
- `MainActivity.kt` is the app screen. It refreshes the widget after every change.
- `TaskWidget.kt` draws the widget and its list.
- `WidgetActionReceiver.kt` handles the ticks made on the widget.

Tasks are saved with `commit()` instead of `apply()`, so they are already on disk
when the widget reads them.

## Running it

The repo only has the `main` source folder, without the Gradle files, so it needs a
project around it:

1. In Android Studio, create a new Empty Views Activity project in Kotlin, with
   the package name `com.example.todoappfullkotlin`.
2. Replace its `app/src/main` folder with the `main` folder from this repo.
3. Add Gson (`com.google.code.gson:gson`) to the app's dependencies.
4. Run it, then add the TodoApp widget from the home screen.

## License

MIT

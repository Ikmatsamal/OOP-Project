# University Management System

A console application in **Java** that models a university: students, teachers, managers, admins and researchers
work with courses, marks, transcripts, messages, news, complaints and research papers.
Team project for the **Object-Oriented Programming and Design** course at KBTU (spring 2026), team of 4.

## Features by role

| Role | What they can do |
| --- | --- |
| **Student** | View available courses, enroll in a course, see own courses, transcript and marks, view and rate teachers, read news, research menu |
| **Teacher** | View and manage own courses, see students of a course and put marks, messages (inbox / sent / send), complaints, news, research menu |
| **Manager** | View students (also sorted by GPA) and teachers (alphabetically), assign courses to teachers, add courses for registration, approve student registration, create reports, publish news, messages, complaints |
| **Admin** | Add, update and delete users (student, teacher, manager), view courses, messages, view system logs |
| **Researcher** (Research menu for students and teachers) | My papers, add a research paper, sort papers by citations / date / pages, university papers, create or join research projects, add papers to a project, top cited researcher |

## OOP and design patterns

- **Inheritance** — `Student`, `Teacher`, `Admin` and `Employee` extend `User`; `Manager` extends `Employee`
- **Interfaces** — `Researchable` (Student, Teacher, ResearcherDecorator), `MessageSender` (Employee); `ResearchPaper` implements `Comparable`
- **Singleton** — `DatabaseSingleton` keeps one shared copy of all data
- **Factory** — `UserFactory` creates users of the right type
- **Observer** — `NewsPublisher` notifies subscribers about news
- **Decorator** — `ResearcherDecorator` adds research abilities to any user
- **Comparators** — sort research papers by citations, date or pages
- **Custom exceptions** — `CreditLimitExceededException`, `TooManyFailsException`, `NotResearcherException`, `InvalidSupervisorException`
- **Enums** — `GradeType`, `LessonType`, `Major`, `ManagerType`, `TeacherTitle`
- **Persistence** — all data is saved with Java serialization to `.ser` files in `data/`
- **Logging** — `Logger` records logins and important actions; admins can read the logs

## Project structure

```
src/
  main/         SystemMain — entry point
  views/        console menus: MainView, StudentView, TeacherView, ManagerView, AdminView, ResearchView
  services/     business logic: Auth, Course, Teacher, Manager, Admin, Message, Report, Research
  models/
    user/       User, Employee, Student, Teacher, Manager, Admin
    academic/   Course, Lesson, Mark, Transcript
    research/   ResearchPaper, ResearchProject, ResearcherDecorator
    system/     UniversitySystem, Message, News, Complaint
  patterns/     singleton, factory, observer
  comparators/  paper sorting
  exceptions/   custom exceptions
  interfaces/   Researchable, MessageSender
  enums/
  utils/        FileManager (save / load), Logger
data/           serialized data (*.ser), created automatically, not in Git
```

## How to run

Requirements: **Java 21** (JDK).

**Eclipse:** File → Import → Existing Projects into Workspace → choose the folder → run `main/SystemMain.java`.

**Command line** (from the project folder):

```bash
javac -d bin $(find src -name "*.java")
java -cp bin main.SystemMain
```

Run it from the project folder: the program creates the `data/` folder there and saves everything into it (`data/` is in `.gitignore`). Then choose `1. Login` and sign in with a user
that exists in the data, or create users through the admin menu.


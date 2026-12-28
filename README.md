# CS Multi-Project

This is my C# final project from April 2021 (course ITSE 1330). It is a Windows Forms desktop app with a main menu. Each menu item opens a different small program in its own window, such as a calculator, a payroll calculator, and a Pig Latin converter.

## Screenshot

![Main menu of the C# Final Project](https://michalwyatt.github.io/portfolio/previews/cs-multi-project/menu.webp)

## What I Built It With

- C#
- Windows Forms (windows, menus, buttons, and text boxes)
- .NET Framework 4.7.2

## What You Need

- Windows
- Visual Studio 2019 or later with the ".NET desktop development" workload

## How to Run It

1. Download or clone this repository and open the folder.
2. Open `MichalDowningMyFinalProjectCS.sln` in Visual Studio.
3. Press F5 (Start Debugging) or Ctrl+F5. The main window, "C# Final Project", opens.
4. Use the **View** menu to open a program, **Help > About** to see the About window, or **File > Exit** to close the app.

## The Programs in the Menu

- **My Calculator**: adds, subtracts, or multiplies two numbers. It checks that the numbers and the operator (+, -, or *) are valid.
- **Monthly Payroll**: enter hours worked and the rate of pay. It shows overtime pay, gross pay, tax deduction, and net pay. Hours over 40 are paid at 1.5 times the rate.
- **Grade Reader**: reads grades from a text file named `grades.txt` and lists them. The Grades button shows the total, the average, and a letter grade for each grade.
- **String Writer**: changes one word into Pig Latin.
- **Color Changer**: the Color Me button changes the background to a random color.
- **File Writer**: the Generate button lists the even numbers from 100 to 200 and saves them to a file named `even.txt`.
- **Click Me Quick**: click anywhere in the window to see the x and y position of your click. Clicking the exact center shows "Awesome Job! Dead center!"

## Project Notes

- The Grade Reader looks for `grades.txt` in the folder the program runs from, usually `bin\Debug`. That file is not included in this repository. If it is missing, the program shows "Non-existent file." To try it, create `grades.txt` with one grade on each line, up to 6 grades, and put it in that folder.

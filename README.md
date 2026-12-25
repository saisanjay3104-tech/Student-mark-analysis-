# Student-mark-analysis-
.

/*
 * Student Marks Analysis System using Arrays
 * Course: 26GE005 - Problem Solving Using C
 * Concepts: arrays, loops, functions, decision making, switch
 */
#include <stdio.h>
#define MAX_STUDENTS 50
#define SUBJECTS 5
typedef struct {
 int rollNo;
 char name[40];
 int marks[SUBJECTS];
 int total;
 float average;
 char grade;
 int passed;
} Student;
void readStudent(Student *s);
void calculateResult(Student *s);
void displayStudent(const Student *s);
void displayAll(const Student students[], int count);
int searchStudent(const Student students[], int count, int rollNo);
void showTopper(const Student students[], int count);
void printMenu(void);
void readStudent(Student *s) {
 int i;
 printf("Enter roll number: ");
 scanf("%d", &s->rollNo);
 printf("Enter student name (one word): ");
 scanf("%39s", s->name);
 for (i = 0; i < SUBJECTS; i++) {
 do {
 printf("Enter marks in Subject %d (0-100): ", i + 1);
 if (scanf("%d", &s->marks[i]) != 1) {
 printf("Invalid input. Please enter an integer.\\n");
 while (getchar() != '\\n');
 s->marks[i] = -1;
 }
 if (s->marks[i] < 0 || s->marks[i] > 100)
 printf("Marks must be between 0 and 100. Try again.\\n");
 } while (s->marks[i] < 0 || s->marks[i] > 100);
 }
 calculateResult(s);
}
void calculateResult(Student *s) {
 int i;
 s->total = 0;
 s->passed = 1;
 for (i = 0; i < SUBJECTS; i++) {
 s->total += s->marks[i];
 if (s->marks[i] < 35)
 s->passed = 0;
 }
 s->average = (float)s->total / SUBJECTS; 5
 if (!s->passed)
 s->grade = 'F';
 else if (s->average >= 90)
 s->grade = 'A';
 else if (s->average >= 80)
 s->grade = 'B';
 else if (s->average >= 70)
 s->grade = 'C';
 else if (s->average >= 60)
 s->grade = 'D';
 else
 s->grade = 'E';
}
void displayStudent(const Student *s) { 
 int i;
 printf("\\nRoll number : %d\\n", s->rollNo);
 printf("Name : %s\\n", s->name);
 for (i = 0; i < SUBJECTS; i++)
 printf("Subject %d : %d\\n", i + 1, s->marks[i]);
 printf("Total : %d / %d\\n", s->total, SUBJECTS * 100);
 printf("Average : %.2f\\n", s->average);
 printf("Grade : %c\\n", s->grade);
 printf("Result : %s\\n", s->passed ? "PASS" : "FAIL");
}
void displayAll(const Student students[], int count) {
 int i;
 if (count == 0) {
 printf("\\nNo student records available.\\n");
 return;
 }
 printf("\\n%-8s %-15s %-8s %-10s %-7s %-7s\\n",
 "Roll No", "Name", "Total", "Average", "Grade", "Result");
 printf("--------------------------------------------------------------\\n");
 for (i = 0; i < count; i++) {
 printf("%-8d %-15s %-8d %-10.2f %-7c %-7s\\n",
 students[i].rollNo, students[i].name,
 students[i].total, students[i].average,
 students[i].grade, students[i].passed ? "PASS" : "FAIL");
 }
}
int searchStudent(const Student students[], int count, int rollNo) {
 int i;
 for (i = 0; i < count; i++) {
 if (students[i].rollNo == rollNo)
 return i;
 }
 return -1;
}
void showTopper(const Student students[], int count) {
 int i, topIndex = 0;
 if (count == 0) {
 printf("\\nNo student records available.\\n");
 return;
 }
 for (i = 1; i < count; i++) {
 if (students[i].total > students[topIndex].total)
 topIndex = i;
 }
 printf("\\nHighest scorer:\\n");
 displayStudent(&students[topIndex]);
}
void printMenu(void) {
 printf("\\n===== STUDENT MARKS ANALYSIS SYSTEM =====\\n");
 printf("1. Add student record\\n");
 printf("2. Display all student records\\n");
 printf("3. Search student by roll number\\n");
 printf("4. Display highest scorer\\n");
 printf("5. Exit\\n");
 printf("Enter your choice: ");
}
int main(void) {
 Student students[MAX_STUDENTS];
 int count = 0, choice, rollNo, index;
 do {
 printMenu();
 if (scanf("%d", &choice) != 1) {
 printf("Invalid input. Please enter a menu number.\\n");
 while (getchar() != '\\n');
 continue;
 }
 switch (choice) {
 case 1: 
 if (count == MAX_STUDENTS) {
 printf("Student record limit reached.\\n");
 break;
 }
 readStudent(&students[count]);
 if (searchStudent(students, count,
 students[count].rollNo) != -1) {
 printf("Duplicate roll number. Record not added.\\n");
 break;
 }
 count++;
 printf("Student record added successfully.\\n");
 break;
 case 2:
 displayAll(students, count);
 break;
 case 3:
 printf("Enter roll number to search: ");
 if (scanf("%d", &rollNo) != 1) {
 printf("Invalid roll number.\\n");
 while (getchar() != '\\n');
 break;
 }
 index = searchStudent(students, count, rollNo);
 if (index == -1)
 printf("Student record not found.\\n");
 else
 displayStudent(&students[index]);
 break;
 case 4:
 showTopper(students, count);
 break;
 case 5:
 printf("Thank you for using the system.\\n");
 break;
 default:
 printf("Invalid choice. Please select 1 to 5.\\n");
 }
 } while (choice != 5);
 return 0;
}

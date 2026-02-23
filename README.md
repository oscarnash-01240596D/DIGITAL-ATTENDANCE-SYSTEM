# DIGITAL-ATTENDANCE-SYSTEM
A simple attendance management system implemented in #include <iostream>
#include <fstream>
#include <vector>
#include <string>
using namespace std;

// ================= STUDENT CLASS =================
class Student {
public:
    string name;
    string indexNo;

    void input() {
        cout << "Enter student name: ";
        cin.ignore();
        getline(cin, name);
        cout << "Enter index number: ";
        cin >> indexNo;
    }

    void display() {
        cout << "Name: " << name << " | Index: " << indexNo << endl;
    }
};

// ============= GLOBAL STORAGE ====================
vector<Student> students;

// ============= FILE HANDLING =====================
void saveStudents() {
    ofstream file("students.txt");
    for (auto s : students) {
        file << s.name << "," << s.indexNo << endl;
    }
    file.close();
}

void loadStudents() {
    ifstream file("students.txt");
    if (!file) return;

    Student s;
    while (getline(file, s.name, ',') && getline(file, s.indexNo)) {
        students.push_back(s);
    }
    file.close();
}

// ============= STUDENT MANAGEMENT =================
void registerStudent() {
    Student s;
    s.input();
    students.push_back(s);
    saveStudents();
    cout << "Student registered successfully.\n";
}

void viewStudents() {
    if (students.empty()) {
        cout << "No students registered.\n";
        return;
    }

    for (auto s : students) {
        s.display();
    }
}

void searchStudent() {
    string idx;
    cout << "Enter index number to search: ";
    cin >> idx;

    for (auto s : students) {
        if (s.indexNo == idx) {
            s.display();
            return;
        }
    }

    cout << "Student not found.\n";
}

// ================= ATTENDANCE ====================
void createSession() {
    string course, date;
    cout << "Enter course code: ";
    cin >> course;
    cout << "Enter date (YYYY_MM_DD): ";
    cin >> date;

    string filename = "session_" + course + "_" + date + ".txt";
    ofstream file(filename);

    for (auto s : students) {
        int status;
        cout << "\nStudent: " << s.name << endl;
        cout << "1. Present  2. Absent  3. Late: ";
        cin >> status;

        file << s.indexNo << "," << status << endl;
    }

    file.close();
    cout << "Attendance session saved.\n";
}

// ================= REPORT ========================
void viewSession() {
    string course, date;
    cout << "Enter course code: ";
    cin >> course;
    cout << "Enter date (YYYY_MM_DD): ";
    cin >> date;

    string filename = "session_" + course + "_" + date + ".txt";
    ifstream file(filename);

    if (!file) {
        cout << "Session not found.\n";
        return;
    }

    int present = 0, absent = 0, late = 0;
    string idx;
    int status;

    while (getline(file, idx, ',') && file >> status) {
        file.ignore();

        for (auto s : students) {
            if (s.indexNo == idx) {
                cout << s.name << " - ";
                if (status == 1) {
                    cout << "Present\n";
                    present++;
                }
                else if (status == 2) {
                    cout << "Absent\n";
                    absent++;
                }
                else {
                    cout << "Late\n";
                    late++;
                }
            }
        }
    }

    cout << "\nSummary:\n";
    cout << "Present: " << present << endl;
    cout << "Absent: " << absent << endl;
    cout << "Late: " << late << endl;

    file.close();
}

// ================= MENU ==========================
void menu() {
    int choice;

    do {
        cout << "\n===== DIGITAL ATTENDANCE SYSTEM =====\n";
        cout << "1. Register Student\n";
        cout << "2. View Students\n";
        cout << "3. Search Student\n";
        cout << "4. Create Attendance Session\n";
        cout << "5. View Session Report\n";
        cout << "0. Exit\n";
        cout << "Choose: ";
        cin >> choice;

        switch (choice) {
            case 1: registerStudent(); break;
            case 2: viewStudents(); break;
            case 3: searchStudent(); break;
            case 4: createSession(); break;
            case 5: viewSession(); break;
        }

    } while (choice != 0);
}

// ================= MAIN ==========================
int main() {
    loadStudents();
    menu();
    return 0;
}

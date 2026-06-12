#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Book {
public:
    int id;
    string title;
    string author;
    bool issued;

    Book(int i, string t, string a) {
        id = i;
        title = t;
        author = a;
        issued = false;
    }
};

vector<Book> books;

void addBook() {
    int id;
    string title, author;

    cout << "Enter Book ID: ";
    cin >> id;
    cin.ignore();

    cout << "Enter Book Title: ";
    getline(cin, title);

    cout << "Enter Author Name: ";
    getline(cin, author);

    books.push_back(Book(id, title, author));
    cout << "Book Added Successfully!\n";
}

void displayBooks() {
    cout << "\nLibrary Books:\n";
    for (auto &b : books) {
        cout << "\nID: " << b.id;
        cout << "\nTitle: " << b.title;
        cout << "\nAuthor: " << b.author;
        cout << "\nStatus: " 
             << (b.issued ? "Issued" : "Available") << endl;
    }
}

void issueBook() {
    int id;
    cout << "Enter Book ID to Issue: ";
    cin >> id;

    for (auto &b : books) {
        if (b.id == id) {
            if (!b.issued) {
                b.issued = true;
                cout << "Book Issued Successfully!\n";
            } else {
                cout << "Book Already Issued!\n";
            }
            return;
        }
    }
    cout << "Book Not Found!\n";
}

void returnBook() {
    int id;
    cout << "Enter Book ID to Return: ";
    cin >> id;

    for (auto &b : books) {
        if (b.id == id) {
            if (b.issued) {
                b.issued = false;
                cout << "Book Returned Successfully!\n";
            } else {
                cout << "Book is Not Issued!\n";
            }
            return;
        }
    }
    cout << "Book Not Found!\n";
}

void searchByTitle() {
    string title;
    cin.ignore();
    cout << "Enter Title: ";
    getline(cin, title);

    for (auto &b : books) {
        if (b.title == title) {
            cout << "\nBook Found:";
            cout << "\nID: " << b.id;
            cout << "\nAuthor: " << b.author << endl;
            return;
        }
    }
    cout << "Book Not Found!\n";
}

void searchByAuthor() {
    string author;
    cin.ignore();
    cout << "Enter Author Name: ";
    getline(cin, author);

    for (auto &b : books) {
        if (b.author == author) {
            cout << "\nID: " << b.id;
            cout << "\nTitle: " << b.title << endl;
        }
    }
}

int main() {
    int choice;

    do {
        cout << "\n===== LIBRARY MANAGEMENT SYSTEM =====";
        cout << "\n1. Add Book";
        cout << "\n2. Display Books";
        cout << "\n3. Issue Book";
        cout << "\n4. Return Book";
        cout << "\n5. Search by Title";
        cout << "\n6. Search by Author";
        cout << "\n7. Exit";
        cout << "\nEnter Choice: ";
        cin >> choice;

        switch (choice) {
            case 1: addBook(); break;
            case 2: displayBooks(); break;
            case 3: issueBook(); break;
            case 4: returnBook(); break;
            case 5: searchByTitle(); break;
            case 6: searchByAuthor(); break;
            case 7: cout << "Thank You!\n"; break;
            default: cout << "Invalid Choice!\n";
        }
    } while (choice != 7);

    return 0;
}

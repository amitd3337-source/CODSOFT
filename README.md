# CODSOFT
This is my 4th task for CODSOFT : (Contact Book)
# Simple Contact Book Implementation
contacts = {}

def add_contact():
    name = input("Enter name: ")
    phone = input("Enter phone number: ")
    email = input("Enter email: ")
    address = input("Enter address: ")
    contacts[name] = {"Phone": phone, "Email": email, "Address": address}
    print(f"Contact {name} added.")

def view_contacts():
    for name, details in contacts.items():
        print(f"Name: {name}, Phone: {details['Phone']}")

def search_contact():
    name = input("Enter name to search: ")
    print(contacts.get(name, "Contact not found."))



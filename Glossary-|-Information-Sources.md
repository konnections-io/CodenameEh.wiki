**Terminology**

    User: Contains a unique username and contact information, can be an Owner as well as a Borrower 

    Owner: Can possess multiple Book objects for a Borrower to borrow from. Can view and manage each possessed Book's details

    Borrower: Can request and keep track of multiple Book objects taken from Owners

    Book: Contains a Book Description. Can have an optional picture assigned to it. Has a status of available, requested, accepted, or borrowed.

    ISBN: International Standard Book Number, intended to be a unique book identifier for any book

    Book Description: Contains a title, author, unique ISBN, and any optional description specified by the Owner.

    Scan: Uses pictures of ISBN or Book Descriptions as input from the user to help return, borrow, receive, give to requester, or scan a book description to fill in input of a book description.

    Status: A trait of a Book can be available, requested, accepted, or borrowed depending on the owner and which user currently owns the book.

    Contact Information: Email and phone number of the user

    Username: Unique ID that distinguishes users from each other for database access.

    Keywords: Common subjects, genres, authors, titles that can be shared between different Book descriptions, helping the user find similar Book objects that could be related to each other. Can be specified by the user in registering their account or by the previously searched books.

    Notification: Either contains a request from another user for a owned book (which can be accepted or declined), or an accepting notification for if the user's request for another book has been granted.

    Photograph: An optional picture to visually represent a Book object

    Geo location: A specified location for two users to transact a Book between each other, strictly for borrowing
**References**

    google.com (Defining ISBN, Contact Information, Geo location)

    Project specifications (Defining User, Owner, Borrower, Book, Photograph, Notification, Keywords)

**License**

    Copyright 2019 Team04 CMPUT301 University of Alberta

    BookExchange is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>.
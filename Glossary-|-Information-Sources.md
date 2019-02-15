**Terminology**

    User: Contains a unique username and contact information, can be an Owner as well as a Borrower 

    Owner: Can possess multiple Book objects for a Borrower to borrow from. Can view and manage each possessed Book's 
details

    Borrower: Can request and keep track of multiple Book objects taken from Owners

    Book: Contains information about a book, such as title, author, and unique ISBN. Can have an optional picture assigned to it. Has a status of available, requested, accepted, or borrowed.

    ISBN: International Standard Book Number, intended to be a unique book identifier for any book

**References**

    google.com (Defining ISBN)

    Project specifications (Defining User, Owner, Borrower, Book)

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
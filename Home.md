**SCDB is an interface for SQL Server which converts speech to database statements.**
<br>
<br>
**Statement:**  Anna owns a car.
<br>
**List:** Listall Anna? -> Anna own* a car.
<br>
**Question:** Who owns a car? -> Anna
<br>
**Statement as a question:** Anna owns a car? -> true
<br>*[owns is converted to own because it was a verb in the 3rd person singular]

The basic idea of SCDB is, to assign a predicate for a specific object and use that predicate later on without having to write a single line of code or having to deal with a database yourself.
<br>
Of course, there is a small API available (much WIP, but works fine for the most part), but there´s also a premade client.

**tl;dr**
<br>
It gets stuff done efficiently without you having to work.
### Vision Statement:
We propose a web application for the creation/sharing of mad-lib templates and completions. The interface should be intuitive and delight the user, fostering a positive relationship with users to encourage sharing. The goal is to become the "go-to" place for madlib enthusiasts.

### Feature List:
* Users create & store/retrieve mad-lib templates.
* Users create instances of mab-libs from existing templates, and fill in the blanks.
* Users can allow other users to edit their instances/collaborate(?).
* Device agnostic

### Use-Cases:

### UI Sketches:
- Homepage - throw the user straight into a session. Upon selecting script, take to game screen

- Game progression
  - Invite players -> dynamic list of players in session -> GO
  - Players select a word in sequence (1 > 2 > 3 > 1 > 2 > 3 etc.)
  - End screen displays sentences in sequence to every player simultaneously. Hilarity ensues. Perhaps basic chat is required here.

- Account
  - Your Scripts - list of your scripts.
  - Your templates - list of your templates.
  - Your details - name, display name?, email, date of birth, sexual preference, SSN
  - 

- Script CRUD
  - Create script accessed from global nav
  - Edit script provides same interface (can't think of any reason for them to differ)
  - Delete script via script list

### Architecture:
**Front-End:**
Web browser application, React.js

**Back-end:**
RESTful service built on Spring framework, Sql2o/JDBC for database layer.

**Packages:**
[TODO]
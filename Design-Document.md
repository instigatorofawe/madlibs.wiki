### Vision Statement:
We propose a web application for the creation/sharing of mad-lib templates and completions. The interface should be intuitive and delight the user, fostering a positive relationship with users to encourage sharing. The goal is to become the "go-to" place for mad lib enthusiasts.

### Feature List:
* Players create & store/retrieve mad-lib templates.
* Players create instances of mad libs from existing templates, and fill in the blanks.
* Players join a room via URL and take turns to select words for a template.
* Players can join at any time during the game (rolling session join). Players can be play without being registered.
* Chat persisting through game session.
* Device agnostic.

### Use-Cases:

### UI Sketches:
- Homepage - throw the user straight into a session. Upon selecting script, take to game screen

- Game progression
  - Invite players (link) -> display dynamic list of players in session -> GO button
  - Players select a word in sequence (1 > 2 > 3 > 1 > 2 > 3 etc.)
  - End screen displays sentences in sequence to every player simultaneously. Hilarity ensues. Perhaps basic chat is required here? Let's people type LOL when something funny happens. Reducing chat to a simple LOL button would technically suffice but would make the user aware of their lack of creativity. Share script to facebook/twitter. Upvote template.

- Anonymous script reading
  - Should allow finished scripts to be viewed by the public. Include share and binary rating on scripts. Suggested rating noun would be love (love heart icon).

- Account
  - Your Scripts - list of your scripts.
  - Your templates - list of your templates.
  - Your details - name, display name?, email, date of birth, SSN, sexual preference

- Script CRUD
  - Create script accessed from global nav
  - Edit script provides same interface (can't think of any reason for them to differ)
  - Delete script via script list (perhaps also via edit script page)

- Notes:
  - Game end screen - Due to the nature of mad libs, there are two main emotions that result from the process. There's "giddy with laughter" and general disappointment (accompanied with an awkward silence compounding the initial disappointment). People happy with the experience will play again. The latter response can lead to negative relationships with the app (through no direct fault of our own). Perhaps a delighting feature here could help smooth over disappointing outcomes. Something like a collaborative canvas would allow players to use the coincidental word associations that have humourous potential, but not in the context of the script. Solving the problem of the mad lib disappointing outcome sets this web application apart from others.

- Additional Notes:
  - Rolling join of session
  - 


### Architecture:
**Front-End:**
Web browser application, React.js

**Back-end:**
RESTful service built on Spring framework, Sql2o/JDBC for database layer.

**Packages:**
[TODO]
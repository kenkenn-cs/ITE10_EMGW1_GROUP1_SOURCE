# StudyHub: A Freshman Academic Resource Hub
 
A Web-Based Academic Resource Hub for First-Year IT and Computer Science Students
 
**Course:** ITE 10 – Introduction to Computing
**Project:** Final Group Project: Integrated Web Solution Analysis and Development
**School:** Caraga State University, College of Computing and Information Sciences
**Term:** AY 2026–2027, First Semester
**Section / Group No.:** EMGW1 / Group 1
**Instructor:** John Binze Escol
 
> **Unofficial student project.** StudyHub is a realistic but hypothetical scenario made for a class. It is not an official university website. The suggestion form is a **demo** and cannot send or store data.
 
## Group Members
 
| Member | Assigned role |
| --- | --- |
| Robert H. Singco | Project Leader and Requirements Analyst |
| Kenneth Tejada | HTML and Content Developer |
| Adrian Ralph E. Pastoriza | CSS and UI/UX Developer |
| Rodgie A. Pajanustan | Responsive Design and Accessibility Developer |
| Prime Demetri O. Racaza | Testing and Documentation Lead |
 
<!--ROBERT-->
## Website Purpose
 
First-year IT and Computer Science students must adjust quickly to new subjects and independent study. Learning materials are often scattered across group chats, social media posts and personal bookmarks. StudyHub gives these students one organized place to find reliable beginner learning resources, grouped by subject (HTML, CSS and programming), each with a short description and a link.
 
**Project category:** Education
**Intended users:** First-year IT and Computer Science students
 
<!--KENNETH-->
## Pages
 
| Page | File | Main content |
| --- | --- | --- |
| Home | `index.html` | Purpose, subject highlights and quick links |
| Resources | `pages/resources.html` | Resources grouped by subject |
| Help and Contact | `pages/help.html` | Study tips, FAQ and suggestion form |
 
All three pages link to one another through the navigation bar.
 
<!--ROBERT-->
## Website Requirements
 
| ID | Requirement |
| --- | --- |
| R01 | Students can identify the website's purpose. |
| R02 | Students can reach any page from every page. |
| R03 | Students can find a subject resource within 3 clicks. |
| R04 | Each resource has a title, description and working link. |
| R05 | The website is usable on mobile, tablet and desktop (tested at 375, 768 and 1280px). |
| R06 | Links and controls work by keyboard. |
| R07 | The suggestion form checks required fields (demonstration only). |
 
<!--PRIME-->
## How to Open the Website
 
1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html` to open it in any web browser. No installation or build step is needed.
 
Or visit the live website (see below).
 
## Links
 
- **Live website:** https://kenkenn-cs.github.io/
- **GitHub repository:** https://github.com/kenkenn-cs/ITE10_EMGW1_GROUP1_SOURCE
 
<!--ADRIAN-->
## Technologies Used
 
- HTML5 (semantic elements, lists, form controls)
- CSS3 (external stylesheet, Flexbox, media queries)
- No JavaScript, no backend, no database and no CSS frameworks
 
## Project Structure
 
```
studyhub/
├── index.html
├── pages/
│   ├── resources.html
│   └── help.html
├── css/
│   └── style.css
├── assets/
│   └── images/
│       ├── hero-books.svg
│       ├── icon-html.svg
│       ├── icon-css.svg
│       └── icon-code.svg
└── README.md
```
 
<!--PRIME-->
## Scope and Limitations
 
- The project covers beginner resources, three pages and responsive HTML and CSS design.
- It does not include user accounts, databases, file uploads or message delivery.
- The suggestion form is a labeled demonstration and does not send data. Please do not enter real personal information.
- The resource links lead to external websites that the group does not control. Their content may change or move.
- The scenario is not based on a formal survey.
 
<!--PRIME-->
## Acknowledgments and References
 
- MDN Web Docs, Mozilla Developer Network: https://developer.mozilla.org/
- The Odin Project: https://www.theodinproject.com/
- web.dev, Google: https://web.dev/
- CSS-Tricks: https://css-tricks.com/
- Harvard CS50x: https://cs50.harvard.edu/x/
- Python Software Foundation, The Python Tutorial: https://docs.python.org/3/tutorial/
- freeCodeCamp: https://www.freecodecamp.org/
- W3C Nu HTML Checker, W3C CSS Validator and WCAG 2.2, World Wide Web Consortium
- Images: original SVG illustrations created for this project
- **AI assistance:** Claude (Anthropic) was used to help draft website code, test scripts and documentation. The group reviewed the work and is responsible for explaining it.
 
 
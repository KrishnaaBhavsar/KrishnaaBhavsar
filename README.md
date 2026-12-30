<div align="center">

# 👋 Hey, I'm Krishna Bhavsar

**Full-Stack Developer · MERN Stack · Exploring AI & Machine Learning**

[![Open to internships and full-time roles](https://img.shields.io/badge/OPEN_TO-INTERNSHIPS_%26_FULL--TIME_ROLES-34D399?style=for-the-badge&labelColor=10243E)](https://www.linkedin.com/in/krishnaabhavsar07/)

[![Connect on LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&labelColor=10243E)](https://www.linkedin.com/in/krishnaabhavsar07/)
[![Browse my repositories](https://img.shields.io/badge/GitHub-Explore_my_work-8655D6?style=for-the-badge&logo=github&logoColor=white&labelColor=10243E)](https://github.com/KrishnaaBhavsar?tab=repositories)

[Projects](#projects) · [Tech stack](#stack) · [Coding challenges](#challenges)

</div>

---

I’m a **Computer Science and Engineering graduate** based in India 🇮🇳. I like building a feature and then tracing what happens behind it, from a click in React to the document that changes in MongoDB.

One question that took me from NoteFlow to SecureAuth was **“If two people use the same app, how does the server know whose data to return?”** That led me to build a login flow, verify cookies and use the authenticated account to decide which profile someone can edit.

<a id="projects"></a>
## 🚀 Projects worth exploring

| Project | What I built | What to look for |
| :--- | :--- | :--- |
| 🔐 **[SecureAuth](https://github.com/KrishnaaBhavsar/SecureAuth)** | An Express API for registration, login, profile updates and logout. | How Argon2, JWT cookies and authentication middleware work together. |
| 📝 **[NoteFlow](https://github.com/KrishnaaBhavsar/NoteFlow)** | A MERN app for creating, searching, editing and deleting notes. | How React keeps search results in sync when a note is deleted. |

<details>
<summary><strong>🔍 Inside SecureAuth · Why doesn't my profile URL need a user ID?</strong></summary>

The browser sends a cookie with the profile request. My middleware verifies the JWT, retrieves the matching account and attaches it to the request. The controller can then read the profile or update its name and bio without asking the browser to choose an account.

```mermaid
flowchart TD
    A[Profile request] --> B{Valid token?}
    B -->|No| C[401 Unauthorized]
    B -->|Yes| D[Load account from MongoDB]
    D -->|Missing| C
    D -->|Found| E[Attach req.user]
    E --> F[GET · Read profile]
    E --> G[PATCH · Edit name or bio]
    style B fill:#312E81,color:#FFFFFF,stroke:#A78BFA
    style C fill:#881337,color:#FFFFFF,stroke:#FDA4AF
    style E fill:#065F46,color:#FFFFFF,stroke:#34D399
```

[Explore SecureAuth →](https://github.com/KrishnaaBhavsar/SecureAuth)

</details>

<details>
<summary><strong>💡 Inside NoteFlow · What happens when I delete a note during a search?</strong></summary>

The Home page owns the notes and search text. After the API confirms deletion, I remove the note from the original list. React derives the visible results from that updated list, so clearing the search won’t bring the deleted note back.

[Explore NoteFlow →](https://github.com/KrishnaaBhavsar/NoteFlow)

</details>

<a id="stack"></a>
## 🧰 My tech stack

**Languages**

![JavaScript](https://img.shields.io/badge/JavaScript-14243B?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![C++](https://img.shields.io/badge/C%2B%2B-14243B?style=for-the-badge&logo=cplusplus&logoColor=659AD2)
![Python](https://img.shields.io/badge/Python-14243B?style=for-the-badge&logo=python&logoColor=FFD34E)

**Frontend**

![React](https://img.shields.io/badge/React-14243B?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-14243B?style=for-the-badge&logo=vite&logoColor=B59BFF)
![Bootstrap](https://img.shields.io/badge/Bootstrap-14243B?style=for-the-badge&logo=bootstrap&logoColor=C29FFA)
![HTML5](https://img.shields.io/badge/HTML5-14243B?style=for-the-badge&logo=html5&logoColor=FF7856)
![CSS](https://img.shields.io/badge/CSS-14243B?style=for-the-badge&logo=css&logoColor=89B4FF)

**Backend & data**

![Node.js](https://img.shields.io/badge/Node.js-14243B?style=for-the-badge&logo=nodedotjs&logoColor=79D578)
![Express](https://img.shields.io/badge/Express-14243B?style=for-the-badge&logo=express&logoColor=FFFFFF)
![MongoDB](https://img.shields.io/badge/MongoDB-14243B?style=for-the-badge&logo=mongodb&logoColor=59D88B)
![Mongoose](https://img.shields.io/badge/Mongoose-14243B?style=for-the-badge&logo=mongoose&logoColor=FF7979)
![JWT](https://img.shields.io/badge/JWT-14243B?style=for-the-badge&logo=jsonwebtokens&logoColor=FD83DE)

**Developer tools**

![Git](https://img.shields.io/badge/Git-14243B?style=for-the-badge&logo=git&logoColor=F77C62)
![GitHub](https://img.shields.io/badge/GitHub-14243B?style=for-the-badge&logo=github&logoColor=FFFFFF)
![Postman](https://img.shields.io/badge/Postman-14243B?style=for-the-badge&logo=postman&logoColor=FF9060)
![VS Code](https://img.shields.io/badge/VS_Code-14243B?style=for-the-badge)


<a id="challenges"></a>
## 🧩 Problem solving

- 💻 **400+ LeetCode problems** solved, with C++ as my go-to language for DSA.
- 🏅 **GeeksforGeeks 160 Days of DSA Challenge** — practice across arrays, trees, graphs and more.
- 🎓 **B.Tech in Computer Science and Engineering** · 8.88 CGPA

---

<div align="center">

### 💬 Have a role or project in mind?

I’m open to **internships and full-time roles** in software engineering and full-stack development. I’d especially love to work on a product where I can build web features and explore applied AI.

**[Connect with me on LinkedIn ↗](https://www.linkedin.com/in/krishnaabhavsar07/)**

</div>

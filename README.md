# `> whoami`

```java
public class JuanDiegoRojas implements Developer {

    String   role       = "Systems Engineering Student & Data Structures TA";
    String   university = "Pontificia Universidad Javeriana";
    String   location   = "Bogotá, Colombia 🇨🇴";
    String[] focus      = { "Fullstack (Java + React)", "Distributed Systems", "Machine Learning" };
    String[] learning   = { "React", "Production-grade REST APIs", "ML model deployment" };
    boolean  openToWork = true;   // Junior Fullstack Developer

    public String motto() {
        return "Build it, break it, understand it, improve it.";
    }
}
```

I'm a Systems Engineering student who likes building software that solves real problems: distributed architectures in C, concurrent systems with POSIX, machine learning pipelines in Python and backend development with Java and Spring Boot. Teaching Assistant for **Data Structures** since August 2026.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juandiegorojasosorio/)
[![Email](https://img.shields.io/badge/Email-juan__rojas09@hotmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:juan_rojas09@hotmail.com)
![Status](https://img.shields.io/badge/Status-Open%20to%20work-2EA44F?style=flat-square)

---

## `$ cat stack.txt`

| | |
|:--|:--|
| **Languages** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Data & ML** | ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logoColor=white) |
| **Backend & Frontend** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![H2](https://img.shields.io/badge/H2-09476B?style=flat-square&logoColor=white) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![ZeroMQ](https://img.shields.io/badge/ZeroMQ-DF0000?style=flat-square&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) |

---

## `$ ls projects/`

<table>
<tr>
<td width="50%" valign="top">

### 🚦 [Urban Traffic Platform](https://github.com/juan-ballesteross/gestion-trafico-urbano-distribuido)
Distributed system on **three physical nodes** that monitors traffic in real time, detects congestion with a rules engine and controls traffic lights autonomously.

**Highlights**
- Four ZeroMQ patterns: PUB/SUB, PUSH/PULL, REQ/REP, XSUB/XPUB
- Automatic database **failover** to a replica node
- Single-thread vs multithread benchmark at nanosecond level

<sub>`C` `ZeroMQ` `POSIX Threads` `Linux`</sub>

</td>
<td width="50%" valign="top">

### 🎟️ [Concurrent Reservation System](https://github.com/Jr-412/Sistemas-Operativos/tree/main/Proyecto_SO)
Client-server system where multiple concurrent agents send requests to a central controller through **POSIX named pipes**.

**Highlights**
- Mutex-protected shared data, no race conditions
- Pthread-based simulated clock
- 7 documented test scenarios

<sub>`C` `POSIX` `Pthreads` `IPC` `Linux`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Supervised Classification: Census Income
End-to-end ML pipeline that predicts whether a person earns over $50K a year (UCI Adult dataset).

**Highlights**
- Full EDA and One-Hot Encoding preprocessing
- Neural networks and Gaussian Naive Bayes
- **GridSearchCV** + 5-fold **StratifiedKFold**, selected by F1-score

<sub>`Python` `Scikit-learn` `Pandas` `NumPy` `Matplotlib`</sub>

</td>
<td width="50%" valign="top">

### 🚗 [Unitrip](https://github.com/Jr-412/Unitrip)
University carpooling application built as a team.

**Highlights**
- Backend and persistence layer
- Data model for users, vehicles and routes
- Collaborative workflow with Git and GitHub

<sub>`Java` `Spring Boot` `Maven` `Git`</sub>

</td>
</tr>
</table>

---

## `$ git log --focus`

<details>
<summary><b>🌐 Fullstack Development</b></summary>
<br>

Building maintainable applications from the database to the user interface.

`Java` `Spring Boot` `React` `REST APIs`

</details>

<details>
<summary><b>⚙️ Systems & Distributed Computing</b></summary>
<br>

Concurrency, inter-process communication and fault-tolerant architectures.

`C` `Linux` `POSIX` `ZeroMQ`

</details>

<details>
<summary><b>🤖 Machine Learning</b></summary>
<br>

Turning data into models that support decisions.

`Python` `Scikit-learn` `Neural Networks`

</details>

---

## `$ stats`

<details>
<summary><b>📈 GitHub stats</b></summary>
<br>

<img height="150" src="https://github-readme-stats.vercel.app/api?username=Jr-412&show_icons=true&theme=github_dark&hide_border=true" alt="GitHub stats" />
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jr-412&layout=compact&theme=github_dark&hide_border=true" alt="Top languages" />

</details>

---

<sub>`// Thanks for stopping by. Let's build something.` 🚀</sub>

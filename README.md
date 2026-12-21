### Hi, I'm Quang Nguyen

I'm a software engineer at Microsoft and **Lead Engineer, VPS Atlas**. At Microsoft I build data pipelines on Azure and evaluate AI agents before release. For Atlas I built member onboarding, editable profiles, and membership application review. I also co-founded Pathwise Mentorship.

[Portfolio](https://quangng14.github.io/) · [Engineering experience](https://quangng14.github.io/resume/#timeline) · [About VPS](https://vpsusa.org/about)

### Active projects and writing

- [Spend Guard](https://github.com/QuangNg14/spend-guard): Spend controls in Go where an approval waits durably in Temporal, a correction posts as a ledger reversal, and a local model reads receipts with tools. On 48 synthetic test receipts, the model plus a deterministic printed-total check, re-scored on the same recordings, reached the correct final state in all 48. The first model run reached 47 or 48, and a rules baseline 30. Everything runs locally.
- [Quorum KV](https://github.com/QuangNg14/quorum-kv): A Raft key-value store in Go, written from the paper. A checker found no linearizability violations in 500 simulated histories with crashes and partitions, and batching raised 3-node write throughput 7.8x. Measured on one laptop, with process crashes only.
- [Payout Replay](https://github.com/QuangNg14/payout-replay): A worker can lose its acknowledgement even after a refund commits. In this Go and PostgreSQL experiment, two workers and a retry recorded one $20 refund. The $2 difference between the synthetic ledger and bank report stayed visible.
- [Eval Workbench](https://github.com/QuangNg14/eval-workbench): A blind ballot compares frozen responses case by case. The five-case demo shows a saved vote surviving a new browser session, a regression, and an abstention. The votes are scripted, not human preference scores. [Download captioned walkthrough (2:18, MP4)](https://raw.githubusercontent.com/QuangNg14/eval-workbench/main/docs/browser-ballot.mp4).
- [When a full scan beats an index](https://github.com/QuangNg14/posting-list-lab/blob/main/docs/when-a-full-scan-beats-an-index.md): My C++ search benchmark returned the same ranked hits and scores either way. Rare terms favored the index; for a term present in all 12,000 documents, the full scan was faster.
- [Eventline Forecast](https://github.com/QuangNg14/eventline-forecast): Next-hour demand forecasts in Python, with features limited to what was known at the time. On 720 held-out hours of Seoul bike rentals, ridge regression had a mean absolute error of 172 rentals per hour, against 283 for repeating the same hour from the previous day.
- [Clause Trace](https://github.com/QuangNg14/clause-trace): Which version of a contract clause applied on a given date? A SQLite ledger returns the exact text, its effective dates, and a source citation. The sample agreements are fictional.

### Earlier highlights

- [Hatch](https://hatch.riceapps.org/): Rice University's student-built course scheduler, deployed for 500+ students. As co-president of Rice Apps, I led a team of 9 that added a four-year degree planner and course evaluations.
- **NextStep:** At Rice Apps (2020–2021), our team built a COVID-19 SMS resource bot that served 2,000+ users at Texas Children's Hospital.
- **SLB engineering culture game:** In my Rice senior design capstone, an apprenticeship with SLB leaders and engineers, I was tech lead and backend developer for a game designed for engineers to play during the workday and before meetings, built around team culture and environmental awareness. About 40 SLB engineers used it after release.
- [Pathwise Mentorship website](https://www.thepathwise.org/): I built the site for the mentorship program I co-founded.
- [Rice CS Club website](https://csclub.rice.edu/): I maintained the club's website as its webmaster.

### A little about me

- 🎓 I earned a BS in Computer Science at Rice University, with minors in Financial Computation and Modeling and Data Science
- 😄 I was a SWE intern at Meta in 2022 and NVIDIA in 2023
- 🔭 I’m currently working on helping students in the Vietnamese community to find and achieve their dream internships
- 👯 I’m looking to collaborate on making a chatbot for resources in finding jobs and graduate schools
- 💬 Ask me about my journey in software engineering and how to find internships
- ⚡ Fun fact: I love playing League of Legends

### :zap: GitHub Stats

<table>
<tr>
  <td width="48%">
    <img src="https://github-readme-stats.vercel.app/api?username=QuangNg14&show_icons=true&hide=contribs,issues&hide_border=true" />
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=QuangNg14&layout=compact&show_icons=true&hide_border=true" />
  </td>
</tr>
<table>

### Languages and Tools:
<img align="left" alt="Python" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/python/python.png" />
<img align="left" alt="C++" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/cpp/cpp.png" />
<img align="left" alt="Java" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/java/java.png" />
<img align="left" alt="JavaScript" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/javascript/javascript.png" />
<img align="left" alt="TypeScript" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/typescript/typescript.png" />
<img align="left" alt="C#" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/csharp/csharp.png" />
<img align="left" alt="SQL" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/sql/sql.png" />
<img align="left" alt="PHP" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/php/php.png" />
<img align="left" alt="HTML" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/html/html.png" />
<img align="left" alt="CSS" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/css/css.png" />
<img align="left" alt="R" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/r/r.png" />
<img align="left" alt="Go" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/go/go.png" />
<img align="left" alt="React" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/react/react.png" />
<img align="left" alt="Node.js" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/nodejs/nodejs.png" />
<img align="left" alt="Flask" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/flask/flask.png" />
<img align="left" alt=".NET" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/dotnet/dotnet.png" />
<img align="left" alt="Express.js" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/express/express.png" />
<img align="left" alt="GraphQL" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/graphql/graphql.png" />
<img align="left" alt="Git" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/git/git.png" />
<img align="left" alt="Docker" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/docker/docker.png" />
<img align="left" alt="Azure" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/azure/azure.png" />
<img align="left" alt="AWS" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/aws/aws.png" />
<img align="left" alt="Visual Studio Code" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/visual-studio-code/visual-studio-code.png" />
<img align="left" alt="Jupyter Notebook" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/jupyter-notebook/jupyter-notebook.png" />
<img align="left" alt="MongoDB" width="26px" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/mongodb/mongodb.png" />

<br />
<br />

### 📫 Contact me via:

[LinkedIn](https://www.linkedin.com/in/quang1401/)

<!--
**QuangNg14/QuangNg14** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

 
<p align="center">
  <img src="Assets/Banner/repository-banner.png" alt="FFUF Master Academy" width="100%">
</p>

<h1 align="center">⚡ FFUF Master Academy</h1>

<p align="center">
  A structured, hands-on learning platform for mastering FFUF — from web fuzzing fundamentals to advanced content discovery and authorized web security assessments.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License">
  <img src="https://img.shields.io/badge/Open%20Source-Yes-success.svg" alt="Open Source">
  <img src="https://img.shields.io/badge/Documentation-Markdown-blue.svg" alt="Markdown">
  <img src="https://img.shields.io/badge/Focus-Web%20Security-red.svg" alt="Web Security">
  <img src="https://img.shields.io/badge/Learning-Hands--On-orange.svg" alt="Hands-On Learning">
</p>

---

## 🤖 AI Learning Assistant

<p align="center">
  <img src="Assets/Screenshots/01_FFUF_Academy_Overview.png" alt="FFUF Master Academy AI Assistant" width="850">
</p>

<p align="center">
  **Learn FFUF with an interactive AI instructor.**
</p>

<p align="center">
  <a href="https://chatgpt.com/plugins/plugins_6b11a66acd1c8191a1d74c28e35bda0d">
    <img src="https://img.shields.io/badge/Launch-FFUF%20Master%20Academy-00b8d9?style=for-the-badge&logo=openai&logoColor=white" alt="Launch FFUF Master Academy">
  </a>
</p>

The FFUF Master Academy assistant is designed to support the repository's learning journey. It can explain web fuzzing concepts, walk through FFUF commands, analyze command output, guide lab exercises, and reinforce learning through interactive instruction.

**What you can do with the assistant:**
- Learn FFUF from the beginning.
- Understand commands, flags, and configuration options.
- Explore FUZZ keywords, wordlists, and payload injection.
- Practice directory, file, parameter, header, and API fuzzing.
- Understand matchers, filters, and response analysis.
- Get guidance while completing academy labs.
- Analyze FFUF commands and their output step by step.
- Review concepts and troubleshoot learning exercises.

---

## 📖 About

**FFUF Master Academy** is an open-source educational project dedicated to teaching FFUF through structured documentation, practical exercises, technical references, quizzes, and penetration testing workflows.

FFUF (Fuzz Faster U Fool) is a fast web fuzzer commonly used for discovering web content and testing different parts of HTTP requests.

This academy goes beyond command memorization. It focuses on understanding how web fuzzing works, how FFUF processes input sources, how HTTP responses should be interpreted, and how to conduct structured and responsible web security assessments.

The curriculum progresses from beginner fundamentals to advanced fuzzing techniques, practical labs, automation, and professional assessment workflows.

## ✨ Features

- 📘 **Structured Course** — A progressive learning path covering FFUF fundamentals, architecture, HTTP concepts, command structure, and advanced features.
- ⚡ **Cheat Sheet** — A quick reference for frequently used FFUF commands, flags, fuzzing techniques, and workflows.
- 🔍 **Web Content Discovery** — Detailed lessons covering directory, file, extension, parameter, API, and virtual-host discovery.
- 🧠 **Advanced Fuzzing Techniques** — Explore Clusterbomb, Pitchfork, Sniper, recursive fuzzing, encoders, and custom input providers.
- 🎯 **Matcher & Filter Reference** — Understand response matching, filtering, autocalibration, and noise reduction.
- 🧪 **Hands-on Labs** — Guided practical exercises covering basic fuzzing, request manipulation, advanced techniques, and real-world workflows.
- ❓ **Quizzes & Final Exam** — Knowledge checks, answer explanations, and a comprehensive final assessment.
- 🛡️ **Pentesting Methodology** — Reconnaissance, web enumeration, fuzzing workflows, finding validation, evidence collection, and reporting.
- 📚 **Reference Library** — Technical references for commands, CLI flags, input options, request configuration, authentication, proxies, and output formats.
- 🤖 **AI Learning Assistant** — An interactive assistant that helps learners understand concepts and work through the curriculum.
- 📊 **Visual Learning** — Screenshots, diagrams, command examples, and workflow illustrations.
- ⚙️ **Automation** — Practical Bash and Python automation, JSON output processing, and automated reporting workflows.

## 📸 Academy Preview

<p align="center">
  <strong>FFUF Cheat Sheet</strong><br>
  <img src="Assets/Screenshots/06_FFUF_Cheat_Sheet.png" alt="FFUF Cheat Sheet Preview" width="850">
</p>

<p align="center">
  <strong>Academy Lesson Interface</strong><br>
  <img src="Assets/Screenshots/02_Academy_Lesson_Interface.png" alt="FFUF Academy Lesson Interface" width="850">
</p>

<p align="center">
  <strong>Hands-on Lab — HTB Web Enumeration</strong><br>
  <img src="Assets/Screenshots/03_HTB_Web_Enumeration_Lab.png" alt="HTB Web Enumeration Lab" width="850">
</p>

<p align="center">
  <strong>Final Exam</strong><br>
  <img src="Assets/Screenshots/04_Final_Exam_Questions.png" alt="FFUF Final Exam Questions" width="850">
</p>

<p align="center">
  <strong>Answer Key & Explanations</strong><br>
  <img src="Assets/Screenshots/05_Answer_Explanations.png" alt="FFUF Answer Explanations" width="850">
</p>

<p align="center">
  <strong>AI Learning Assistant</strong><br>
  <img src="Assets/Screenshots/01_FFUF_Academy_Overview.png" alt="FFUF AI Learning Assistant" width="850">
</p>

---

## 📂 Repository Structure

```text
FFUF-MasterAcademy/
│
├── 01_Cheat_Sheet/
│   ├── FFUF_Cheat_Sheet.md
│   └── README.md
│
├── 02_Course/
│   ├── 01_Introduction.md
│   ├── 02_Web_Application_and_HTTP_Basics.md
│   ├── ...
│   ├── 35_Real_World_Fuzzing_Workflows.md
│   └── README.md
│
├── 03_FFUF/
│   ├── Part_01_Introduction/
│   ├── Part_02_Architecture/
│   ├── Part_03_Core_Concepts/
│   ├── Part_04_Advanced_Features/
│   ├── Part_05_Labs/
│   └── README.md
│
├── 04_Reference/
│   ├── 01_FFUF_Commands.md
│   ├── 02_FFUF_CLI_Flags.md
│   ├── ...
│   ├── 18_Scraper_Reference.md
│   └── README.md
│
├── 05_Labs/
│   ├── Part_01_Basic_Fuzzing/
│   ├── Part_02_Web_Enumeration/
│   ├── Part_03_Request_Fuzzing/
│   ├── Part_04_Advanced_Fuzzing/
│   ├── Part_05_Real_World/
│   ├── Part_06_CTF_and_HTB/
│   ├── Part_07_Operational_Security/
│   ├── Part_08_Automation/
│   └── README.md
│
├── 06_Quizzes/
│   ├── Part_01_Fundamentals/
│   ├── Part_02_Web_Enumeration/
│   ├── Part_03_Request_Fuzzing/
│   ├── Part_04_Advanced_Features/
│   ├── Part_05_Real_World/
│   ├── Part_06_Automation/
│   ├── Part_07_Final_Exam/
│   └── README.md
│
├── 07_Pentest/
│   ├── 01_Reconnaissance.md
│   ├── 02_Web_Enumeration.md
│   ├── 03_FFUF_Workflow.md
│   ├── 04_Advanced_Fuzzing.md
│   ├── 05_Finding_Validation.md
│   ├── 06_Reporting.md
│   ├── README.md
│   └── Resources/
│
├── Assets/
│   ├── Banner/
│   │   └── repository-banner.png
│   ├── Diagrams/
│   │   ├── 01_FFUF_Architecture.png
│   │   ├── 02_FFUF_Execution_Workflow.png
│   │   ├── 03_HTTP_Request_Response_Lifecycle.png
│   │   ├── 04_Matcher_and_Filter_Architecture.png
│   │   └── 05_FFUF_Pentest_Methodology.png
│   ├── Logos/
│   │   └── logo.png
│   └── Screenshots/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── pull_request_template.md
│
├── .gitignore
├── .markdownlint.json
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── ROADMAP.md
└── SECURITY.md
```

---

## 🗺️ Learning Path

The academy follows a progressive learning sequence:

```text
          Cheat Sheet
               │
               ▼
          Fundamentals
               │
               ▼
        FFUF Core Concepts
               │
               ▼
       HTTP & Request Fuzzing
               │
               ▼
        Advanced Features
               │
               ▼
          Reference Study
               │
               ▼
         Hands-on Labs
               │
               ▼
             Quizzes
               │
               ▼
       Real-World Scenarios
               │
               ▼
       Pentesting Workflows
               │
               ▼
           Final Exam
               │
               ▼
       AI-Assisted Learning
```

## 📚 What You'll Learn

| Area | Topics |
|---|---|
| Fundamentals | FFUF purpose, installation, architecture, and command structure |
| HTTP Basics | HTTP requests, responses, methods, headers, cookies, and status codes |
| Core Usage | Target URLs, FUZZ keywords, payload injection, and wordlists |
| Content Discovery | Directory, file, extension, and hidden resource discovery |
| Request Fuzzing | Header, cookie, POST body, JSON, and HTTP method fuzzing |
| Parameter Discovery | GET and POST parameter name and value fuzzing |
| Virtual Hosts | Virtual-host discovery and Host header fuzzing |
| Advanced Features | Clusterbomb, Pitchfork, Sniper, recursion, and encoders |
| Response Analysis | Matchers, filters, autocalibration, and false-positive reduction |
| Configuration | Authentication, proxies, request templates, and execution settings |
| Automation | Bash, Python, bulk fuzzing, JSON processing, and reporting |
| Assessment | Reconnaissance, enumeration, validation, evidence, and reporting |

## 🎓 Learning & Assessment

The academy combines theory and practice to help learners measure their progress.

- **Course Lessons:** Build a strong understanding of FFUF and web fuzzing.
- **Technical Documentation:** Explore FFUF architecture, internals, and advanced capabilities.
- **Reference Materials:** Quickly review commands, flags, and configuration options.
- **Hands-on Labs:** Apply concepts in controlled training environments.
- **Quizzes:** Test knowledge after learning sections.
- **Answer Keys:** Review correct answers and explanations.
- **Final Exam:** Evaluate knowledge across the curriculum.
- **Pentest Resources:** Practice organizing authorized web security assessments.

## 🔐 Responsible Use

FFUF is a powerful web security assessment tool. All examples and practical exercises in this academy are intended for:

- Systems you own.
- Isolated training environments.
- Authorized penetration testing engagements.
- Explicitly permitted security assessments.

Always verify authorization and scope before interacting with any target.

Use controlled request rates, respect application limits, and avoid destructive or unauthorized testing. Discovering a resource does not automatically mean that it is vulnerable.

Never use the material to access systems without permission.

## 🌍 Open Source & Community

FFUF Master Academy is an open-source educational project created to make practical web security learning more accessible.

Students, developers, cybersecurity learners, web penetration testers, and security researchers are welcome to explore the material, suggest improvements, report issues, and contribute.

If you find this project useful, consider giving the repository a ⭐.

## 🤝 Contributing

Contributions are welcome!

You can contribute by:

- Improving technical documentation.
- Creating practical lab exercises.
- Reviewing FFUF command examples.
- Adding diagrams and visual explanations.
- Improving quizzes and learning materials.
- Expanding wordlist and fuzzing references.
- Reporting errors or suggesting improvements.

Before contributing, please review:

- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security Policy](SECURITY.md)

## 🚀 Roadmap

### Current Release

- [x] Structured documentation
- [x] FFUF Cheat Sheet
- [x] Core learning curriculum
- [x] FFUF architecture and technical documentation
- [x] Advanced feature documentation
- [x] Reference materials
- [x] Hands-on labs
- [x] Quizzes and answer keys
- [x] Final examination
- [x] Pentesting workflows and resources
- [x] AI Learning Assistant

### Future Improvements

- [ ] Interactive documentation website
- [ ] Additional advanced web fuzzing scenarios
- [ ] More practical API security exercises
- [ ] Expanded real-world assessment challenges
- [ ] More visual diagrams and walkthroughs
- [ ] Video-based lessons
- [ ] Expanded automation examples
- [ ] Additional learning resources

## 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute the project in accordance with the license terms.

See [LICENSE](LICENSE) for details.

## 👨‍💻 Author

**Mertcan Kayırıcı**

Cybersecurity • Web Security • Open Source • Continuous Learning

🐙 [GitHub Profile](https://github.com/MertcanKayirici)

---

<p align="center">
  **Part of the Master Academy open-source cybersecurity education series.**
  <br><br>
  Learn • Practice • Analyze • Verify
  <br><br>
  Made with ❤️ for the cybersecurity community.
</p>

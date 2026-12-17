---
layout: home
---

## Prerequisite

This course requires a good understanding of the x86 computer architecture (CSCB58), good C/UNIX system programming skills (CSCB09), and good coding practices (CSCB07).

## Course Staff

We encourage you to post questions regarding course materials and projects on Piazza. However, if you need extended support, the course staff will hold office hours.

<div class="grid">
    <div class="hrow row">
        <div class="hcolumn column3"></div>
        <div class="column3">Office Hours</div>
        <div class="column3">Location</div>
        <div class="column3">Contact</div>
    </div>
    <div class="row">
        <div class="hcolumn column3">Thierry Sans</div>
        <div class="column3">{{site.data.settings.instructor.hours}}</div>
        <div class="column3">{{site.data.settings.instructor.location}}</div>
        <div class="column3">{{site.data.settings.instructor.contact}}</div>
    </div>
    {% for a in site.data.settings.assistants %}
    <div class="row">
        <div class="hcolumn column3">{{a.name}}</div>
        <div class="column3">{{a.hours}}</div>
        <div class="column3">{{a.location}}</div>
        <div class="column3">{{a.contact}}</div>
    </div>
    {% endfor %}
</div>

## Course Timing

<div class="grid">
    <div class="hrow row">
        <div class="hcolumn column3"></div>
        <div class="column3">Time</div>
        <div class="column3">Location</div>
        <div class="column3">Instructor</div>
    </div>
    {% for t in site.data.settings.timings %}
    <div class="row">
        <div class="hcolumn column3">{{t.section}}</div>
        <div class="column3">{{t.time}}</div>
        <div class="column3">{{t.location}}</div>
        <div class="column3">{{t.instructor}}</div>
    </div>
    {% endfor %}
</div>

## Course Information

- The [course website]({{site.data.settings.website}}) and its [Github repository]({{site.data.settings.github}})

	One of the nice things about using Github for the course website is that you can contribute to the course website. If you see something on the course website that should be fixed, or want to improve the UI, please feel free to submit a pull request. 

- [The Piazza discussion Board]({{ site.data.settings.piazza }})

	The discussion board is the best place to ask technical questions, and general questions about the course, projects and labs. For personal issues, please use private posts. I try to respond by the end of the next day. However, due to volume, it may take longer, especially on weekends.

- The [anonymous feedback form]({{site.data.settings.feedback}})

	If you have feedback about the course, you can send an anonymous feedback to the course instructor (you also have the *option* of including your name). Since the sender cannot be determined, comments sent through the feedback form are considered public, and they may receive a response at the beginning of class or on the discussion board.

## Marking Scheme

The numeric marks of the projects and final exam will be used to compute a composite numeric score that will determine your final letter grade for the course. The weighting of course work is set as:

<div class="grid">
    <div class="hrow row">
        <div class="hcolumn column4"></div>
        <div class="column4">Weight</div>
    </div>
    <div class="row">
        <div class="hcolumn column4">Projects</div>
        <div class="column4">60% (4 projects, 15% each)</div>
    </div>
    <div class="row">
        <div class="hcolumn column4">Final Exam</div>
        <div class="column4">40%</div>
    </div>
</div>

A mark of **at least 50% on the final exam** is required to pass the course. If you receive less than 50% on the final exam, your overall course grade will be capped at 45.

## Submission and Grading Policy

### Team submissions

Submit each project through your team's Classroom 50 repository. Unless the project handout identifies a task as individual, you may design, implement, test, and debug the solution together.

Use your own GitHub account for your commits. Maintain a short `CONTRIBUTIONS.md` file in the repository describing what each member did and what you worked on together. Include design, pair programming, testing, debugging, and code review, even when only one person committed the changes. Before the deadline, each member must review the submission and confirm that the file accurately describes their contributions.

Commit all files needed to build and run your program. Test a fresh checkout before the deadline. **A submission that does not compile or run correctly may receive a mark of zero.**

### Individual assessment

Team members normally receive the same project mark. The instructor may assign different marks based on each member's contributions and demonstrated understanding of the solution.

You must be able to explain the team's overall design, how the components interact, and why the team made its main design decisions. You must also be able to explain, modify, and debug the code you wrote or developed jointly.

The instructor may ask any team member to walk through the code or demonstrate a small change individually. The teaching team will consider the demonstration, the contribution statement, and the repository history together. Commit counts alone do not determine your mark.

### Deadlines and re-mark requests

Each team has **four late days** to share across the four projects. You may use them in whole-day increments. Once you have used all four days, late submissions will no longer be accepted. No make-up work is offered for missed or poorly completed projects.

If an emergency prevents you from completing coursework or attending an exam, contact the instructor immediately.

To request a re-mark, contact your TA **within one week** of receiving your mark. Identify the specific grading error or rubric criterion you are questioning and explain why you believe it should be reconsidered.

## AI Policy

The Pintos projects are designed to teach you how to design, implement, debug, and reason about an operating system. **You may use AI to help you learn. You and your teammates must design and implement the solution yourselves.** This policy applies to project code, tests, experiments, leaderboard submissions, and design documents.

### Permitted uses

You may ask AI tools to:

- Explain operating system concepts, documentation, C syntax, APIs, or development tools.
- Explain an error message, kernel panic, failed assertion, or test result.
- Suggest debugging strategies, invariants to check, or test ideas.
- Review code you have written and ask questions that help you identify problems yourself.

For example, you may ask “What does this assertion mean?” or “What should I inspect when debugging a priority donation issue?”

### Prohibited uses

You may not ask AI tools to:

- Design a solution to a project requirement or produce an algorithm for you to implement.
- Write, complete, rewrite, or refactor any part of your implementation or tests, including through patches, diffs, or autocomplete.
- Locate a bug and supply the fix for you.
- Write design document answers describing code or decisions you did not develop yourself or with your team.

For example, you may not ask “How should I implement priority donation in Pintos?” or “Fix my system call handler.” **Understanding or rewriting an AI-generated solution does not make it permissible.**

### Tool settings

Disable AI autocomplete while working on project code. Conventional editor features such as variable and function name completion and non-AI snippets are permitted.

Each project repository includes an `AGENTS.md` file describing the permitted uses of AI. Do not modify, remove, weaken, or bypass it. When using a chat interface, paste its contents at the beginning of the conversation. Coding agents may be used only in a read-only teaching mode consistent with this policy. They may not edit or generate project code.

If you are unsure whether a particular use is permitted, ask the teaching staff before using the tool.

## Academic Integrity

You are expected to comply with the University's [Code of Behaviour on Academic Matters](https://governingcouncil.utoronto.ca/secretariat/policies/code-behaviour-academic-matters-0) and the AI Policy above.

### Collaboration and outside assistance

You may collaborate freely within your team on shared tasks. Complete any task designated as individual on your own.

With students outside your team, you may discuss course concepts, clarify project requirements, and troubleshoot the development environment. Do not exchange solutions, implementation strategies specific to the project, code, or answers to written questions.

Use Piazza or office hours for project-specific help. Apart from the AI uses permitted above, do not seek project-specific assistance on other websites, in external forums, or in private chats outside your team. Use a private Piazza post if your question includes solution details.

Do not consult existing project solutions, share your solution outside your team and the teaching staff, or make it publicly available, even after the course ends.

If a handout permits code snippets from the web, cite the source in a code comment for any snippet longer than five lines, even if you modify it. Do not reuse snippets longer than 25 lines. Citing a source does not authorize its use.

### Individual responsibility in team projects

**You are responsible for your own conduct. A teammate's violation does not automatically make you responsible for that violation.** Your involvement will be considered individually, including what you knew or reasonably should have known and whether you helped commit or conceal the violation.

Review your team's work before submission. If you have reason to believe that a contribution violates course policy, contact the instructor privately as soon as possible, preferably before the deadline. If you discover the issue after submission, contact the instructor promptly. Explain what you observed. You do not need to investigate your teammate or prove that a violation occurred.

### Assessment and suspected misconduct

The teaching staff may use code and text analysis tools to compare submissions with current and past coursework and publicly available material. Suspected offences will be handled under the University's Code of Behaviour on Academic Matters.

If a teammate's conduct prevents a fair assessment of your work, the instructor may assess your contributions separately through a code walkthrough or a limited individual task covering the affected learning objectives. This assessment is an exception to the general rule on make-up work. Its purpose is to give you an opportunity to demonstrate what you learned without having to redo the entire project.

Difficulty explaining code may affect your individual mark under the grading criteria above. On its own, it does not establish academic misconduct.

## Accessibility Needs

The University of Toronto is committed to accessibility. If you require accommodations for a disability, or have any accessibility concerns about the course, the classroom or course materials, please contact Accessibility Services as soon as possible: <https://www.utsc.utoronto.ca/ability/welcome-accessability-services>

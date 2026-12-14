---
author: James Duncan
pubDatetime: 2026-12-14T21:00:00+11:00
title: "Passing the New IRAP 2.0 Training Course and Assessment"
slug: passing-irap-2-training-course-assessment
featured: false
draft: false
tags:
  - cyber-security
  - irap
  - ism
  - security-assessment
description: "My experience completing the IRAP 2.0 course and assessment, with practical tips on preparation, hands-on testing, evidence collection and report writing."
---

# Passing the New IRAP 2.0 Training Course and Assessment

I first became an IRAP assessor in 2022, and four years later to retain my IRAP membership, I had to attend the new IRAP 2.0 Training Course and successfully pass the assessment. The training course was delivered through the  [Australian Information Security Academy (AusISA)](https://ausinfosec.academy/). The updated course marks a significant change from previous versions of the course, with greater emphasis on assessing controls through a variety of techniques, particularly direct, hands-on technical testing at the system level. That practical focus aligns closely with my assessment background, so I welcomed the changes. After completing the exam and submitting my report and controls matrix, I was pleased to hear I’d passed all assessment components. I scored **94.3% on the exam**, **8 out of 8 for the reflections**, **2.5 out of 3 for the controls matrix** and **13 out of 15 for the report**.

If you're an existing IRAP assessor still needing to complete the course or someone looking to join IRAP for the first time, expect to put your assessment skills to the test and to learn a few new things along the way. 

Here's what to expect and how Id' prepare if I were doing it again. 

<figure>
  <img
    src="/images/irap-2/irap_marks.png"
    alt="IRAP assessment pass marks"
    style="display: block; margin: 0 auto; max-width: 100%; height: auto;"
  />
  <figcaption style="text-align: center; margin: 0.5rem 0 0; font-size: 0.9em; font-style: italic;">
    My IRAP 2.0 assessment results
  </figcaption>
</figure>

## What to expect
As with previous versions of the course, you’re expected to arrive with experience assessing systems against Australian Government security frameworks, including the Information Security Manual (ISM). The biggest change I noticed in IRAP 2.0 was the level of hands-on technical assessment experience assumed. If most of your assessment work has involved reviewing documentation and conducting interviews, this may catch you off guard. There is still documentation to review and interviews to be conducted, but for many of the controls in the lab, direct hands-on technical testing provided stronger evidence if a control was implemented effectively or not. We spent roughly half our time learning how ASD expects assessments to be conducted and reported, and the other half putting that into practice in a virtual lab.

For me, this practical emphasis is a much needed improvement to the overall IRAP assessment approach. When a control is meant to enforce a rule on a system, checking the configuration and observing what actually happens provides a stronger type of evidence. This approach ultimately gives system owners and authorising officers a more accurate picture of their security posture. 
### A practical example

Consider ISM-1622:

> PowerShell is configured to use Constrained Language Mode.

You could review the system’s security documentation or ask an administrator whether this has been configured. However, to obtain stronger evidence that this control is implemented and operating effectively, we should perform additional tests. To do this, open PowerShell on an endpoint and inspect the current session’s language mode by running the following command:

```powershell
$ExecutionContext.SessionState.LanguageMode
```

If the command returns `ConstrainedLanguage`, you have confirmed that the session you examined is operating in Constrained Language Mode and ISM-1622 has been implemented. To take this a step further, to test if Constrained Language Mode is operating effectively, you could attempt a benign operation that Constrained Language Mode should restrict and check whether it is blocked. To do this, open PowerShell on an endpoint and run the following command:

```powershell
[System.Console]::WriteLine("Testing Constrained Language Mode")
```

If the command returns `Cannot invoke method. Method invocation is supported only on core types in this language mode.` you have confirmed that not only is ISM-1622 is implemented, but that it is operating effectively (remember to take a screenshot!). This illustrates an important distinction: inspecting a configuration tells you how something is set up; testing its behaviour helps establish whether it works as intended.

The [IRAP Common Assessment Framework](https://www.cyber.gov.au/irap/irap-resources) uses this same control to illustrate different qualities of evidence.

Other examples of hands-on technical assessment include:

- Attempting to run a benign executable that application control should block.
- Checking whether Internet Explorer 11 is disabled or removed.
- Reviewing membership of the Domain Admins security group in Active Directory.

These assessment activities combine investigating configurations with simulation testing. Choose the approach that provides appropriate evidence for the control you are assessing.

During the course, you’ll need to apply these skills across a range of ISM controls in the lab. Practise collecting evidence as you go and recording what each check demonstrates. That will make it easier to justify your findings when you sit down to write the report.

### How you’re assessed
To pass IRAP 2.0, you need to successfully pass the following three assessment pieces: 

* Daily Reflections - At the end of the first four days of the course, attendees must submit a daily reflection to capture their learnings and insights on the topics covered that day. Higher marks are awarded for stronger observations and deeper insights.
* IRAP Exam - The exam is three hours long, requires a minimum 80% to pass and is a combination of multiple-choice and free text answers. The exam will test your knowledge of Australian Government security frameworks, the ISM, and your assessment skills. 
* IRAP Report and Controls Matrix - Attendees have up to 7 days after the course to submit their IRAP report and controls matrix. These assessment pieces are completed by assessing a lab environment. The controls matrix is a reduced controls matrix so its possible to complete the assessment, report writing, and controls matrix in the allotted time frame. 

## My exam experience
The IRAP exam is open-book, allowing you to use the internet as well as AI. I used both to help verify some of my answers as I wanted to minimise the risk of providing a wrong answwer and failing the exam. However, I may have attempted to verify a bit too much, as with 10 minutes left of the exam timer, I still had 8 questions to complete, 5 of them being short-answer questions.

<figure>
  <img
    src="/images/irap-2/stress.gif"
    alt="Frantically typing during the final minutes of the exam"
    style="display: block; margin: 0 auto; max-width: 100%; height: auto;"
  />
  <figcaption style="text-align: center; margin: 0.5rem 0 0; font-size: 0.9em; font-style: italic;">
    Me, from the exam proctors perspective, with 10 minutes remaining
  </figcaption>
</figure>

Thankfully, I was able to complete all questions with 3 minutes to spare. 

As with most exams, the mix of questions ranged from easy to hard, but overall the exam was fair with minimal gotcha questions. 

## IRAP Report and Controls Matrix
I completed the controls matrix before starting to write the report. I took this approach to avoid rewriting sections because of new or contradictory findings, and minimise switching between testing controls and report writing.

By the time I got to writing the report, I had a clear picture of which controls were effective, where the gaps were and what evidence supported each finding. This made writing the report quicker and allowed me to focus on explaining which findings mattered most and why.

## Severe deficiency in your IRAP Report? You shall not pass!
ASD’s public guidance sets two conditions for passing the report assessment. Your report needs enough evidence to show that you tested controls in the lab, and it must have no deficiencies rated _severe_ under the marking rubric. See the [IRAP Training Course and Assessment Guidance](https://www.cyber.gov.au/sites/default/files/2026-05/IRAP%20Training%20Course%20and%20Assessment%20Guidance.pdf#page=8) for further information.

![Not pass meme](/images/irap-2/not-pass.jpg)

The instructors emphasise avoiding severe deficiencies: a report containing one will not meet the minimum passing standard. These are clearly documented, and the instructors explain what to avoid. Most are straightforward, although some may require breaking old habits. For example, describing a system as “IRAP certified” is a severe deficiency. Many of these deficiencies involve assessors exceeding their remit or authority. An IRAP assessor’s role is to explain what was assessed, what the evidence demonstrated and where gaps remain.  Its not the IRAP assessor's role to accept risk or authorise a system for use. 

## Tips for success
These tips can help you succeed in the IRAP 2.0 course and carry through to your work as an assessor.

### Using AI 
AI was permitted during the course, and ASD’s published guidance explicitly permits large language models during the examination, while requiring participants to independently validate their outputs.

The value comes from combining AI with your existing knowledge and skills. It can help you explore technical questions, develop testing approaches, organise information and improve your writing. You still need to understand the controls, evaluate the evidence and stand behind your findings.

If you are unsure where to start, try asking:

> Improve the following prompt so it clearly describes the task, relevant context and desired output. Identify any missing information before answering.

You do not need AI to succeed, but I recommend learning how to use it productively. Check its answers against authoritative sources and observed evidence, and only provide information that you are authorised to share with the service.

### Know your references
As you would expect, the course tests your understanding of Australian Government security frameworks and the ISM. Preparation should include both the technical requirements and the policies governing how IRAP assessments are conducted.

My suggested reading list is:

- IRAP Common Assessment Framework
- IRAP Policy and Procedures
- IRAP Quality Assurance Framework
- IRAP Conflict of Interest Policy and Guidance
- IRAP Consumer Guide
- IRAP Course and Assessment Guidance
- Information Security Manual (ISM)
- Protective Security Policy Framework (PSPF)
- Strategies to Mitigate Cyber Security Incidents, including the Essential Eight.

The [IRAP resources page](https://www.cyber.gov.au/irap/irap-resources) and [course overview](https://www.cyber.gov.au/irap/who-are-asds-training-providers) are useful starting points for finding these publications.

### Understand the authorisation boundary
A critical part of the course was understanding the environment’s authorisation boundary and how it related to the assessment boundary. The authorisation boundary identifies the system components to be authorised for operation, while the assessment boundary defines what is being assessed. Understanding both is important when planning your assessment.

My advice is to work through the documentation and architecture diagrams and request clarification from the course instructors. You need to understand which systems are in scope for the authorising officer and document the authorisation boundary carefully.  Getting this right at the beginning helps prevent gaps in coverage and ensures your report is clear about what your findings apply to.

### Collect and organise evidence
Your findings need to be supported by evidence. In both the course and actual assessments, that evidence can accumulate quickly, so establish an organised approach from the beginning.

Use descriptive filenames and give each evidence item a unique reference that you can link to the controls matrix. For screenshots, I used this convention:

`SCR-[Number]-ISM-[Control Number]-[Description]`

Record enough context to understand what the evidence shows, including the system and relevant test. Where one item supports several controls, reference it against each relevant control rather than creating unnecessary copies.

The aim is to make it easy for you, and anyone reviewing your work, to trace a finding back to its supporting evidence.

### Practise hands-on testing
Some controls require direct technical testing to establish whether they are implemented effectively. Be comfortable inspecting configurations, running commands and interpreting the results across different technologies.

The course assumes existing hands-on technical experience; it cannot teach every skill you might need for an assessment. ASD makes this expectation clear in its [IRAP Training Course and Assessment Guidance](https://www.cyber.gov.au/sites/default/files/2026-05/IRAP%20Training%20Course%20and%20Assessment%20Guidance.pdf).

If your command-line skills are rusty, start with your own system. On Windows, commands such as `whoami`, `hostname` and `ipconfig` provide a simple introduction. Then move on to inspecting security settings, permissions, services and logs, and relating what you observe to specific ISM requirements.

For a multi-host Active Directory practice environment, consider [Game of Active Directory (GOAD), which supports deployment through Ludus](https://orange-cyberdefense.github.io/GOAD/providers/ludus/).

Your favourite AI can help explain unfamiliar commands and suggest testing approaches. Make sure you understand what a command does before running it and can interpret the output yourself.

<figure>
  <img
    src="/images/irap-2/Wizard_cat1.gif"
    alt="A cat wearing a wizard hat at a keyboard"
    loading="lazy"
    style="display: block; margin: 0 auto; max-width: 100%; height: auto;"
  />
    <figcaption style="text-align: center; margin: 0.5rem 0 0; font-size: 0.9em; font-style: italic;">
  Me, trying to summon evidence that a control is actually effective
  </figcaption>
</figure>

#### Use tools to work efficiently
Assessing controls does not mean collecting every piece of evidence manually or repeating the same test for each control. A configuration export or assessment script may provide evidence relevant to several controls that share an underlying technology.

Become familiar with tools that suit the systems you assess, including their coverage and limitations. Automated results can accelerate evidence collection, but you still need to determine whether they address the specific control requirement and support your conclusion.

### Don't shortcut the daily reflections
At the end of an intensive day, writing a reflection may be the last thing you feel like doing. I certainly understand the temptation to ask AI to produce it for you.

Instead, take notes throughout the day. Capture what you learned, what challenged your assumptions and your key takeaways. 

You can then use AI to help organise and polish those notes. The insights should remain yours, and the finished reflection should accurately represent your experience.

### Complete the controls matrix first
I recommend completing the controls matrix before finalising the assessment report. Recording your evidence, testing and findings in the matrix gives you a solid foundation for explaining the overall assessment outcome.

### Give the assessment report the attention it deserves
By the time I reached writing the report, I was tired and ready to be finished. It still needed one last push.

![one does not meme](/images/irap-2/one-does-not.jpg)

The report is a key deliverable through which others judge the quality of your assessment. Thorough testing can lose much of its value if the findings are unclear, unsupported or difficult to follow. Give the report the time it deserves: it is a key assessment output, and its quality reflects on your professional standing.

If your evidence is organised and your controls matrix is complete, writing the report should be considerably easier. AI can help improve clarity and structure, but review its suggestions carefully. Check that every conclusion remains consistent with the evidence and that the report accurately represents the work you performed.

## Summary
I hope this post has given you a clearer idea of what to expect from the IRAP 2.0 course and how to prepare. The course combines instruction with practical assessment activities and assumes you already understand Australian Government security frameworks, including the ISM, and can apply a range of assessment techniques. Arrive ready to draw on that experience, test controls directly and explain what the evidence demonstrates.

If you have questions about my experience, feel free to contact me at [james@jdsecurity.dev](mailto:james@jdsecurity.dev). I’m happy to share advice, but non-public course material and exam content are off limits, nice try though!

Good luck with the course and your journey as an IRAP assessor!
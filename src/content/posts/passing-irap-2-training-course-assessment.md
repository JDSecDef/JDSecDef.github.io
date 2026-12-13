---
author: James Duncan
pubDatetime: 2026-12-13T23:00:00+11:00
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

I first became an IRAP assessor in 2022. Four years later, I was back in training, this time through the [Australian Information Security Academy (AusISA)](https://ausinfosec.academy/), testing ISM controls in a simulated environment and documenting what the evidence showed. The updated IRAP 2.0 course marked a significant change from previous IRAP courses, with an increased focus on assessing controls using a variety of assessment techniques. I welcomed these changes. This isn’t a token course you complete just to become an IRAP assessor; it tests your assessment abilities and teaches you a few new things along the way. 

After submitting my report and controls matrix, I was pleased to hear I’d passed. I scored **94.3% on the exam**, **2.5 out of 3 for the controls matrix** and **13 out of 15 for the report**.

If you’re considering the course, either as a new candidate or as a returning assessor, here’s what I found different, what to expect and how I’d prepare if I were doing it again.

<figure>
  <img
    src="/images/irap-2/irap_pass.png"
    alt="IRAP assessment pass marks"
    style="display: block; margin: 0 auto; max-width: 100%; height: auto;"
  />
  <figcaption style="text-align: center; margin: 0.5rem 0 0; font-size: 0.9em; font-style: italic;">
    The news I had been waiting for
  </figcaption>
</figure>

<figure>
  <img
    src="/images/irap-2/irap_marks.png"
    alt="IRAP assessment pass marks"
    style="display: block; margin: 0 auto; max-width: 100%; height: auto;"
  />
  <figcaption style="text-align: center; margin: 0.5rem 0 0; font-size: 0.9em; font-style: italic;">
    The pass marks
  </figcaption>
</figure>

## What to expect
As with previous versions of the course, you’re expected to come in with experience assessing systems against Australian Government security frameworks, including the Information Security Manual (ISM). The biggest change I noticed in IRAP 2.0 was how much hands-on testing experience the course assumes. If most of your assessment experience has been reviewing documentation and conducting interviews, this part may catch you off guard. In my course, we spent roughly half our time learning how ASD expects assessments to be conducted and reported, and the other half putting that into practice in a virtual lab.

Alongside the lessons and lab work, there are three parts to the assessment. You write daily reflections on what you’ve learned, sit an exam, and use the evidence you’ve gathered in the lab to complete a mock IRAP report and controls matrix.

For me, the emphasis on hands-on testing is a much-needed improvement. Documentation and interviews are still the right approach for some controls. When a control is meant to enforce a rule on a system, being able to jump onto that system and see what actually happens can give you stronger evidence. It also gives system owners and authorising officers a clearer picture of what you checked and why you reached your finding.

So, what does that look like in practice? You might try to run a benign executable that application control should block, check whether PowerShell is running in Constrained Language Mode, or open Active Directory Users and Computers to see who’s in the Domain Admins group. If the executable is blocked, you know application control worked for that test. You still need to decide whether you’ve tested enough to draw a conclusion about the control as a whole.

To pass the course, you’ll need to test a range of ISM controls directly in the lab. If you’re preparing for the course, practise collecting evidence as you go and writing down what each check tells you. That’ll make it easier to justify your findings when you sit down to write the report.

### How you’re assessed
To pass IRAP 2.0, you need to successfully pass the following three assessment pieces: 

* Daily Reflections - At the end of the first four days of the course, attendees must submit a daily reflection using the provided template to capture their learnings and insights on the topics covered that day. The better documented the learnings are and the deeper the insights, the better the marks. 
* IRAP Exam - On the afternoon of the last day of the course, you will sit the exam. The exam is three hours long, requires a minimum 80% to pass and is a combination of multiple-choice and free text answers. The exam will test your knowledge of Australian Government security frameworks, the ISM, and your assessment skills. 
* IRAP Report and Controls Matrix - Attendees have up to 7 days after the course concludes to submit their mock IRAP report and controls matrix. These assessment pieces are completed by assessing a lab environment. The controls matrix is a reduced controls matrix (not every ISM control) so its possible to complete the assessment, report writing, and controls matrix in the allotted time frame. 

## My Exam Experience
I've sat many cyber security exams prior to this so my approach to these types of exams is well practised. The IRAP exam is open-book, meaning you can look up information on the internet, and I used this to verify some of my answers, after all, I didn't want to fail and lose my IRAP membership. However, I may have attempted to verify a bit too much, as with 10 minutes left of the exam timer, I still had 8 questions incomplete, 5 of them being short-answer questions.

<figure>
  <img
    src="/images/irap-2/stress.gif"
    alt="Frantically typing during the final minutes of the exam"
    style="display: block; margin: 0 auto; max-width: 100%; height: auto;"
  />
  <figcaption style="text-align: center; margin: 0.5rem 0 0; font-size: 0.9em; font-style: italic;">
    What the exam proctors saw with 10 minutes remaining.
  </figcaption>
</figure>

Thankfully, I was able to complete all questions with 3 minutes to spare. 

As with most exams, the mix of questions ranged from easy to hard, but overall the exam was fair with minimal gotcha questions. 

## IRAP Report and Controls Matrix
I completed the controls matrix before starting the report. I wanted to avoid rewriting sections because of new or contradictory findings, and minimise switching between testing controls and writing the report.

By the time I got to writing the report, I had a clear picture of which controls were working, where the gaps were and what evidence supported each finding. That made the report quicker to write. I could focus on explaining which findings mattered most and why.

## Severe Deficiency in your IRAP Report? Insta Fail 
ASD’s public guidance sets two conditions for passing the report assessment. Your report needs enough evidence to show that you tested controls in the lab, and it must have no deficiencies rated _severe_ under the marking rubric. See the [IRAP Training Course and Assessment Guidance](https://www.cyber.gov.au/sites/default/files/2026-05/IRAP%20Training%20Course%20and%20Assessment%20Guidance.pdf#page=8) for further information.

![Not pass meme](/images/irap-2/not-pass.jpg)

The instructors emphasise avoiding severe deficiencies: a report containing one will not meet the minimum passing standard. These are clearly documented, and the instructors explain what to avoid. Most are straightforward, although some may require breaking old habits. For example, describing a system as “IRAP certified” is a severe deficiency. Many of these deficiencies involve assessors exceeding their remit or authority. An IRAP assessor’s role is to explain what was assessed, what the evidence demonstrated and where gaps remain.  Its not the IRAP assessor's role to accept risk or authorise a system for use. 

## Tips for Success
These tips can help you succeed in the IRAP 2.0 course and carry through to your work as an assessor.

### Using AI 
AI was permitted during the course, and ASD’s published guidance explicitly permits large language models during the examination, while requiring participants to independently validate their outputs. Used effectively, AI can also be a valuable tool during actual assessments.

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

The [IRAP resources page](https://www.cyber.gov.au/irap/irap-resources) and [course overview](https://www.cyber.gov.au/irap/who-are-asds-training-providers) are useful starting points for finding these publications. [cyber.gov.au](https://www.cyber.gov.au/irap/irap-resources)

### Understand the authorisation boundary
A critical part of the course was understanding the environment’s authorisation boundary and how it related to the assessment boundary. The authorisation boundary identifies the system components to be authorised for operation, while the assessment boundary defines what is being assessed. Understanding both is important when planning your assessment.

My advice is to work through the documentation and architecture diagrams and request clarification from the course instructors. You need to understand which systems are in scope for the authorising officer and document the authorisation boundary carefully.  Getting this right at the beginning helps prevent gaps in coverage and ensures your report is clear about what your findings apply to.

### Collect and Organise Evidence
Your findings need to be supported by evidence. In both the course and actual assessments, that evidence can accumulate quickly, so establish an organised approach from the beginning.

Use descriptive filenames and give each evidence item a unique reference that you can link to the controls matrix. For screenshots, I used this convention:

`SCR-[Number]-ISM-[Control Number]-[Description]`

Record enough context to understand what the evidence shows, including the system and relevant test. Where one item supports several controls, reference it against each relevant control rather than creating unnecessary copies.

The aim is to make it easy for you, and anyone reviewing your work, to trace a finding back to its supporting evidence.

### Practise Hands-On Testing
Some controls require direct technical testing to establish whether they are implemented effectively. Be comfortable inspecting configurations, running commands and interpreting the results across different technologies.

The course assumes existing technical experience; it cannot teach every skill you might need for an assessment. ASD’s course guidance makes this expectation clear. [cyber.gov.au](https://www.cyber.gov.au/sites/default/files/2026-05/IRAP%20Training%20Course%20and%20Assessment%20Guidance.pdf)

If your command-line skills are rusty, start with your own system. On Windows, commands such as `whoami`, `hostname` and `ipconfig` provide a simple introduction. Then move on to inspecting security settings, permissions, services and logs, and relating what you observe to specific ISM requirements.

For a multi-host Active Directory practice environment, consider [Game of Active Directory (GOAD), which supports deployment through Ludus](https://orange-cyberdefense.github.io/GOAD/providers/ludus/). [Game Of Active Directory](https://orange-cyberdefense.github.io/GOAD/providers/ludus/)

Your favourite AI can help explain unfamiliar commands and suggest testing approaches. Make sure you understand what a command does before running it and can interpret the output yourself.

<figure>
  <img
    src="/images/irap-2/Wizard_cat.gif"
    alt="A cat wearing a wizard hat at a keyboard"
    loading="lazy"
    style="display: block; margin: 0 auto; max-width: 100%; height: auto;"
  />
  <figcaption style="text-align: center; font-size: 0.9em; font-style: italic;">
    Trying to summon evidence the control actually works
  </figcaption>
</figure>

#### Use Tools to Work Efficiently
Assessing controls does not mean collecting every piece of evidence manually or repeating the same test for each control. A configuration export or assessment script may provide evidence relevant to several controls that share an underlying technology.

Become familiar with tools that suit the systems you assess, including their coverage and limitations. Automated results can accelerate evidence collection, but you still need to determine whether they address the specific control requirement and support your conclusion.

### Don't Shortcut the Daily Reflections
At the end of an intensive day, writing a reflection may be the last thing you feel like doing. I certainly understand the temptation to ask AI to produce it for you.

Instead, take notes throughout the day. Capture what you learned, what challenged your assumptions and your key takeaways. 

You can then use AI to help organise and polish those notes. The insights should remain yours, and the finished reflection should accurately represent your experience.

### Complete the Controls Matrix First
I recommend completing the controls matrix before finalising the assessment report. Recording your evidence, testing and findings in the matrix gives you a solid foundation for explaining the overall assessment outcome.

### Give the Assessment Report the Attention It Deserves
By the time I reached the report, I was tired and ready to be finished. It still needed one last push.

![one does not meme](/images/irap-2/one-does-not.jpg)

The report is a key deliverable through which others judge the quality of your assessment. Thorough testing can lose much of its value if the findings are unclear, unsupported or difficult to follow. Give the report the time it deserves: it is a key assessment output, and its quality reflects on your professional standing.

If your evidence is organised and your controls matrix is complete, writing the report should be considerably easier. AI can help improve clarity and structure, but review its suggestions carefully. Check that every conclusion remains consistent with the evidence and that the report accurately represents the work you performed.

## Summary
I hope this post has given you a clearer idea of what to expect from the IRAP 2.0 course and how to prepare. The course combines instruction with practical assessment activities and assumes you already understand Australian Government security frameworks, including the ISM, and can apply a range of assessment techniques. Arrive ready to draw on that experience, test controls directly and explain what the evidence demonstrates.

If you have questions about my experience, feel free to contact me at [james@jdsecurity.dev](mailto:james@jdsecurity.dev). I’m happy to share advice, but non-public course material and exam content are off limits—nice try, though!

Good luck with the course and your journey as an IRAP assessor!
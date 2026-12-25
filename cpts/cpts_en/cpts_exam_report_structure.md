# CPTS Report Prep

**Structure, evidence, and the habits that get a report through review.**

This is a working guide to the HTB Certified Penetration Testing Specialist (CPTS) exam report. It is built from a retake report that cleared review, plus the two feedback letters that came with the exam.

> The short version: the flags prove you can get in. The report proves you can do the job. You need both.

## How to use this

- Read the structure before the exam so you know what evidence to collect while you work.
- During the exam, write each finding page while the terminal is still on your screen.
- Before you submit, run the checklist at the end.
- The Azerbaijani version is here: [cpts_exam_report_structure_az.md](../cpts_az/cpts_exam_report_structure_az.md).

The report itself is written in English. A client should be able to act on your work without calling you every five minutes.

If you leave the report until after the lab is closed, you'll have to rebuild it from screenshots and memory. The small details get lost right there, and those are the details that make the report believable.

## What a report that passes review should look like

- Numbered figures, each with a descriptive caption
- Commands in Markdown code blocks, with the prompt and the output
- Findings sorted by CVSS score inside each severity band
- Third person, past tense, no "I" or "we"
- One finding per page, each with its own table
- Non-compromised hosts documented in the appendix
- An appendix that covers the severity scale, discovery, hosts, users, cleanup, flags, methodology, timeline, tools, attack chain, ATT&CK, and CVE mapping

The point is not length. It is that nothing important was left out and nothing important was hard to find.

## The structure

| # | Section | What the reader needs from it |
|---|---|---|
| 1 | Statement of Confidentiality | Can I share this safely? |
| 2 | Engagement Contacts | Who asked for this, and who ran it? |
| 3 | Executive Summary | What happened, how bad is it, and what do we do first? |
| 4 | Network Penetration Test Assessment Summary | How many issues, at what severity, and where? |
| 5 | Internal Network Compromise Walkthrough | Can I reproduce the path from start to finish? |
| 6 | Remediation Summary | In what order do we fix this? |
| 7 | Technical Findings Details | What is the root cause, the proof, and the fix? |
| A | Appendix | Coverage, cleanup, mapping, and the rest of the audit trail. |

### Why the report is ordered this way

Different readers open the report with different questions, and the order lets each of them find the answer without reading the whole thing. A board member wants the short version: what was reached, what it means for the company, and what needs attention first. That is section 3. A manager or system owner is usually looking for the list of issues and the order of the fixes, which is why sections 4 and 6 get read next. The people who will reproduce a finding or patch it need the step-by-step path and the technical detail, so they spend their time in sections 5 and 7. The appendix is for the auditor, or for anyone who wants to see what was tested, what changed, and what was left alone. If the board summary is buried behind three pages of terminal output, the board stops reading. If the evidence is scattered across unrelated sections, the engineers have to hunt for it. The table of contents and the section order keep each reader on a path that makes sense for them.

### Keep the walkthrough and the findings separate

One shortcut that looks attractive is to write the attack path once and then copy it into every finding, or to turn section 5 into a list of findings. That saves time, but it makes the report harder to use. Section 5 is the story of the engagement: it starts with the first scan and ends with the last objective, in the order things happened. It explains why the tester chose each next step, what went wrong, and how the path changed. Section 7 is the reference page for one weakness. It gives the root cause, the evidence, the impact, and the fix. A reader who wants to understand the whole chain can read section 5. A reader who wants to check one issue, or compare it with another, can go straight to section 7. When the two are mixed, the reader has to rebuild the path from the finding pages, and the client cannot compare two issues side by side. A short cross-reference is useful: the finding page can point to the step in section 5 that shows the full interaction. A second copy of the whole chain is not. Each section should still make sense on its own.

## Section by section

### 1. Statement of Confidentiality

Use the official template text. Do not rewrite legal language. One page is fine. Keep the classification marking, such as CONFIDENTIAL, in the header or footer where the template puts it.

### 2. Engagement Contacts

List the client contacts and the assessor contact with names, titles, and emails. Use the names provided in the lab. If a role is not in the scenario, do not invent one. The point is simple: the client should know who commissioned the work and who did it.

### 3. Executive Summary

Three subsections: Approach, Scope, and Assessment Overview and Recommendations.

**Approach.** State the dates, the starting point, the type of test (for example, gray box), what access the tester had, and any rules of engagement. Keep it to a short paragraph or two. This tells the reader how the test was set up, not how it was run.

**Scope.** Use a table. List the IPs, ranges, domains, and any domain discovered during the engagement. Add a sentence for anything that was reachable but out of scope. This is the first place a reviewer checks for honesty about coverage.

**Assessment Overview and Recommendations.** This is the section that gets skimmed by people who will never read the rest. Write it for them.

A good structure:

1. What the tester reached and what it means. For example, "By the end of the engagement, the internal domain was under the tester's control." Then the business translation: every user account, every workstation, the file shares, the backups.
2. The two or three weaknesses that carried most of the risk. Describe them in business terms. "The monitoring platform shipped with a default password that had never been changed." "The prototype application accepted uploaded files and executed them as code." No tool names, no payloads, no CVSS scores.
3. What did not fall, and why that still matters. Do not hide the hosts that held. Say what was reached, what was not, and what the client should treat as unverified.
4. What to do first. Point to section 6 and name the first move.

Keep the language concrete and client-specific. "The public website lets an unauthenticated visitor reach the systems that hold employee credentials" is better than "The assessment revealed significant security concerns." The second sentence could have been written before the test started.

Do not use:

- Tool names or command names
- CVE IDs, CVSS scores, payloads, or exploit steps
- Generic openers like "In today's threat landscape"
- Words that sound important and say nothing: robust, comprehensive, holistic, seamless, leveraging, and so on

The reference report's section 3.3 never names a single tool. That is the right level.

### 4. Network Penetration Test Assessment Summary

**Summary of Findings.** Start with a short paragraph that gives the totals. Then the severity chart. Then the table.

The table columns:

| # | Severity Level | Finding Name | Page |
|---|---|---|---|

Rules:

- Sort Critical first, then High, Medium, Low, and Info. Inside a band, put the highest CVSS score first.
- The severity label must match the score and the range in the appendix. In the reference report, 9.0 to 10.0 is Critical, 7.0 to 8.9 is High, 4.0 to 6.9 is Medium, 0.1 to 3.9 is Low, and 0.0 is Info. Check the current template in case the ranges or the CVSS version changed.
- Use the same finding name here as in section 7. The name should name the component and the defect. "The installer page is open to the internet" is a finding. "Installer issue" is a category.
- Every row in this table needs a detail page. If it does not, the report is wrong.
- The count in the text, the count in the chart, and the count in the table must agree.
- No duplicates. If two hosts share the same root cause, make it one finding with two affected components. Do not pad the count.
- Page numbers are the last thing you update after formatting.

The reference table is sorted by severity and by CVSS score. The severity labels line up with the scores. If a 9.6 is labeled High, that is the kind of error a reviewer catches in ten seconds.

### 5. Internal Network Compromise Walkthrough

This is where the report proves your work. It is the full path, in order, with the commands and the outputs that prove it happened.

**What each step needs:**

1. A heading that says what the step does, for example, "Monitoring Console Default Credentials".
2. The objective in one or two sentences.
3. The command, copied from the terminal, with the prompt.
4. The output. If it is long, trim it with a marker and say what was removed. Do not retype it.
5. One or two sentences explaining what the output means and why the tester took the next step.
6. A link to the matching finding page.
7. The result: what access was gained, what flag was recovered, or what did not work.

**Full command blocks.** The reviewer specifically wants the complete terminal interaction. That means the prompt with user and host context, the exact command, and the system response. For example:

```
┌──(root㉿kali)-[~]
└─# nmap -Pn -p- --min-rate 2000 -T4 -sV 10.10.10.10 -oN nmap_all.txt
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-11 06:26 -0500
...
Nmap done: 1 IP address (1 host up) scanned in 88.02 seconds
```

The exact prompt style does not matter as long as it shows who ran the command and where. What matters is that a reader can copy the command and compare the output to what they get.

**Explain what happened.** Do not dump a terminal log and call it a walkthrough. After each block, explain the decision. "The scan returned ten ports. The SMTP banner named the host. The zone transfer answered from any source, so enumeration moved to DNS." That is the difference between a log and a report.

**Failed attempts.** Include the attempt that failed when it shaped the path. The reference report has a case where the build did not expose the command editor, so the tester used the Metasploit module instead. That is a real detail. It makes the chain believable and shows judgment. A report where every step worked on the first try reads like a script, not an engagement.

**Screenshots.** Use them when the UI is the evidence: an installer page, a console role, an RDP session with the flag open. Crop them tightly, keep them high resolution, number them, and write a caption that says what the action was and what the screen proves. If the evidence is terminal text, use a code block instead. Screenshots are not searchable, they are not copyable, and they make the PDF huge.

**Alternative tools.** Add a single line when another tool would produce the same result, for example, "Impacket's GetUserSPNs produces the same ticket as Rubeus." Do not turn the report into a tool catalog. The point is to help a client who uses other tools.

**Captions.** A weak caption is "Figure 4 - Admin console." A useful caption is "Figure 4 - The user list returned by the REST API after authenticating with the default administrator credential. The response includes the built-in administrator and the service account." The second one tells a technical reader what was run and what to look for.

### 6. Remediation Summary

This is the fix plan. Do not just repeat section 7. Group the fixes by when they should happen:

- **Short Term:** days to weeks. Low effort, high risk reduction. Default credentials, exposed consoles, dangerous sudo rules, unnecessary software, open installers, exposed keys.
- **Medium Term:** weeks to months. Identity and delegation, service account design, secrets management, patching, network exposure, code fixes.
- **Long Term:** ongoing. Monitoring, training, segmentation, change control, assessment cadence.

Each bullet should name the finding it closes. For example:

- Remove the default monitoring credential and set a unique 20-character password on every console account (the monitoring console accepts the default credential).
- Remove the sudo rule that lets the service account run the backup tool as root, and replace it with a root-owned wrapper that validates its arguments (a sudo rule gives the service account root).
- Replace the string concatenation in the password reset handler with parameterized queries and add rate limiting (SQL injection in the self-service password reset form).

The fix has to be specific. "Apply least privilege" is a principle, not a remediation. "Remove the service account from the privileged group and remove the FullControl delegation over the group that holds replication rights" is a remediation. "Use parameterized queries in the password reset handler" is a remediation. "Rotate every credential recovered during the assessment" is a remediation.

Order by risk reduction and effort, not by finding number. The client wants to close the path from the internet to domain admin first. The long-term items can wait for the next budget cycle.

### 7. Technical Findings Details

One finding per page. Start on a fresh page. Use the same finding name and severity as the summary table.

Every finding gets its own table:

- **CWE:** the weakness class.
- **CVSS 3.1:** the score and the vector string. Use the CVSS version the current exam template specifies.
- **Root Cause:** the actual code, config, or permission mistake. Not what the scanner called it.
- **Impact:** what an attacker gets, and what the client loses.
- **Affected Component:** host, path, version, account, endpoint.
- **Remediation:** the specific fix, including file paths, config keys, commands, and any credential rotation.
- **References:** the CWE page, the CVE entry, or the vendor advisory.

Then:

- **Finding Evidence:** a short write-up. What was observed, why it matters, and what the consequence is.
- **Evidence:** the exact command or payload and the system response, in a code block or a captioned screenshot.
- **Reproduction:** the steps, or a link to the matching step in the walkthrough. The fail feedback says a link is acceptable, so use one if section 5 already has the full sequence. Do not duplicate a 20-step chain in both places unless the finding needs it.

Make the evidence specific to the finding. A finding about default credentials should show the login response and the role list, not a screenshot of the dashboard. A finding about a Groovy console should show the command and the identity that returned it. A finding about a sudo rule should show the rule and the shell that came after it.

Do not include the same vulnerability twice because it appeared on two hosts. Make it one finding with multiple affected components, or make the second one a clearly different issue. Duplicate findings are one of the fastest ways to get a report sent back.

The reference report's finding pages each start on a new page. The table is compact. The evidence block is the main part.

### A. Appendix

The appendix is where the report proves coverage. Keep these sections if the template includes them:

- **A.1 Finding Severities:** the rating scale and the CVSS ranges you used.
- **A.2 Host and Service Discovery:** every in-scope host, its ports, its services, and a note. This is the answer to "did you actually look at everything?"
- **A.3 Subdomain Discovery:** each hostname, what it is, and how it was found.
- **A.4 Exploited Hosts:** host, scope, method, notes. Include the hosts that did not fall. Say what was enumerated and why access was not achieved.
- **A.5 Compromised Users:** username, type, credential or hash, source. In the exam report, include what proves the finding.
- **A.6 Changes and Host Cleanup:** every change made during the test and what needs to be removed or restored. This is a professional obligation, not an optional extra.
- **A.7 Flags Discovered:** the objectives completed and the evidence.
- **A.8 Methodology:** the phases you followed, for example PTES and MITRE ATT&CK.
- **A.9 Engagement Timeline:** date, activity, result. This helps the client reconstruct the test.
- **A.10 Tools Used:** grouped by job, not a raw list.
- **A.11 Attack Chain Diagram:** a clean visual or ASCII diagram from entry to end state.
- **A.12 MITRE ATT&CK Mapping:** technique, ID, and where it was used.
- **A.13 CVE and Known Vulnerability Mapping:** CVE, component, relevance, status, reference. If a finding has no CVE, map it to CWE and CVSS.

The appendix must agree with the body. If the timeline says every objective was completed and the flags section shows fewer, someone is going to ask why.

## Evidence: code blocks first

The fail feedback is blunt about this: Markdown code blocks are searchable, copyable, and lighter than screenshots. Use them by default. A screenshot is for something the terminal cannot show.

A complete block looks like this:

```
┌──(root㉿kali)-[~]
└─# curl -s -u admin:admin http://monitoring.example.local/api/users
[{"username":"admin","role":"administrator"}]
```

Rules for blocks:

- Copy the prompt, the command, and the response. Do not paraphrase the output.
- If you trim, mark it. A line like `[output trimmed: 14 matching users]` is better than silently deleting half the response.
- Keep the prompt style consistent within the report. The exact glyphs do not matter; the user and host context does.
- Pretty-print JSON when the response is unreadable. Say that it was formatted.
- Do not paste a 400-line dump when the 6 lines that matter are the proof. Show the 6 lines and say where the full log is.

Rules for screenshots:

- Crop to the evidence. A full desktop with a tiny terminal in the corner is not evidence.
- Keep it legible at 100% zoom.
- Number it and caption it.
- Reference it from the text, for example, "Figure 9 shows...".
- Do not use a screenshot of terminal text when a code block would do.

Captions should answer two questions: what was run, and what does the output show? That is the pass feedback, and it is good advice for code blocks too. Put a sentence above the block that says what the command does, and a sentence below it that says what the result means.

## Writing voice

The report is a professional document. Use third person and past tense:

- "The tester enumerated the target environment."
- "The assessment identified a default credential."
- "The service account held GenericAll over the group."
- "The tester did not obtain local administrator access on DEV01."

Not:

- "I enumerated..."
- "We found..."
- "Our scan showed..."
- "You can exploit this by..."

A few habits that keep the writing human:

- Write from your own notes, command history, and screenshots. The report should be a clean version of what you actually did.
- Write the finding page while the output is still in front of you. The details are freshest then.
- Keep the weird details. The exact error, the version that did not match, the tool that failed and what you used instead. Those are the things a machine-written report does not have.
- Vary your sentences. Some are short. Some are longer because the chain needs explaining. Uniform paragraph length is one of the clearest signs that something was generated.
- Let the evidence carry the tone. You do not need to sell the finding. The output is the argument.

### What makes a report read as AI-generated

The fail letter said the submission showed "strong indicators of AI-generated content." The exact sentences are not in front of us, so there is no point guessing. But these are the patterns reviewers tend to notice:

- Every finding has the same rhythm: a definition, a consequence, a recommendation, all in the same order and the same length.
- Filler transitions: "It is important to note," "Furthermore," "Moreover," "Additionally," "In conclusion."
- Buzzwords that sound professional but carry no information: delve, leverage, robust, comprehensive, seamless, meticulous, pivotal, landscape, realm, testament.
- Generic remediation that could apply to any company on earth.
- Claims with nothing behind them: a version number that does not appear in any output, a CVSS vector that does not match the finding, a timestamp that does not line up with the timeline.
- Too clean. No retries, no failed attempts, no changes in plan.
- Sentences that all start the same way. "The tester discovered... The tester then... The tester used..."
- Markdown that looks machine-formatted: identical bullet lengths, bolded labels on every line, nested lists where a paragraph would be clearer.

What to do instead:

- Build the report from raw notes. If you cannot point to the command or screenshot for a sentence, cut the sentence or go get the evidence.
- Write in your own voice, even if it is a little uneven. "The build did not expose the command editor, so the tester used the Metasploit module." That is a person talking.
- Do not ask an AI to write the text. The exam rules prohibit AI-generated content, and the safest policy is to write it yourself. If you use a tool to check structure or grammar, do not paste its text into the report. Use it to ask questions, not to write the report.
- Read the report out loud. Anything you would not say to a colleague gets rewritten.

### Words and habits to cut

Search for these before you submit:

- "It is important to note", "It is worth noting", "It should be noted"
- "Furthermore", "Moreover", "Additionally", "In conclusion", "In summary"
- "delve", "leverage" (as a verb), "robust", "comprehensive", "seamless", "meticulous", "pivotal", "landscape", "realm", "testament", "underscore", "showcase"
- "This highlights the importance of..."
- "As an AI"
- First-person pronouns: I, we, our, us, my
- Long dashes. Use commas, parentheses, or a short hyphen.

Not every use of "leverage" is wrong. But if it shows up ten times, that is a clue.

## Formatting and final polish

- Pick American English and stay there. "Gray," not "grey." "Organization," not "organisation." One date format.
- Use product names and versions exactly as they appear in the evidence. For example, write `Apache HTTP Server` and `OpenSSH`, not `apache` and `openssh`.
- Check every number: finding count, severity counts, page numbers, figure numbers, CVSS scores.
- Update the table of contents and the page numbers after the final render.
- Check that every finding in the summary table has a detail page, and every detail page is in the table.
- Check that every finding starts on a new page and has its own table.
- Check that no findings duplicate each other.
- Check that every remediation is specific to the host, application, or environment.
- Check that every credential used in an exploit is included in the rotation list.
- Check that the hosts that were not compromised are documented, with what was tested.
- Spell-check and grammar-check. Read it out loud. Fix the things a checker will not catch, like a hostname that changes spelling halfway through.
- Remove leftover notes, comments, "TODO", "insert screenshot", empty table cells, and template placeholders. A final report should not contain the word "placeholder" unless the actual finding is about one.
- Confirm the file size is reasonable. Compress images. Prefer code blocks.

## Report skeleton

Copy this, replace the placeholders, and delete whatever the current template does not use. The skeleton is intentionally plain. Use the official template for the cover, headers, footers, and legal text.

````markdown
# HTB Certified Penetration Testing Specialist (CPTS) Exam Report

**Report of Findings**
**Candidate:** <Full Name>
**Client:** <Client Name>
**Date:** <Month DD, YYYY>
**Version:** <X.Y>

CONFIDENTIAL

## Table of Contents
1. Statement of Confidentiality
2. Engagement Contacts
3. Executive Summary
   3.1 Approach
   3.2 Scope
   3.3 Assessment Overview and Recommendations
4. Network Penetration Test Assessment Summary
   4.1 Summary of Findings
5. Internal Network Compromise Walkthrough
   5.1 Detailed Walkthrough
6. Remediation Summary
   6.1 Short Term
   6.2 Medium Term
   6.3 Long Term
7. Technical Findings Details
A. Appendix

## 1. Statement of Confidentiality
<Official text>

## 2. Engagement Contacts
| Contact | Title | Email |
|---|---|---|
| <Client contact> | <Title> | <Email> |

| Assessor Name | Title | Assessor Contact Email |
|---|---|---|
| <Name> | <Title> | <Email> |

## 3. Executive Summary
<One paragraph: what was tested, when, and what the test was meant to show.>

### 3.1 Approach
<Dates, starting point, test type, access, constraints.>

### 3.2 Scope
| Host/URL/IP Address | Description |
|---|---|
| <Target> | <Description> |

### 3.3 Assessment Overview and Recommendations
<What the tester reached. The business consequence. The two or three biggest risks, in plain language. What did not fall. What to do first. No tool names, no payloads, no CVSS.>

## 4. Network Penetration Test Assessment Summary
<Short intro and limitations.>

### 4.1 Summary of Findings
<Counts. Severity chart.>

| # | Severity Level | Finding Name | Page |
|---|---|---|---|
| 1 | <Score> (<Severity>) | <Specific finding name> | <Page> |

## 5. Internal Network Compromise Walkthrough
<One paragraph on what the walkthrough covers.>

### 5.1 Detailed Walkthrough

#### <Step name>
<Objective.>

```
<prompt>
<command>
<output>
```

<What the output means. What was done next. Link to the finding.>

#### <Next step>
...

## 6. Remediation Summary
<Short intro. Order of work.>

### 6.1 Short Term
- <Specific fix> (<Finding name>).

### 6.2 Medium Term
- <Specific fix> (<Finding name>).

### 6.3 Long Term
- <Specific fix> (<Finding name>).

## 7. Technical Findings Details
### 1. <Finding name> - <Severity>
| Field | Value |
|---|---|
| CWE | CWE-<ID> - <Name> |
| CVSS 3.1 | <Score> / <Vector> |
| Root Cause | <The code, config, or permission mistake> |
| Impact | <Access gained and business impact> |
| Affected Component | <Host, path, version, account, endpoint> |
| Remediation | <Specific fix and credential rotation> |
| References | <CWE/CVE/vendor link> |

#### Finding Evidence
<Short explanation: what was observed and why it matters.>

#### Evidence
```
<prompt>
<command>
<output>
```

#### Reproduction
<Steps, or a link to the matching step in section 5.>

### 2. <Finding name> - <Severity>
...

## A. Appendix
### A.1 Finding Severities
### A.2 Host and Service Discovery
### A.3 Subdomain Discovery
### A.4 Exploited Hosts
### A.5 Compromised Users
### A.6 Changes/Host Cleanup
### A.7 Flags Discovered
### A.8 Methodology
### A.9 Engagement Timeline
### A.10 Tools Used
### A.11 Attack Chain Diagram
### A.12 MITRE ATT&CK Mapping
### A.13 CVE and Known Vulnerability Mapping
````

## Submission checklist

- [ ] Every required flag is captured and verified.
- [ ] The scope matches the exam target list.
- [ ] The executive summary is high-level and free of tool names and exploit details.
- [ ] The finding counts match in the text, the chart, and the table.
- [ ] Findings are sorted by severity, then by CVSS score.
- [ ] Every severity label matches its CVSS score and CWE.
- [ ] Every finding name in the summary table matches the detail page.
- [ ] Every finding starts on a new page and has its own table.
- [ ] No duplicate findings.
- [ ] Every finding has commands or a payload, a response, and an explanation.
- [ ] Commands include the prompt, the command, and the output.
- [ ] Screenshots are cropped, legible, numbered, and captioned.
- [ ] Each finding links to its evidence in the walkthrough, or includes a reproduction.
- [ ] Remediation is specific to the host, application, or environment.
- [ ] Credentials used during the test are on the rotation list.
- [ ] Non-compromised hosts are documented with what was tested.
- [ ] Cleanup steps are listed in the appendix.
- [ ] The table of contents and page numbers are current.
- [ ] No "I", "we", "our", "us", or "my" outside quoted evidence.
- [ ] No long dashes.
- [ ] No AI-generated text. The report is in your own words.
- [ ] No placeholders, draft notes, or comments.
- [ ] The appendix maps every finding to CWE, CVSS, CVE, or ATT&CK.
- [ ] The file is a reasonable size and opens cleanly.
- [ ] Everything you plan to publish is redacted.

## Feedback map

This table ties each piece of feedback back to the section where it gets handled.

| Source | Feedback | What it means | Where it shows up |
|---|---|---|---|
| Fail | Report showed strong indicators of AI-generated content | Write the whole report yourself, in your own voice, from your own notes | Entire report |
| Fail | Executive summary should be high-level, business risk, no jargon or tool names | The board can read it without a translator | 3.3 |
| Fail | Sort findings highest to lowest severity and align the rating with CVE/CVSS | The table must match the detail pages and the scale | 4.1, 7 |
| Fail | Give every finding a clear, specific name | Component plus defect, not a generic category | 4.1, 7 |
| Fail | Every summarized finding must appear in Technical Findings Details | One-to-one mapping, no orphans | 4.1, 7 |
| Fail | Walkthrough must show the full path step by step with commands and outputs | A reader can reproduce the chain | 5 |
| Fail | Explain what was done | Output is not a walkthrough without the reasoning | 5 |
| Fail | Evidence needs the exact command or payload and the response | Raw terminal output, not a retelling | 5, 7 |
| Fail | One unique vulnerability per page with its own table | No crowded pages, no shared tables | 7 |
| Fail | Remove duplicate findings | One root cause, one finding, multiple affected components if needed | 4.1, 7 |
| Fail | Link evidence to the walkthrough step | Either a reproduction block or a cross-reference | 7 |
| Fail | Remediation must be actionable and host-specific | Paths, config keys, commands, account names, rotation | 6, 7 |
| Fail | Prefer code blocks over screenshots | Searchable, copyable, smaller file | 5, 7 |
| Fail | Include the complete terminal interaction in code blocks | Prompt, command, response | 5, 7 |
| Fail | Screenshots must be high-resolution, cropped, and legible | Crop to the evidence | 5, 7 |
| Fail | No draft notes or template placeholders; spelling and grammar check | Read it like a client | Whole report |
| Fail | Formal, third-person perspective | "The tester" and "The assessment," not "I" or "we" | Whole report |
| Pass | Add descriptive captions for commands and outputs | Caption says what was run and what the output proves | Figures, code blocks |
| Pass | Show alternative tools or methods where useful | One line, not a catalog | 5, 7 |
| Pass | Document hosts where no issues were found | Coverage is part of the report | A.2, A.4 |

## One last thing

The report is the part of the exam where you show you can be trusted with a client. The flags show you can get in. The report shows you can tell someone what happened, prove it, and tell them how to fix it. That is the job. The structure above is just the easiest way to do it right.

Write it like you would explain it to a teammate, then clean it up.

## Using SysReptor for the CPTS report

SysReptor is a reporting platform, not a scanner. You write the report in Markdown, the report design controls the layout, and SysReptor renders the final PDF. It also manages projects, report sections, findings, and finding templates. For the exam there are two useful options: the free SysReptor Labs cloud, or a self-hosted Community instance. The paid Cloud edition is built for commercial work and is not needed for the CPTS exam.

### What the HTB design already gives you

HTB provides a CPTS report design for SysReptor. The design contains the structure from this guide: the cover, the table of contents, the sections, the finding layout, the summary table, and the appendix. It handles the page headers, footers, page breaks, and the table of contents. You do not need to rebuild that. You fill in the content and keep the finding fields consistent.

The finding fields are the same ones that show up in the detail page and in the summary. That includes the finding title, severity, CVSS score, CWE, root cause, impact, affected component, remediation, and references. Use the same title in the finding and in the narrative.

### Option 1: SysReptor Labs for the exam (free, no setup)

This is the shortest route.

1. Sign up from the HTB page: [htb.sysreptor.com/htb/signup/](https://htb.sysreptor.com/htb/signup/).
2. Log in at [labs.sysre.pt](https://labs.sysre.pt). Signup and login are separate.
3. Create a project and select the HTB CPTS report design.
4. Write the sections and findings, then render the PDF from the project's publish page.

Things to know:

- It is free for certification exam reports and includes Pro features.
- The account and its data are deleted after three months without login. Download the PDF and export the project if you want to keep a copy.
- The HTB CPTS design is already there. You do not install anything.

### Option 2: self-hosted Community

Use this if you want the data on your own server or you already have a lab. The supported platform is Ubuntu with 8 GB RAM. Install Docker first, then run the SysReptor installer:

```shell
sudo apt update
sudo apt install -y sed curl openssl uuid-runtime coreutils
curl -fsSL https://get.docker.com | sudo bash
sudo usermod -aG docker $USER
newgrp docker
bash <(curl -s https://docs.sysreptor.com/install.sh)
```

The script creates a `sysreptor` directory and starts the containers. Access the app at `http://127.0.0.1:8000`. Then import the HTB designs and demo projects:

```shell
cd sysreptor/deploy
curl -s "https://docs.sysreptor.com/assets/htb-designs.tar.gz" | docker compose exec --no-TTY app python3 manage.py importdemodata --type=design
curl -s "https://docs.sysreptor.com/assets/htb-demo-projects.tar.gz" | docker compose exec --no-TTY app python3 manage.py importdemodata --type=project
```

The Community edition is free. Some multi-user and role features need a Professional license. If the instance is reachable from the network, put it behind HTTPS and do not expose it directly. The official installation page covers the manual setup, the initial superuser, and the web server configuration.

> **Note:** If you want your notes and reports to stay around, install SysReptor locally. The self-hosted instance keeps everything on your own machine. SysReptor Labs is convenient for the exam, but accounts and data there are deleted after three months without login. For long-term notes, the local install is the better choice.

### How to use it during the exam

1. Before the exam, make one test project. Add a finding, a Markdown code block, and a screenshot. Render it and check the output.
2. During the exam, add each finding while the command output is still on screen. Use Markdown code blocks for terminal text. Upload screenshots only when the screen itself is the evidence.
3. Keep the finding title, severity, and score consistent with the summary. The same finding should look the same everywhere it appears.
4. Use the provided appendix sections for hosts, users, flags, the timeline, and the attack chain.
5. When you are done, render the PDF and read the rendered version, not just the editor. Then download the PDF and export the project as a backup.

### Two practical warnings

- The exam rules prohibit AI-generated content. SysReptor has AI features. Do not use them to write the report, the findings, or the remediation text. The report has to be in your own words.
- Do not spend time restyling the HTB design. It is the format HTB provides for the exam. Spend the time on evidence, clarity, and the checks in this guide.

### Where to read more

- [SysReptor documentation](https://docs.sysreptor.com/)
- [HTB reporting with SysReptor](https://docs.sysreptor.com/htb-reporting-with-sysreptor)
- [Exam report FAQ](https://docs.sysreptor.com/faq/exam-reports)
- [Self-hosted installation](https://docs.sysreptor.com/setup/installation)
- [HTB reporting templates on GitHub](https://github.com/Syslifters/HackTheBox-Reporting)

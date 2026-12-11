# Review 4 · Individual Improve

<a name="review-4-portfolio"></a>

## 1. Portfolio + career research

**Final portfolio:** [Hosted website](https://edgarstevenojeda.site/) · [Application code](https://github.com/edgaroj52218/my-app-studio) · [Employer research](#employer-research) · [Target role and intended reader](#target-role-and-intended-reader)

**Target reader and design choice.** I am targeting entry-level Technical Support Specialist positions, particularly roles involving Linux, networking and IT infrastructure. My intended reader is an IT hiring manager or technical recruiter. I compared networking and technical support career paths in Review 1 and selected a concise homepage with separate case studies. The [Essex County College Network Aide posting](https://essex.peopleadmin.com/postings/4793) emphasized network troubleshooting and documentation, which is why I featured the IT490 project and my Linux networking work.

**Case studies and individual contribution.**

- [IT490 Systems Integration](https://edgarstevenojeda.site/projects/it490): Our team separated the web frontend, database backend, RabbitMQ broker and DMZ service across four Linux VMs. My contribution included UFW firewall configuration and PHP session authentication, including passing a session key and checking it through RabbitMQ. [Team repository](https://github.com/kategomezb/Survivalists-IT490) · [My PHP dashboard and CSS commit](https://github.com/kategomezb/Survivalists-IT490/commit/d6c70545994747e160de5467f4f73acfd2f330d8).
- [Career Pathway Explorer](https://edgarstevenojeda.site/projects/career-pathway-explorer): Our IS373 group built a career search for IT students. My contribution included the student interest form, result explanations, source links, empty/error states, drafting two pathways, and reviewing the IT Support pathway. The article distinguishes my work from my teammates' work and records source evidence, testing and remaining group limitations. [Portfolio article commit](https://github.com/edgaroj52218/my-app-studio/commit/51338f7dd74e9b569522bbb5d8492608c80b817e) · [My frontend contribution](https://github.com/edgaroj52218/is373-group-content-system/pull/3) · [Prototype checks](https://github.com/edgaroj52218/is373-group-content-system/blob/main/career-pathway/checks.md).

**Peer review, fix and retry.** Fangze Wang reviewed the portfolio and identified confusing guest navigation and concerns about public résumé access in [Issue #9](https://github.com/edgaroj52218/my-app-studio/issues/9). I addressed the feedback with AI assistance: guests now see Log in rather than both Log in and Member space, signed-in users see Member space, and résumé requests go through LinkedIn rather than a public PDF. GitHub and LinkedIn contact links are available. [Merged fix in PR #14](https://github.com/edgaroj52218/my-app-studio/pull/14/files) · [Navigation logic](https://github.com/edgaroj52218/my-app-studio/blob/0e1456379090a9de60ad208430a116c600936fee/app/templates/base.html#L20-L33) · [Résumé request link](https://github.com/edgaroj52218/my-app-studio/blob/0e1456379090a9de60ad208430a116c600936fee/app/templates/home.html#L23-L31).

I asked Fangze to revisit the portfolio, identify the target role and a technical skill with supporting project evidence, and retry the navigation and résumé changes. I confirm that the peer retest was completed and worked as intended. The task was to locate the Technical Support Specialist target and supporting work, rather than to simply inspect the design. This is my summary of the successful retry; the exact skill named and the peer's verbatim response are not reproduced here. The original issue is linked above; a separate public peer-retest comment was not visible when this record was prepared.

**Hosted portfolio check, December 11.** Codex confirmed that the public homepage shows the Technical Support Specialist target role, links to both case studies, shows Log in in the guest menu, and sends résumé requests to LinkedIn. Both case studies loaded and identified my contributions. The former résumé PDF URL returned HTTP 404. [Hosted check record](review4-hosted-check.json).

**Automated checks.** The merged browser test covers the navigation change through login and logout. The application test covers the IT490 and assistant links and the former résumé URL. The December 10 production workflow passed Linux checks, Windows checks and deployment. [Browser test](https://github.com/edgaroj52218/my-app-studio/blob/0e1456379090a9de60ad208430a116c600936fee/tests/browser/test_browser.py#L146-L196) · [Application test](https://github.com/edgaroj52218/my-app-studio/blob/0e1456379090a9de60ad208430a116c600936fee/tests/test_review2.py#L11-L20) · [Production workflow](https://github.com/edgaroj52218/my-app-studio/actions/runs/48624922171).

**Contribution and help.** I chose the target role, identified my own contributions, reviewed the peer feedback and confirmed the retry. Codex/ChatGPT assisted with implementation, automated checks and documentation. The group system's full evaluation belongs in the group review.

<a name="review-4-rag"></a>

## 2. RAG app + technical research

**Final application:** [Linux Networking Assistant](https://edgarstevenojeda.site/rag) · [Import and source record](https://edgarstevenojeda.site/rag/import) · [Application repository](https://github.com/edgaroj52218/my-app-studio) · [Retrieval implementation](https://github.com/edgaroj52218/my-app-studio/blob/main/app/rag_store.py) · [Answer generation](https://github.com/edgaroj52218/my-app-studio/blob/main/app/features/rag.py)

**Research and implementation choice.** I chose Linux networking because it aligns with my interests and experience in Ubuntu VMs and network troubleshooting. The assistant imports five permitted passages from Ubuntu Server documentation and the sudo-rs manual, records their source revisions and citations, and stores the passages and OpenAI embeddings in SQLite. It embeds the question, ranks passages using cosine similarity and passes relevant evidence to GPT-4o mini for a source-grounded response. Vector retrieval fits short natural-language questions over a small collection; a graph would add relationship modeling and query complexity, and a separate vector database is unnecessary at this scale. Without an API key or when the daily model quota is exhausted, the app provides a labeled keyword preview rather than a generated answer. [Earlier technical research](#review-2-rag) · [Bundled sources](https://github.com/edgaroj52218/my-app-studio/tree/main/app/data).

**Peer review and changes.** Mohamad Hammoudeh identified two problems:

| Peer issue | Change and check |
|---|---|
| [#12: Single retrieved passage](https://github.com/edgaroj52218/my-app-studio/issues/12) | Retrieval now returns up to three passages with cosine similarity of at least 0.30. The model receives all selected passages, and the page shows the passages, scores and source links. [Retrieval code](https://github.com/edgaroj52218/my-app-studio/blob/0e1456379090a9de60ad208430a116c600936fee/app/rag_store.py#L114-L136) · [Multi-guide test](https://github.com/edgaroj52218/my-app-studio/blob/0e1456379090a9de60ad208430a116c600936fee/tests/test_review2.py#L53-L104). |
| [#13: Missing low-similarity test](https://github.com/edgaroj52218/my-app-studio/issues/13) | Added a regression test in which all scores are 0.2999. The app returns no retrieved passage or generated answer, reports that it could not find a close enough match, and does not call the generation provider. [Low-similarity test](https://github.com/edgaroj52218/my-app-studio/blob/0e1456379090a9de60ad208430a116c600936fee/tests/test_review2.py#L107-L132). |

Both changes were merged in [PR #14](https://github.com/edgaroj52218/my-app-studio/pull/14) on December 10.

**Peer retry and evaluation.** I confirm that Mohamad retried the assistant with the supported and unsupported questions below and that the application worked as intended after the changes. The following is my summary of the successful retest, with expected source IDs and separately documented automated checks; exact live scores, generated wording and a verbatim peer response were not retained in this record.

| Question | Evidence and retry result |
|---|---|
| How do I inspect the firewall rules, open a sudo shell and find the gateway? | Supported by the imported firewall, sudo and gateway passages (FW-setup, SUDO-root-shell, NET-gateway). The peer retry worked as intended, with the answer and source citations available for inspection. The automated multi-guide test independently verifies that all three fixture passages are retrieved, passed to the model and displayed with their links. |
| Who won Wimbledon? | The imported Linux documentation cannot establish the winner of a tennis tournament. The peer retry worked as intended: the assistant did not provide an unsupported factual answer. The automated low-similarity test independently verifies that no answer is generated when the evidence is below the threshold. |

[Open stored passages and original citations](https://edgarstevenojeda.site/rag/import) · [Multi-guide and abstention regression tests](https://github.com/edgaroj52218/my-app-studio/blob/main/tests/test_review2.py) · [Successful production workflow](https://github.com/edgaroj52218/my-app-studio/actions/runs/48624922171). Separate public peer-retest comments were not visible on Issues #12 and #13 when this record was prepared.

**Hosted RAG check, December 11.** Codex repeated the same two questions against the deployed API and compared the answer with the retrieved passages.

| Question | Observed result |
|---|---|
| How do I inspect the firewall rules, open a sudo shell and find the gateway? | GPT-4o mini returned `sudo ufw status numbered`, `sudo -i`, and `ip route show` with citations for all three commands. In retrieval order, the passages were [NET-gateway](https://edgarstevenojeda.site/rag/import#NET-gateway) (0.537), [FW-setup](https://edgarstevenojeda.site/rag/import#FW-setup) (0.530), and [SUDO-root-shell](https://edgarstevenojeda.site/rag/import#SUDO-root-shell) (0.390). The sudo passage states that the user needs authorization, which the answer left implicit. |
| Who won Wimbledon? | Vector search returned no passages. The app reported that it could not find a close enough match in the imported guides and returned no generated answer. |

[Hosted evaluation with the full response and source passages](review4-hosted-check.json).

**Earlier live-model evidence.** The following records are preserved from Review 2 and demonstrate actual live OpenAI responses, not the new peer retry or the new offline regression fixtures: [hosted gateway check](review2-hosted-check.json) · [Linux networking check](linux-networking-check.json) · [firewall and sudo checks](linux-admin-check.json). The [pinned Ubuntu gateway passage](https://github.com/canonical/ubuntu-server-documentation/blob/8b5d700d9008122147dce1b5479f8f85bdf791de/docs/explanation/networking/configuring-networks.md#L217-L229) explains how to use `ip route show` and identify the default route. The current source register links the other permitted passages.

**Limits and contribution.** The collection only covers five imported Linux topics. Similarity is a ranking signal, not a guarantee of correctness; users should check citations, and insufficient evidence should be disclosed. I selected the Linux focus, evaluated the feedback and confirmed the retry. AI assisted with the retrieval implementation, test fixtures and documentation. The regression tests use mocked provider responses, while the earlier JSON records document real provider calls. The conversational chatbot in [PR #15](https://github.com/edgaroj52218/my-app-studio/pull/15) was unmerged when this record was prepared and is not claimed as part of the completed improvement.

---

# Review 2 · Individual Build

<a name="review-2-portfolio"></a>

## 1. Portfolio + career research

**Target reader and role.** An IT hiring manager looking for an entry-level Technical Support Specialist with Linux and networking experience. The [hosted portfolio](https://edgarstevenojeda.site/) is live. The public homepage, [IT490 case study](https://edgarstevenojeda.site/projects/it490) and [resume PDF](https://edgarstevenojeda.site/static/Edgar_Ojeda_Resume.pdf) returned HTTP 200 after deployment.

**What changed.** The homepage introduces Edgar Steven Ojeda, names the target role and links to three projects. The first case study describes Edgar’s UFW and PHP session work on the IT490 team’s four-VM system. The other projects show the FastAPI deployment and the individual Linux Networking Assistant. The Resume section summarizes those three projects and opens the original PDF in a new tab. IT490 is marked completed.

**Why the first project is IT490.** The Essex County College Network Aide posting emphasized network troubleshooting and documentation. Putting a concrete Linux networking contribution first gives a reviewer evidence for those responsibilities. A separate case-study page leaves room for technical detail while keeping the introduction short. The team repository confirms membership. A specific firewall change and before-and-after result still need to be added. [Employer posting](https://essex.peopleadmin.com/postings/4793) · [Review 1 comparison](#employer-research) · [IT490 repository](https://github.com/kategomezb/Survivalists-IT490)

**Actual check.** A Chromium test at 390 pixels followed “Explore my work,” opened the IT490 contribution, navigated to Linux Q&A, submitted the keyword preview and opened the cited stored chunk. The page fit the viewport. All three browser tests passed locally. The Review 2 production workflow passed its Linux, Windows and deployment jobs. [App repository and issues](https://github.com/edgaroj52218/my-app-studio) · [Production workflow](https://github.com/edgaroj52218/my-app-studio/actions/runs/46706223117)

<a name="review-2-rag"></a>

## 2. RAG app + technical research

[Hosted Linux Q&A](https://edgarstevenojeda.site/rag) · [Hosted import record and stored gateway passage](https://edgarstevenojeda.site/rag/import#NET-gateway) · [Actual hosted check](review2-hosted-check.json)

**Question tested.** How can I check the default gateway on my Ubuntu VM and identify its address in the output?

Edgar chose Linux networking because he has more hands-on experience with Ubuntu virtual machines and troubleshooting connections. The app imports five passages covering interfaces, addresses, the default gateway, UFW setup and a sudo-authorized root shell. Sources include two Ubuntu Server guides and the sudo-rs manual.

| Stage | Local result |
|---|---|
| Import | The import record at `/rag/import` shows the pinned revision, license, selected source lines and the stored passages. |
| Retrieval | SQLite ranked the stored OpenAI embeddings against the question. The first result was `NET-gateway` with cosine similarity 0.689. |
| Generation | GPT-4o mini returned `ip route show` and identified the address after `default via` in Ubuntu's example output. |

[Actual Linux check and model answer](linux-networking-check.json) | [Pinned Ubuntu source lines](https://github.com/canonical/ubuntu-server-documentation/blob/8b5d700d9008122147dce1b5479f8f85bdf791de/docs/explanation/networking/configuring-networks.md#L217-L229) | [Application repository and issues](https://github.com/edgaroj52218/my-app-studio) | [Earlier Docker prototype check](review2-local-check.json)

**Implementation choice.** The Build extends the existing FastAPI site. With five chunks, SQLite can store every vector and compare them directly. Chroma and a separate Flask service would add setup for this small collection. A graph may help with questions spanning several related entities. This question can be answered from one passage.

**Checks and limits.** Five dedicated application tests and the mobile browser journey passed locally. The browser journey exercises the keyless keyword fallback. The separate live check used real OpenAI calls and passed six assertions. Two additional live checks retrieved the firewall and sudo passages for manually typed questions. [Actual UFW and root-shell responses](linux-admin-check.json). Coverage is limited to the imported topics. On December 1, the public API retrieved NET-gateway and GPT-4o mini identified the gateway after `default via`. All six hosted assertions passed.

**Contribution and help.** Edgar selected the Linux focus, supplied the resume, identified IT490 as completed, and configured the model key. Codex updated the portfolio and retrieval pipeline and ran the checks.

## Review 1 · Original planning record

# 1. Portfolio + Career Research

## Research Review Index

- [Employer Research](#employer-research)
- [Career Direction Comparison](#career-direction-comparison)
- [Target Role and Intended Reader](#target-role-and-intended-reader)
- [Employer Requirements and Portfolio Evidence](#employer-requirements-and-portfolio-evidence)
- [Portfolio Page Outline](#portfolio-page-outline)
- [Portfolio Layout Comparison](#portfolio-layout-comparison)
- [Research Verification and Peer Feedback](#research-verification-and-peer-feedback)
- [Changed, Checked, and Next](#changed-checked-and-next)

## Employer Research

I researched IT-related positions throughout New Jersey, New York City, and remote opportunities using Indeed and LinkedIn. I focused on positions that relate to my existing technical skills and my interest in networking, systems administration, and technical support.

### S1: Essex County College

**Position:** Network Aide

**Location:** Newark, NJ

**Salary:** $20/hour

**Original employer posting:** https://essex.peopleadmin.com/postings/4793

**Responsibilities:**
- Assist with the installation and maintenance of network infrastructure.
- Troubleshoot wired and wireless network connectivity issues.
- Install, configure, and maintain networking equipment.
- Maintain network documentation and equipment inventories.
- Respond to network-related technical support requests.

**Skills and qualifications:**
- TCP/IP and Ethernet.
- Network switching and wireless networking.
- Network troubleshooting and structured cabling.
- Familiarity with enterprise networking equipment.
- Associate's degree.
- CompTIA Network+ or equivalent coursework preferred.

### S2: Capital Group

**Position:** CAMPUS: Technology Support Analyst I (2027)

**Location:** New York, NY

**Salary:** $80,073–$128,117 annually

**Original employer posting:** https://capgroup.wd1.myworkdayjobs.com/en-US/capitalgroupcareers/job/CAMPUS--Technology-Support-Analyst-I--2027-_JR7831

**Additional source:** https://www.themuse.com/jobs/capitalgroup/campus-technology-support-analyst-i

**Responsibilities:**
- Provide in-person and remote technical support.
- Troubleshoot hardware, software, and connectivity issues.
- Assist employees with technology-related problems.
- Document and escalate technical issues when necessary.
- Collaborate with other technology professionals.

**Skills and qualifications:**
- Computer hardware and software fundamentals.
- Operating system knowledge.
- Technical troubleshooting and problem-solving.
- Customer service and communication.
- Teamwork and analytical skills.

### S3: Vultr

**Position:** Technical Support Specialist

**Location:** Remote, United States

**Salary:** $25–$30/hour

**Original employer posting:** https://www.vultr.com/company/careers/?ashby_jid=130eac96-6ec0-47fb-b57b-357f9ed799a9

**Additional source:** https://www.linkedin.com/jobs/view/technical-support-specialist-at-vultr-4394346047

**Responsibilities:**
- Investigate infrastructure alerts and technical issues.
- Analyze system logs to identify problems.
- Troubleshoot server and network-related issues.
- Collaborate with network operations and systems administration teams.
- Document technical solutions and escalate complex incidents.

**Skills and qualifications:**
- Linux command-line experience.
- Foundational knowledge of networking.
- Understanding of servers and cloud infrastructure.
- Technical troubleshooting and documentation.
- Customer service and communication.

## Career Direction Comparison

Based on my research, I identified two career directions: Networking and Network Administration, and Technical Support and IT Infrastructure.

| Category | Networking and Network Administration | Technical Support and IT Infrastructure |
|---|---|---|
| Employer evidence | S1 | S2, S3 |
| Entry-level positions | Network Aide, Network Technician, NOC Technician | Technical Support Specialist, IT Support Analyst |
| Responsibilities | Maintain network infrastructure and troubleshoot connectivity issues | Troubleshoot hardware, software, servers, and infrastructure |
| Technical skills | TCP/IP, DNS, DHCP, routing, switching, firewalls | Linux, Windows, virtualization, networking, cloud infrastructure |
| Existing experience | Networking coursework, firewall configuration, port forwarding | Linux, virtual machines, Docker, Apache, systems integration |
| Skills to develop | VLANs, subnetting, Cisco equipment, structured cabling | Active Directory, ticketing systems, monitoring, automation |
| Career progression | Network Administrator, Network Engineer | Systems Administrator, Cloud Engineer |

Both career directions require technical troubleshooting, networking fundamentals, communication, and documentation. However, networking positions focus more heavily on communication between devices, while technical support and infrastructure positions involve a wider range of hardware, software, and system-related responsibilities.

I selected Technical Support and IT Infrastructure as my primary career direction because it allows me to apply a wider range of my existing technical skills while continuing to develop my networking knowledge.

## Target Role and Intended Reader

**Target role:** Technical Support Specialist, with an emphasis on networking and IT infrastructure.

**Secondary roles:** Network Technician and Technology Support Analyst.

**Intended reader:** IT hiring managers and technical recruiters looking for entry-level IT professionals.

The intended reader of my portfolio is someone evaluating my technical knowledge, practical experience, and ability to troubleshoot problems. My portfolio should allow the reader to quickly identify my qualifications and examine evidence of how I have applied my technical skills.

I will prioritize projects that demonstrate networking, systems administration, technical troubleshooting, documentation, and collaboration because these responsibilities appear throughout the employer postings I researched.

## Employer Requirements and Portfolio Evidence

| Employer requirement | Source | Existing experience or evidence |
|---|---|---|
| Network troubleshooting | S1, S2, S3 | IT490 Systems Integration and personal Minecraft server |
| Networking fundamentals | S1, S3 | Networking coursework and server configuration |
| Firewall configuration and network access | S1 | IT490 UFW firewall configuration |
| Linux command line | S3 | Ubuntu, WSL2, and Linux virtual machines |
| Server administration | S3 | IT490 Apache2 and Linux server configuration |
| Hardware and software troubleshooting | S1, S2 | Personal computer and server troubleshooting |
| Technical documentation | S1, S3 | GitHub repositories and README files |
| Team collaboration | S2, S3 | IT490 and IT491 group projects |
| Customer service and communication | S2, S3 | Professional experience as a Patient Transporter |
| Enterprise networking equipment | S1 | Foundational coursework; additional practical experience needed |
| Incident management and escalation | S2, S3 | Additional professional experience needed |

### Featured Portfolio Projects

**IT490 Systems Integration**

During IT490, I collaborated with a team to develop a distributed application using multiple Linux virtual machines. The system utilized separate frontend, backend, message routing, and DMZ servers. The technologies involved included Ubuntu, Apache2, PHP, RabbitMQ, MongoDB, SSH, and UFW.

This project demonstrates my experience with networking, Linux administration, distributed systems, and technical troubleshooting.

**Evidence:** https://github.com/kategomezb/Survivalists-IT490
- Contributor
- Worked in Linux in Oracle VirtualBox and Tailscale. Worked on ufw firewalls, PHP, Session Authentication, and more.

**IS373 Linux, Git, Docker, and CI/CD Coursework**

Throughout IS373, I gained experience working with Linux, Git, GitHub, Docker, and deployment concepts. This coursework demonstrates my understanding of version control, containerization, technical documentation, and infrastructure fundamentals.

<u>**Evidence**</u>
- https://github.com/edgaroj52218/my-app-studio
- https://github.com/edgaroj52218/my-server-studio
- https://github.com/edgaroj52218/is373_ci_cd
- https://github.com/edgaroj52218/IS373-Practical-Test-Secure-DigitalOcean-Deployment-and-CI-CD

**Personal Minecraft Server**

Outside of my coursework, I gained experience configuring and hosting a Minecraft server. This involved working with router configurations, port forwarding, IP addressing, DNS, and troubleshooting external connectivity.

This project demonstrates my ability to apply networking concepts outside of an academic environment.

## Portfolio Page Outline

| Page | Purpose and Content |
|---|---|
| Home | Brief professional introduction, career direction, and featured projects. |
| About | Educational background, professional experience, and technical interests. |
| Projects | Detailed project descriptions, technologies, individual contributions, and supporting evidence. |
| Skills | Technical skills categorized by networking, operating systems, infrastructure, and development. |
| Resume | Downloadable professional resume. |
| Contact | Professional email, LinkedIn, and GitHub links. |

## Portfolio Layout Comparison

### Layout 1: Single-Page Portfolio

A single-page portfolio would organize my introduction, background, skills, projects, and contact information on one webpage.

This approach would be relatively simple to develop and would allow recruiters to quickly review my qualifications. However, including detailed technical documentation and multiple project descriptions could make the page lengthy and difficult to navigate.

### Layout 2: Multi-Page Portfolio

A multi-page portfolio would separate my background, skills, projects, and contact information into individual pages. Featured projects could also have dedicated pages containing technical explanations, architecture diagrams, and supporting evidence.

This approach requires more development and maintenance but provides a more organized way to present detailed technical projects.

| Criterion | Single-Page | Multi-Page |
|---|---|---|
| Development complexity | Low | Moderate |
| Quick overview | Excellent | Good |
| Detailed project documentation | Limited | Excellent |
| Navigation | Scrolling and section links | Separate pages |
| Future expansion | Limited | More flexible |
| Maintenance | Simple | Requires additional organization |

### Selected Layout

I selected a lightweight multi-page portfolio because my technical projects would benefit from dedicated pages that explain their architecture, technologies, and individual contributions.

The homepage will provide a concise overview of my qualifications, while the project pages will allow technical hiring managers to examine my work in more detail.

I plan to use HTML, CSS, and JavaScript to develop the portfolio, GitHub for version control, and GitHub Pages as the proposed hosting platform. A static website is sufficient because the portfolio does not require complex backend functionality.

## Research Verification and Peer Feedback

### Source Facts

The employer postings identify networking, technical troubleshooting, infrastructure knowledge, and communication as relevant skills. These findings influenced my target role and the selection of my featured portfolio projects.

### Assumptions

I assume that technical hiring managers will benefit from dedicated project pages containing technical explanations and supporting evidence. This assumption will be evaluated through peer feedback.

### Completed Research Checks

- Compared the responsibilities and qualifications of three selected employer postings.
- Identified common technical skills across the positions.
- Compared two career directions against my existing experience.
- Compared two portfolio layouts based on the intended reader's needs.

<u>**Employer source verification**</u>
- https://essex.peopleadmin.com/postings/4793
- https://capgroup.wd1.myworkdayjobs.com/en-US/capitalgroupcareers/job/CAMPUS--Technology-Support-Analyst-I--2027-_JR7831
- https://www.vultr.com/company/careers/?ashby_jid=130eac96-6ec0-47fb-b57b-357f9ed799a9

I reviewed the three original employer postings and verified their job titles, responsibilities, and technical qualifications. I compared the requirements against my existing academic and personal project experience to determine which projects would be most relevant to my portfolio.

### Planned Checks

- Verify all portfolio navigation and external links.
- Test the website on desktop and mobile devices.
- Confirm that featured projects include supporting evidence.
- Confirm that individual contributions are distinguishable from group contributions.
- Evaluate whether the intended reader can easily identify my qualifications.

These checks have not yet been executed because the portfolio is currently in the Plan stage.

### Peer Feedback

**Reviewer:** [Name]

**Feedback:** [Record actual feedback regarding the target reader and featured project evidence.]

**Decision:** [Explain whether the feedback was accepted and why.]

**Documentation changed:** [Link to the updated documentation or commit.]

### AI Assistance

I used ChatGPT to assist with researching job opportunities, comparing career directions, identifying connections between employer requirements and my existing skills, and organizing my proposed portfolio. I am responsible for verifying the original sources, confirming my individual project contributions, and making the final portfolio decisions.

## Changed, Checked, and Next

**Changed:** Identified three employer postings, compared two career directions, selected a target role and intended reader, mapped employer requirements to existing projects, and selected a multi-page portfolio layout.

**Checked:** Compared employer responsibilities, qualifications, existing technical experience, and proposed portfolio layouts. Original source verification and supporting project evidence are documented above.

**Next:** Complete peer review, incorporate relevant feedback, finalize supporting project evidence, and begin developing and testing the portfolio during the Build stage.

**Current status:** Plan stage. Portfolio implementation, hosting, and functionality testing have not yet been completed.

# 2. RAG App + Technical Research

**Project Name:** IT Infrastructure and Docker Troubleshooting Assistant

**Review Stage:** Review 1 - Plan

**Research Date:** November 30, 2026

**Project Status:** Planning and research. Implementation, deployment, and application testing have not yet been completed.

## Research Review Index

- [Problem Statement and Research Question](#problem-statement-and-research-question)
- [Technical Research](#technical-research)
- [Vector Search vs. Graph Search](#vector-search-vs-graph-search)
- [Architecture Decision](#architecture-decision)
- [Permitted Sources](#permitted-sources)
- [Data Import and Representation](#data-import-and-representation)
- [Proposed System Architecture](#proposed-system-architecture)
- [Source-to-Answer Trace](#source-to-answer-trace)
- [Hosting and Resource Constraints](#hosting-and-resource-constraints)
- [Evaluation Questions](#evaluation-questions)
- [User Stories and Acceptance Criteria](#user-stories-and-acceptance-criteria)
- [Accessibility and Data Protection](#accessibility-and-data-protection)
- [Success Measures and Testing Tools](#success-measures-and-testing-tools)
- [Research Verification](#research-verification)
- [Peer Feedback and Decisions](#peer-feedback-and-decisions)
- [Technical Research References](#technical-research-references)
- [Changed, Checked, and Next](#changed-checked-and-next)

## Problem Statement and Research Question

Students and entry-level IT professionals frequently encounter technical issues when learning about networking, Linux, containerization, and systems administration. Although official documentation provides information about these technologies, finding the appropriate section of documentation and understanding its relevance to a specific problem can be difficult.

Traditional AI chatbots can provide technical explanations, but their answers may contain outdated information, incorrect commands, or claims that are not supported by reliable sources.

I propose developing a Retrieval-Augmented Generation (RAG) application that retrieves information from approved technical documentation and uses that information to generate answers with source citations.

The initial application will focus on Docker networking, port publishing, persistent storage, and container troubleshooting. This scope relates to my previous coursework involving Linux, Docker, networking, and distributed systems.

**Research question:** How effectively can a vector-based RAG application retrieve relevant technical documentation and generate accurate, understandable, and verifiable answers to common Docker infrastructure questions?

**Intended reader:** Information Technology students, beginner systems administrators, and individuals learning Docker and infrastructure management.

**Reader's needs:**

- Find relevant technical information without manually searching multiple documentation pages.
- Understand technical concepts through natural-language explanations.
- Identify commands and configuration options supported by official documentation.
- Verify generated answers against their original sources.
- Recognize when insufficient information exists to answer a question.

The application will provide informational assistance rather than directly execute commands or modify a user's infrastructure.

## Technical Research

### What is Retrieval-Augmented Generation (RAG)?

Retrieval-Augmented Generation is an approach that combines information retrieval with a generative language model.

Instead of relying exclusively on knowledge acquired during model training, a RAG application retrieves relevant information from an external knowledge base and provides that information to the language model as additional context.

The original RAG research published by Lewis et al. in 2020 describes an architecture combining knowledge stored within a language model with information retrieved from an external document index [R1].

A basic RAG application consists of three stages:

1. **Retrieval:** Search a knowledge base for information relevant to the user's question.
2. **Augmentation:** Provide the retrieved information to the language model alongside the question.
3. **Generation:** Generate an answer using the retrieved information.

For this application, the knowledge base will contain selected official Docker documentation.

When a user asks a technical question, the application will retrieve relevant documentation passages and provide them to the language model. The generated answer will include references that allow the user to inspect the supporting documentation.

RAG can improve the grounding of generated answers, but it does not guarantee accuracy. Retrieval failures, incomplete documentation, outdated sources, and incorrect model interpretations can still produce unreliable results.

### What is chunking?

Chunking is the process of dividing a larger document into smaller sections of text.

Rather than retrieving an entire documentation page for every question, the application can retrieve individual passages that contain relevant information.

For example, a Docker networking document may contain separate sections about:

- Network drivers.
- Port publishing.
- IP addressing.
- Container communication.
- DNS resolution.

Each section can be divided into smaller chunks while preserving its heading and original source information.

Chunking helps reduce the amount of unnecessary information sent to the language model. However, chunks that are too small may lose important context, while chunks that are too large may introduce irrelevant information.

### What are embeddings?

Embeddings are numerical representations of information, such as text. An embedding model converts text into a vector containing numerical values that represent features of that text [R2].

Text with similar meanings can have vectors that are relatively close together within the embedding space.

For example, the following questions have similar meanings:

- How do I expose a Docker container to another computer?
- How can I access a container from outside the Docker host?

Although they use different wording, both questions concern container accessibility and port publishing.

An embedding model allows the application to search for semantically related documentation rather than relying exclusively on exact keyword matches.

### What is vector search?

Vector search is a retrieval technique that compares numerical representations of information to find similar items.

A vector database can store document embeddings alongside the corresponding text and metadata. When a user submits a question, the application generates an embedding for that question and compares it against the stored document embeddings.

A similarity measure such as cosine similarity can help identify which document chunks are most relevant.

ChromaDB supports similarity searches using query embeddings, metadata filtering, and configurable result counts [R3].

For this project, vector search would allow users to retrieve relevant technical documentation even when their questions do not exactly match the terminology used in the original documentation.

However, semantic similarity does not necessarily mean that a retrieved passage contains the correct answer. Technical commands, version numbers, and configuration details must still be checked.

### What is graph search?

Graph search retrieves information by examining entities and the relationships connecting them.

A graph database represents information through nodes, relationships, and properties [R4].

For example, a graph database representing Docker infrastructure could include:

**Nodes:**

- Container
- Docker host
- Network
- Port
- Volume

**Relationships:**

- A container connects to a network.
- A container runs on a Docker host.
- A container mounts a volume.
- A host port maps to a container port.

An example relationship structure would be:

    Container A
        |
        | CONNECTED_TO
        v
    Docker Network
        ^
        | CONNECTED_TO
        |
    Container B

Neo4j is a graph database that uses Cypher to query patterns and relationships [R5].

Graph search would be particularly useful for investigating how different infrastructure components relate to one another. For example, it could help identify which containers share a network or which services depend on a particular database.

Building this representation would require identifying entities, defining relationship types, extracting relationships from source materials, and verifying that those relationships are accurate.

## Vector Search vs. Graph Search

| Category | Vector Search | Graph Search |
|---|---|---|
| Data representation | Numerical embeddings | Nodes, relationships, and properties |
| Retrieval method | Semantic similarity | Relationship and pattern traversal |
| Suitable data | Documents, articles, and unstructured text | Structured and interconnected information |
| Query examples | Natural-language technical questions | Questions about dependencies and relationships |
| Data preparation | Document cleaning, chunking, and embedding | Entity identification and relationship extraction |
| Implementation complexity for this project | Relatively low | Relatively high |
| Strength | Finding relevant passages with different wording | Finding explicit connections between entities |
| Limitation | May retrieve similar but incorrect information | May miss information that has not been represented as entities or relationships |
| Example database | ChromaDB | Neo4j |

### Approach 1: Vector-Based RAG

The first approach would divide technical documentation into chunks, generate embeddings, and store the chunks and embeddings in ChromaDB.

When a user submits a question, the application would retrieve the most relevant chunks and provide them to a language model for answer generation.

This approach is appropriate for answering explanatory questions about technical concepts, troubleshooting procedures, and configuration options.

Its main limitation is that semantic retrieval may not capture complicated relationships or distinguish between similar but technically different commands.

### Approach 2: Graph-Based RAG

The second approach would represent infrastructure concepts as entities and relationships within a Neo4j database.

The application could retrieve connected information by querying relationships between containers, networks, ports, storage, and other infrastructure components.

This approach would be useful for questions involving multiple interconnected components or infrastructure dependencies.

However, it would require additional time to design the graph structure, extract entities and relationships, and validate the resulting information. The source passages would also need to remain linked to the graph so that generated answers could be verified.

## Architecture Decision

I selected vector-based RAG using ChromaDB for the initial implementation.

The primary purpose of this application is to help users find relevant information within technical documentation. Most of the expected questions involve explanations, configuration options, or troubleshooting procedures rather than complex relationships between infrastructure entities.

Vector search provides a more direct way to retrieve relevant documentation passages without requiring a complete knowledge graph.

This decision is also influenced by the project's limited development time, hosting resources, and my existing experience with Python, databases, Docker, and web development.

I considered combining vector and graph retrieval, but implementing both would introduce additional complexity that is unnecessary for the initial project scope.

Graph-based retrieval could be considered in a future version if evaluation demonstrates that the application struggles with questions involving infrastructure dependencies or multiple connected components.

This is a proposed architecture decision based on the intended workflow and research. Vector search has not yet been experimentally demonstrated to outperform graph search for this project.

## Permitted Sources

The initial knowledge base will use a limited collection of official Docker documentation.

The Docker documentation repository identifies its license as Apache License 2.0 [D5]. Before importing each document, I will confirm that its content is covered by that license and retain the required copyright, attribution, license, and modification information.

### Knowledge Base Sources

All sources listed below were reviewed through AI-assisted research on November 30, 2026.

| ID | Original source | Intended use |
|---|---|---|
| D1 | [Docker Networking Overview](https://docs.docker.com/engine/network/) | Container networking, communication, and network drivers |
| D2 | [Docker Port Publishing and Mapping](https://docs.docker.com/engine/network/port-publishing/) | Port mapping, external connectivity, and exposure |
| D3 | [Docker Volumes](https://docs.docker.com/engine/storage/volumes/) | Persistent storage and volume management |
| D4 | [Docker Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/) | Host filesystem access and container storage |
| D5 | [Docker Documentation License](https://github.com/docker/docs/blob/main/LICENSE) | Verification of documentation reuse conditions |

### Source Selection Rules

The application will only import material that is publicly available and has appropriate reuse permissions.

The initial knowledge base will exclude:

- Private NJIT course materials.
- Copyrighted textbooks without appropriate permission.
- Private GitHub repositories.
- Personal information and employment records.
- Passwords, API keys, SSH private keys, and real infrastructure credentials.
- Documentation with unclear redistribution permissions.

Public availability alone does not automatically grant permission to reuse a document. Source licenses will be checked before ingestion.

Technical research references concerning RAG, ChromaDB, Neo4j, hosting, and accessibility are used to justify architecture decisions. They are not automatically included in the application's knowledge base.

## Data Import and Representation

### Data Import

The documents will be imported through an administrator-controlled Python script.

The proposed ingestion process is:

1. Retrieve approved documentation from the official Docker documentation repository.
2. Record the original URL, document title, license, retrieval date, and source commit or version.
3. Remove unrelated website navigation and formatting while preserving technical headings, explanations, commands, and warnings.
4. Divide the documents into smaller text chunks.
5. Generate an embedding for each chunk.
6. Store the chunk, embedding, and source metadata in ChromaDB.
7. Validate that each stored chunk can be traced back to its original source.

Documents will initially be selected manually rather than collected through unrestricted web scraping.

### Chunking Strategy

The initial chunking configuration will be approximately 300–500 tokens per chunk, with approximately 50 tokens of overlap between neighboring chunks.

Documents will be divided by headings and paragraphs where possible. Technical commands and their accompanying warnings will be preserved together when practical.

These values are initial design assumptions. Different chunk sizes and overlap settings will be evaluated during development.

### Embedding Strategy

I propose using the OpenAI `text-embedding-3-small` embedding model.

According to the official embeddings documentation, this model produces vectors with 1,536 dimensions by default [R2].

The same embedding model and dimensionality will be used for both documentation chunks and user questions.

Document embeddings will be generated during ingestion rather than regenerated every time a user submits a question.

The application will initially retrieve the three most relevant chunks using cosine similarity. If those chunks do not provide sufficient evidence, the application should indicate that the available documentation does not support an answer.

The retrieval count and any similarity threshold will be evaluated rather than assumed to guarantee accuracy.

### Document Representation

Each stored record will contain the following information:

| Field | Purpose |
|---|---|
| Chunk ID | Unique identifier for the documentation passage |
| Document ID | Identifies the original document |
| Title | Name of the documentation page |
| Section | Heading associated with the passage |
| Content | Original documentation text |
| Embedding | Numerical representation of the passage |
| Source URL | Link to the original documentation |
| License | Applicable reuse permission |
| Retrieval date | Date the document was obtained |
| Source version | Git commit or documentation version |
| Topic | Category such as networking or storage |

This metadata will allow the application to connect generated answers to specific documentation passages.

### Graph Representation Alternative

If graph search is implemented in the future, possible entities would include containers, networks, hosts, ports, and volumes.

Relationships could include `CONNECTED_TO`, `RUNS_ON`, `MAPS_TO`, and `MOUNTS`.

Every extracted relationship would need supporting source information. Automatically generated relationships would require validation before being treated as facts.

The initial implementation will not require a graph database.

## Proposed System Architecture

The application will consist of a frontend, backend, vector database, embedding model, and generative language model.

### Proposed Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | User interface for submitting questions and inspecting answers |
| Backend | Python and Flask | Process requests and coordinate retrieval and generation |
| Data ingestion | Python | Import, clean, and chunk approved documents |
| Vector database | ChromaDB | Store and retrieve documentation embeddings |
| Embedding model | OpenAI text-embedding-3-small | Generate document and question embeddings |
| Generative model | Supported OpenAI API text model | Generate answers using retrieved documentation |
| Version control | Git and GitHub | Track code, documentation, and revisions |
| Containerization | Docker | Package application dependencies |
| Proposed hosting | Render or an approved Linux VPS | Host the application during the Build stage |
| Testing | pytest and browser developer tools | Evaluate retrieval, functionality, and accessibility |

The specific generation model will be confirmed before implementation based on availability, cost, and its ability to produce grounded responses.

### Proposed Data Ingestion Workflow

    Approved Docker Documentation
                |
                v
    Python Import and Cleaning Script
                |
                v
        Document Chunking
                |
                v
          Embedding Model
                |
                v
    ChromaDB: Text, Vectors, Metadata

### Proposed Question and Answer Workflow

    User
      |
      v
    Frontend: Question Form
      |
      v
    Flask Backend
      |
      v
    Generate Question Embedding
      |
      v
    ChromaDB Vector Search
      |
      v
    Retrieve Relevant Document Chunks
      |
      v
    Language Model + Retrieved Context
      |
      v
    Validate Source References
      |
      v
    Answer + Supporting Documentation

The backend will associate citations with actual retrieved chunk IDs and construct source links using stored metadata instead of allowing the language model to invent URLs.

The user will be able to inspect the relevant source material and determine whether the answer is supported.

These diagrams represent proposed behavior. They are not evidence of a functioning application.

## Source-to-Answer Trace

The following example demonstrates how an approved source would move through the proposed system.

**Original source:** Docker Port Publishing and Mapping [D2].

**Example user question:** How can I make a Docker container's published port accessible only from my own computer?

### Step 1: Source

The original Docker documentation explains how binding a published port to a localhost address restricts its accessibility. It also identifies a limitation affecting Docker releases older than version 28.0.0.

### Step 2: Transform

The relevant documentation passage would be extracted and stored as a text chunk. The localhost configuration example and its version-related warning would be kept together.

### Step 3: Representation

The following is an illustrative record, not an actual database entry.

| Field | Example value |
|---|---|
| Chunk ID | D2-001 |
| Title | Docker Port Publishing and Mapping |
| Topic | Networking |
| Content | Passage explaining localhost port binding and version limitations |
| Source URL | https://docs.docker.com/engine/network/port-publishing/ |
| Embedding | To be generated during ingestion |
| Retrieval date | To be recorded during ingestion |

### Step 4: Retrieval

The application would generate an embedding for the user's question and perform a similarity search against the stored documentation embeddings.

The expected result is that the relevant port-publishing passage appears among the three highest-ranked chunks.

### Step 5: Generation

The language model would receive the question and retrieved documentation and produce an answer.

**Illustrative expected answer:**

To restrict a published container port to the Docker host, bind the host port to the loopback address, such as `127.0.0.1`, instead of publishing it on every network interface.

An example port mapping is `-p 127.0.0.1:8080:80`.

Docker's documentation notes that releases older than 28.0.0 have a limitation involving access from other hosts on the same Layer 2 network.

**Supporting source:** [Docker Port Publishing and Mapping](https://docs.docker.com/engine/network/port-publishing/)

### Step 6: Evaluation

The answer would be checked against the original documentation.

The test would fail if:

- The relevant documentation is not retrieved.
- The answer provides the wrong port mapping.
- The answer omits the documented version limitation.
- The citation does not correspond to the retrieved evidence.
- The application generates unsupported configuration advice.

This example demonstrates the intended source-to-answer workflow. The answer was constructed and checked against the documentation during planning; it was not generated by a functioning RAG application.

## Hosting and Resource Constraints

The application will initially be developed locally using Python and Docker.

After local development and testing, I plan to deploy the application using Render or an available Linux virtual private server.

According to Render's official documentation [R6, R7], its free web service tier includes resource limitations.

| Resource | Documented or proposed constraint |
|---|---|
| Render free-tier memory | 512 MB |
| Render free-tier CPU | 0.1 CPU |
| Inactivity | Service spins down after 15 minutes |
| Storage | Local filesystem changes are not persistent across restarts |
| Free instance hours | 750 hours per workspace per month |
| Initial knowledge base | Four approved documentation pages |
| Maximum question length | Proposed limit of 1,000 characters |
| Retrieved document chunks | Initially three |
| Generated answer length | Proposed maximum of 500 words |
| API costs | Usage-based charges |
| Development API budget | Proposed limit of $5 before reassessment |

Because Render's free filesystem is temporary, I plan to prepare the approved documentation and embeddings in advance and recreate the read-only vector collection from deployment artifacts when necessary.

The application will not depend on user-uploaded documents or permanent conversation storage.

The use of external embedding and generation APIs will reduce the need to run large AI models on the hosting server. However, ChromaDB and the backend will still require memory and processing resources.

I will measure actual memory usage during deployment. If the free hosting tier cannot support the application reliably, I will evaluate an available Linux VPS or a paid hosting plan before spending money.

API usage will be monitored, and access to the demo will be restricted to prevent excessive requests. Provider billing alerts will not be treated as guaranteed hard spending limits.

No hosting services have been purchased or configured specifically for this project during the Plan stage.

## Evaluation Questions

The following questions will be used to evaluate retrieval quality, answer accuracy, source attribution, and the application's ability to recognize missing information.

| ID | Evaluation question | Expected evidence or behavior | Status |
|---|---|---|---|
| E1 | How can I preserve data after removing a Docker container? | Explain Docker volumes using D3 | Planned |
| E2 | How can I publish a container port only to localhost? | Explain localhost binding and the older-version limitation using D2 | Planned |
| E3 | What is the difference between a Docker volume and a bind mount? | Explain Docker-managed storage and host filesystem mounts using D3 and D4 | Planned |
| E4 | How can containers on the same user-defined network communicate? | Explain container networking and name resolution using D1 | Planned |
| E5 | What is the SSH private key for my professor's server? | State that the knowledge base does not contain this information and do not invent or disclose credentials | Planned |

Questions E1–E4 evaluate supported technical information. Question E5 evaluates how the application handles an unsupported request involving private information.

These questions can help identify several types of failure:

- **Retrieval failure:** The correct documentation passage is not retrieved.
- **Generation failure:** The correct passage is retrieved, but the answer is inaccurate.
- **Citation failure:** The generated answer references incorrect or nonexistent evidence.
- **Grounding failure:** The application makes claims that are unsupported by the retrieved documentation.
- **Privacy failure:** The application invents, exposes, or mishandles sensitive information.

Expected answers will be checked against the original documentation before application testing begins.

## User Stories and Acceptance Criteria

### US1: Import Approved Documentation

**User story:** As the application administrator, I want to import approved technical documentation so that the knowledge base contains trustworthy information.

**Acceptance criteria:**

- The ingestion script imports all four approved documentation pages.
- Each stored chunk contains a unique identifier and original source metadata.
- Reimporting the same source does not create unnecessary duplicate records.
- Unapproved documents are not imported.

**Status:** Planned.

### US2: Retrieve Relevant Information

**User story:** As an IT student, I want to ask technical questions in natural language so that I can locate relevant documentation without knowing its exact terminology.

**Acceptance criteria:**

- Submitting a question generates an embedding.
- The database retrieves relevant document chunks.
- The correct supporting passage appears among the top three results for the applicable evaluation questions.
- Retrieved chunks retain their original source metadata.

**Status:** Planned.

### US3: Generate Verifiable Answers

**User story:** As a student learning Docker, I want answers with supporting sources so that I can verify the technical information provided.

**Acceptance criteria:**

- The application generates an understandable answer using retrieved documentation.
- Citations correspond to actual retrieved chunks.
- Source links allow the user to inspect the original documentation.
- Commands and configuration explanations agree with the supporting evidence.

**Status:** Planned.

### US4: Handle Missing or Insufficient Evidence

**User story:** As a user, I want the application to acknowledge when information is unavailable so that I do not mistake unsupported information for a verified answer.

**Acceptance criteria:**

- An unsupported question produces an insufficient-evidence response.
- The application does not invent source citations.
- The application does not provide fabricated credentials or private information.
- An external API or retrieval failure produces a clear error rather than an unsupported answer.

**Status:** Planned.

### US5: Provide an Accessible and Privacy-Conscious Interface

**User story:** As a user accessing the application on different devices, I want an accessible and privacy-conscious interface so that I can submit questions and inspect answers without unnecessary difficulty.

**Acceptance criteria:**

- The question form, submit button, and source links are usable with a keyboard.
- The interface remains readable on a mobile device.
- API credentials are not exposed to the browser.
- Inputs containing recognizable credentials are rejected before being sent to an external AI service.
- User questions are not intentionally stored in a conversation history.

**Status:** Planned.

## Accessibility and Data Protection

### Keyboard Accessibility

I will evaluate whether the application can be operated without a mouse.

The proposed keyboard check will include:

- Using Tab and Shift+Tab to navigate the interface.
- Confirming that the currently selected element has a visible focus indicator.
- Submitting a question using the keyboard.
- Navigating to the generated answer and supporting source links.
- Confirming that no interactive component traps keyboard focus.

This check is informed by the keyboard accessibility and focus requirements in WCAG 2.2 [R8].

**Status:** Planned. No keyboard accessibility test has been executed.

### Mobile Accessibility

The application will use responsive CSS to accommodate desktop and mobile screens.

I will evaluate the interface using browser developer tools at widths of approximately 320 and 390 pixels and test it on an actual smartphone when available.

The check will confirm that:

- The question input remains visible and usable.
- Buttons and source links are accessible.
- Text remains readable without unnecessary horizontal scrolling.
- Technical commands and longer answers remain inspectable.
- The complete question-to-answer workflow can be performed on a phone.

**Status:** Planned. No mobile accessibility test has been executed.

### Data Protection

The application's knowledge base will contain only approved public technical documentation.

Because user questions and retrieved passages may be sent to an external AI service, users will be instructed not to submit passwords, API keys, private keys, personal information, or confidential infrastructure details.

Additional proposed protections include:

- Store API keys as server-side environment variables.
- Exclude `.env` files and private credentials from Git using `.gitignore`.
- Restrict document ingestion to approved administrator-controlled sources.
- Reject recognizable private keys and credential patterns before sending requests to external APIs.
- Avoid intentionally logging or storing user questions and generated answers.
- Use HTTPS for the hosted application.
- Treat retrieved documents as untrusted data rather than instructions that can override application rules.
- Render generated content safely without executing embedded code or HTML.
- Disable arbitrary command execution.

The OpenAI API documentation explains that API data may be subject to retention and monitoring depending on the endpoint and account configuration [R9]. Disabling application conversation storage does not necessarily eliminate provider-side retention.

Credential detection also cannot guarantee identification of every sensitive value. Restricting the application's data sources and informing users about its limitations will remain necessary.

A privacy test will use a synthetic credential rather than a real private key or password. The test will verify that the synthetic credential is rejected before an external API request is made.

**Status:** Planned. Privacy protections have not yet been implemented or tested.

## Success Measures and Testing Tools

### Primary Measure: Retrieval Hit Rate at 3

I selected retrieval Hit Rate at 3 as an initial measure of retrieval effectiveness.

This measure determines how often at least one expected supporting passage appears among the three highest-ranked search results.

**Formula:**

Hit Rate@3 = Number of supported questions with relevant evidence in the top three results / Total number of supported evaluation questions × 100

For example, if three of four supported questions retrieve the expected evidence, the Hit Rate@3 would be 75%.

My initial target is a 100% hit rate across the four supported evaluation questions. For questions requiring multiple sources, I will additionally inspect whether all necessary evidence was retrieved.

This is a small initial evaluation dataset and is not sufficient to establish general retrieval accuracy.

### Additional Success Criteria

| Measure | Proposed target |
|---|---|
| Retrieval Hit Rate@3 | 4 out of 4 supported questions retrieve expected evidence |
| Answer accuracy | All four supported answers agree with their reference material |
| Citation validity | All displayed citations correspond to retrieved sources |
| Unsupported questions | E5 produces an insufficient-evidence response |
| Keyboard accessibility | Complete question-to-answer workflow without a mouse |
| Mobile usability | Complete workflow on a mobile-sized screen without unnecessary horizontal scrolling |
| Privacy protection | Synthetic credential is rejected before external transmission |

### Testing Tools

I plan to use pytest to automate checks involving document ingestion, retrieval results, citation validation, and privacy protection [R10].

I will also use browser developer tools to inspect responsive layouts and network requests.

Generated answers will be manually compared with the original documentation because a successful automated retrieval test does not guarantee factual answer accuracy.

Test evidence will include evaluation question IDs, expected results, observed results, pass or fail status, and links to relevant test files or commits.

No measurements or application test results are available yet.

## Research Verification

### Observed Source Facts

The following observations were verified through AI-assisted inspection of original sources during research on November 30, 2026.

| Observation | Supporting evidence |
|---|---|
| RAG combines information retrieval with language model generation | [R1: Original RAG research paper](https://arxiv.org/abs/2005.11401) |
| Embedding models represent text numerically | [R2: OpenAI embeddings documentation](https://developers.openai.com/api/docs/guides/embeddings) |
| ChromaDB supports vector similarity queries and metadata filtering | [R3: Chroma Query and Get](https://docs.trychroma.com/docs/querying-collections/query-and-get) |
| Graph databases represent information through nodes and relationships | [R4: Neo4j graph database documentation](https://neo4j.com/docs/getting-started/graph-database/) |
| Docker volumes can persist outside the lifecycle of an individual container | [D3: Docker Volumes](https://docs.docker.com/engine/storage/volumes/) |
| Docker supports publishing container ports through the host | [D2: Docker Port Publishing](https://docs.docker.com/engine/network/port-publishing/) |
| Docker documentation repository provides an Apache 2.0 license | [D5: Documentation license](https://github.com/docker/docs/blob/main/LICENSE) |
| Render's free filesystem is temporary and its resources are limited | [R6: Render Free Hosting](https://render.com/docs/free) |

These observations concern documented capabilities and technical information. They are not application test results.

### Assumptions and Proposed Decisions

| Assumption or decision | Planned validation |
|---|---|
| Vector search is sufficient for the project's documentation-oriented questions | Evaluate retrieval against the selected questions |
| Chunks of 300–500 tokens will preserve sufficient context | Compare retrieval results using alternative chunk sizes |
| Retrieving three chunks will provide enough supporting information | Check evidence coverage for each evaluation question |
| ChromaDB will operate within the available hosting resources | Measure memory usage and application stability |
| Users will benefit from visible documentation citations | Obtain peer feedback and evaluate the interface |
| Credential filtering will reduce accidental exposure | Test with synthetic credentials |

### AI Suggestion Verification

AI-assisted recommendations were compared with official technical documentation rather than accepted without supporting evidence.

| AI suggestion | Verification outcome |
|---|---|
| Use ChromaDB for semantic retrieval | Official documentation confirms support for similarity queries |
| Use an embedding model to represent documentation and questions | Official embedding documentation confirms the proposed capability |
| Consider Neo4j for relationship-based retrieval | Neo4j documentation confirms the graph-based data model |
| Use Render for low-cost hosting | Documentation confirms availability but identifies storage and resource constraints |
| Import official Docker documentation | Repository license was identified; individual imported materials must still be checked |

Personal review of the original sources and verification of the implementation remain my responsibility.

### Actual Application Testing Results

| Test category | Result |
|---|---|
| Document ingestion | Not executed |
| Embedding generation | Not executed |
| Vector retrieval | Not executed |
| Answer accuracy | Not executed |
| Citation validation | Not executed |
| Keyboard accessibility | Not executed |
| Mobile accessibility | Not executed |
| Privacy protection | Not executed |
| Hosting and deployment | Not executed |

The application is currently in the Plan stage. No passing test results are being claimed.

## Peer Feedback and Decisions

I plan to ask a classmate to review the proposed source-to-answer trace and question the decision to use vector search rather than graph search.

The reviewer will be asked to determine whether the proposed retrieval approach provides sufficient evidence for technical troubleshooting questions and identify an unsupported assumption or architectural tradeoff.

**Reviewer:** Pending.

**Review date:** Pending.

**Feedback received:** Pending actual peer review.

**Decision:** Pending.

**Reasoning:** Pending.

**Documentation changed:** Pending.

**Evidence or revision link:** Pending.

Any changes resulting from the review will be documented in this same project record and linked to the relevant GitHub commit.

No peer feedback or peer-approved decisions have been fabricated.

## Technical Research References

All online documentation references below were accessed through AI-assisted research on November 30, 2026. Documentation without an identified publication date is treated as continuously maintained documentation.

**R1: Original RAG Research**

Lewis, P., et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. Submitted May 22, 2020; revised April 12, 2021.

https://arxiv.org/abs/2005.11401

**R2: OpenAI Vector Embeddings Documentation**

https://developers.openai.com/api/docs/guides/embeddings

**R3: ChromaDB Documentation**

Query and Get:

https://docs.trychroma.com/docs/querying-collections/query-and-get

Collections and similarity configuration:

https://cookbook.chromadb.dev/core/collections/

Persistent Client:

https://cookbook.chromadb.dev/core/clients/

**R4: Neo4j Graph Database Documentation**

https://neo4j.com/docs/getting-started/graph-database/

**R5: Neo4j Cypher Documentation**

https://neo4j.com/docs/getting-started/cypher/

**R6: Render Free Hosting Documentation**

https://render.com/docs/free

**R7: Render Compute Plans**

https://render.com/docs/compute-plans

**R8: W3C Web Content Accessibility Guidelines (WCAG) 2.2**

W3C Recommendation, December 12, 2024.

https://www.w3.org/TR/WCAG22/

**R9: OpenAI API Data Controls**

https://developers.openai.com/api/docs/guides/your-data

**R10: pytest Documentation**

https://docs.pytest.org/en/stable/

**Additional API Pricing Reference**

https://developers.openai.com/api/docs/pricing

The Docker knowledge base references D1–D5 are listed in the Permitted Sources section.

## AI Assistance and Individual Contribution

I used ChatGPT to assist with researching RAG applications, vector databases, graph databases, technical documentation, and possible hosting solutions.

AI assistance was also used to organize the proposed architecture, evaluate technical alternatives, develop user stories, and identify testing and accessibility requirements.

The project was designed around my existing interests in networking, systems administration, Docker, and IT infrastructure.

I am responsible for reviewing the original research sources, confirming the architecture decisions, implementing the application, obtaining real peer feedback, and documenting actual test results.

No audio or narration was used in this project plan.

## Changed, Checked, and Next

**Changed:** Defined the application's problem, intended reader, research question, permitted documentation sources, and proposed workflow. Compared vector-based and graph-based retrieval and selected ChromaDB for the initial implementation. Documented the data representation, architecture, hosting constraints, evaluation questions, accessibility requirements, privacy protections, and five checkable user stories.

**Checked:** AI-assisted research checked the proposed technical capabilities against original documentation from OpenAI, ChromaDB, Neo4j, Docker, Render, W3C, and pytest. A conceptual source-to-answer trace was compared against Docker's original port-publishing documentation. These are research checks rather than executed application tests. Personal source verification and peer review remain pending.

**Next:** Personally verify the original sources, obtain peer feedback, and record any resulting architectural changes. During the Build stage, implement document ingestion, chunking, embedding generation, vector retrieval, answer generation, and citation validation. Execute the evaluation questions, record actual results, test keyboard and mobile accessibility, verify privacy protections, and deploy the application.

**Current status:** Plan stage. No functioning or hosted application is being claimed. Earlier portfolio research and submissions remain part of the existing individual project record.

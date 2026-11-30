# Contribution: Create an Acknowledgements Section for the README

- Path: `beat-2-contribution/contribution-story.md`

**Contribution Number:** [1]
**Student:** Sahiti Hibane
**GitHub Username:** goodCodeForGood
**Issue:** https://github.com/InsightSoftwareConsortium/ITK/issues/454
**Pull Request:** https://github.com/goodCodeForGood/ITK/pull/1

## Toolkit

The tools used during this contribution included ChatGPT and GitHub. ChatGPT helped with understanding the issue, drafting the documentation changes, and preparing the pull request description. GitHub was used to inspect the repository, edit the README, create a branch, and submit the pull request.

**Unit 5: Selecting a documentation issue**

I selected ITK issue #454, which requested a dedicated Acknowledgements section in the README. I reviewed the issue discussion and the existing README to understand what information was already present and what the requested addition should accomplish. I did not use the issue-scout tool, so I cannot report an automated scout verdict. In retrospect, using the scout would have provided an additional way to evaluate the issue before selecting it.

**Unit 6: Contribution communication and repository context**

I used ChatGPT to help understand the repository's documentation and prepare clear contribution language. GitHub provided the issue discussion and repository context needed to understand the contribution. I have not recorded enough information about my Unit 6 voice guard and repository-memory work to make claims about their results or difficulties.

**Unit 7: Preparing and submitting the documentation change**

I used GitHub's web editor to modify README.md in my fork. I created a separate branch named docs/add-acknowledgements and submitted a pull request targeting the main branch. The resulting change added nine lines without deleting existing content. I have not recorded the results of my Unit 7 ship-gate or gate-manifest checks, so I cannot claim that those checks were completed.

**Unit 8: Pull request monitoring**

I have opened my pull request and confirmed that it is open against the main branch of my fork. I have not yet installed or run the Unit 8 PR monitor, and I have not written its playbook. Therefore, no monitor-generated draft or recommendation has been reviewed or acted upon yet.

## Why I Chose This Issue

I chose issue #454 in the InsightSoftwareConsortium/ITK repository. The issue requested a dedicated Acknowledgements section in the project's README to recognize organizations and funding sources that supported ITK development over the years.

I was interested in this issue because it was a documentation-focused contribution that allowed me to work with an established open-source project without needing to modify its underlying C++ algorithms. The issue was also labeled Good First Issue, making it a reasonable starting point for learning how to contribute to a large open-source repository.

I reviewed the existing README and the discussion attached to the issue. The README already discussed NumFOCUS sponsorship, project governance, and professional services, but the requested issue called for a dedicated section recognizing the broader organizations and individuals who contributed to ITK. I used ChatGPT to help understand the requested change and prepare the documentation. I did not use my issue scout, so I cannot evaluate its performance on this search.

I also commented on issue #454 to express my interest in working on it. The issue discussion is available at the link below.

Issue and claim discussion: https://github.com/InsightSoftwareConsortium/ITK/issues/454

**Toolkit**

- Tool: ChatGPT and GitHub. I used ChatGPT to understand the issue and plan the documentation change, and GitHub to inspect the issue and README.
- What it produced: A proposed Acknowledgements section and a clearer understanding of the organizations and contributors to recognize.
- Difficulties: I did not use the issue-scout tool, so I did not have an automated evaluation of the issue.
- What changed: I proceeded with a documentation-focused contribution and used the existing README and issue discussion as context.
Understanding the Issue

**Problem Description**

Issue #454 requested a dedicated Acknowledgements section in the ITK README. The goal was to recognize organizations, funding sources, and contributors that supported the development of the Insight Toolkit over the years.

Although the README already mentioned NumFOCUS sponsorship and ITK governance, it did not have the dedicated acknowledgements section requested by the issue.

**Expected Behavior**

The README should include a clearly labeled Acknowledgements section that recognizes the organizations and individuals who have supported ITK development.

The section should fit naturally into the existing README without removing or disrupting existing information.

**Current Behavior**

Before my proposed change, the README included information about NumFOCUS sponsorship, project governance, copyright, and professional services. However, it did not contain the dedicated Acknowledgements section requested in issue #454.

**Affected Components**

README.md in the root of the ITK repository.
The project's documentation and contributor recognition information.

**Toolkit**

- Tool: ChatGPT and GitHub.
- What it produced: An understanding of the difference between the existing sponsorship information and the requested dedicated acknowledgements section.
- Difficulties: The README already contained related information, so the new section needed to complement existing content rather than repeat the entire Supporting ITK section.
- What changed: I added a separate section recognizing project sponsorship, governance, organizational support, and community contributions.
Reproduction Process

--
## Reproduction Process

**Environment Setup**

This was a documentation-only contribution, so reproducing a software bug or building the C++ toolkit was not necessary.

My environment was macOS. I used GitHub's web interface to access the repository and edit the README. I did not perform a local ITK build or configure a C++ development environment for this change.

**Steps to Reproduce**

Open the official ITK repository: https://github.com/InsightSoftwareConsortium/ITK
Open the README.md file in the root directory.
Inspect the existing sections about copyright, NumFOCUS sponsorship, and professional services.
Compare the README with issue #454.
Observe that a dedicated Acknowledgements section was requested.

**Reproduction Evidence**

**Commit showing reproduction:** https://github.com/goodCodeForGood/ITK/commit/1d4fb31
Pull request containing the change: https://github.com/goodCodeForGood/ITK/pull/1
**Screenshots/logs:** No separate screenshots or local logs were recorded as the issue was mainly documentation additions.
**My findings:** The issue concerned missing documentation rather than incorrect software behavior. The README already acknowledged some project support, but the requested dedicated section was not present.

**Toolkit**

- Tool: macOS, GitHub web editor, and ChatGPT.
- What it produced: An inspection of the existing README and identification of the missing documentation section.
- Difficulties: There was no runtime bug to reproduce because the issue involved documentation.
- What changed: I used the existing README structure as the basis for the documentation update instead of attempting an unnecessary software build.

---

## Solution Approach

**Analysis**

The issue was primarily about making recognition of ITK's supporting organizations and contributors more visible.

The existing README contained information about NumFOCUS and the project's governance, but this information was distributed across other sections. A dedicated Acknowledgements section would provide readers with one clear place to understand the organizations and community behind the project.

**Proposed Solution**

I added an Acknowledgements section to the root README.md.

The new section:

Recognizes the contributions and support of organizations and individuals.
Acknowledges NumFOCUS for fiscal sponsorship.
Recognizes the Insight Software Consortium for governance and continued project support.
Thanks Kitware, Inc., the National Library of Medicine, and community contributors.

The change was deliberately limited to documentation. I did not modify application code, algorithms, APIs, or existing software functionality.

**Implementation Plan**

- 1. Inspect the existing README and identify where the new section should appear.
Draft an Acknowledgements section that fits the existing documentation.
- 2. Add the section after the existing Supporting ITK information and before Professional Services.
- 3. Review the resulting change through GitHub's pull request interface.
Submit the change for maintainer review.

**Toolkit**

- Tool: ChatGPT and GitHub.
- What it produced: The wording for the new Acknowledgements section and a documentation change in README.md.
- Difficulties: The wording needed to recognize supporting organizations without unnecessarily repeating the existing sponsorship information.
- What changed: I kept the implementation limited to a nine-line addition in README.md.

---

## Testing Strategy

Since this contribution only changes documentation, no new automated software tests were necessary.

The observable checks for this contribution were:

Verify that README.md contains the new Acknowledgements heading.
Verify that the section appears between the existing Supporting ITK information and Professional Services.
Verify that the new text recognizes NumFOCUS, the Insight Software Consortium, Kitware, the National Library of Medicine, and community contributors.
Inspect the GitHub pull request diff to confirm that the change only adds documentation.

The GitHub pull request shows nine additions and zero deletions in README.md.

No local test suite or ITK build was run. No automated test results are being claimed.

**Toolkit**

- Tool: GitHub pull request diff and ChatGPT.
- What it produced: A visible documentation diff showing nine added lines and no removed lines.
- Difficulties: Automated software tests would not directly validate the quality or accuracy of a README-only change.
- What changed: I focused on reviewing the actual documentation diff rather than claiming that software tests had been performed.

## Implementation Notes

November 2026

Selected issue #454 in the ITK repository, which requested a dedicated Acknowledgements section in the README.

November 2026

Reviewed the existing README and the issue discussion to understand the requested change. Used ChatGPT to help prepare the documentation wording.

November 2026

Used GitHub's web editor to add the Acknowledgements section to README.md in my fork.

November 2026

Created the docs/add-acknowledgements branch and committed the documentation update.

November 2026

Opened pull request #1 from my fork against the main branch. The pull request contains one commit and changes only README.md.

November 2026

Confirmed that the pull request remained open and that no maintainer review had been received at the time of checking.

**Toolkit**

- Tool: GitHub and ChatGPT.
- What it produced: A committed README change and an open pull request against the main branch of the fork.
- Difficulties: I initially needed to understand the difference between submitting changes to my fork and opening a pull request for review. I also needed to ensure the pull request used the correct base and comparison branches.
- What changed: I used a separate feature branch and confirmed that the PR targeted main rather than attempting to commit directly to the original repository.

---

## Pull Request

**PR Link:** https://github.com/goodCodeForGood/ITK/pull/1

**PR Description:**

DOC: Add acknowledgements section to README

Adds a dedicated Acknowledgements section to the ITK README.

Changes:

Recognizes project sponsorship and governance.
Acknowledges project contributors and supporters.
Improves visibility of the organizations supporting ITK development.

Closes Issue #454

**Maintainer Feedback:**

No maintainer feedback or review has been received yet.
No requested changes have been received, so there has been no reviewer feedback to address.

**Status:** Awaiting review.

The pull request is open in my fork and proposes merging one commit from docs/add-acknowledgements into main.

**Toolkit**

- Tool: GitHub and ChatGPT.
- What it produced: An open pull request with one commit and a documentation-only change to README.md.
- Difficulties: Understanding the fork-and-pull-request workflow and selecting the correct target branch initially required additional attention.
- What changed: I confirmed that the PR targets the main branch and that the source branch contains my documentation change. The Unit 8 PR monitor has not yet been run.

---

## Learnings and Reflections

**Technical Skills Gained**

Through this contribution, I gained experience with several parts of the open-source contribution process.

I learned how to:

Navigate an established GitHub repository.
Understand an issue and translate its requirements into a documentation change.
Edit a README through GitHub's web editor.
Work with a fork of an upstream repository.
Create and use a separate feature branch.
Open a pull request targeting the main branch.
Write a pull request description that explains the change and references the related issue.

I also learned that even a small documentation contribution requires understanding the existing structure and conventions of the project.

**Challenges Overcome**

One of my main challenges was understanding how forks and pull requests work. Initially, I was unsure whether I should edit the original repository or my fork. I learned that contributors generally make changes in their own forks and then submit pull requests to the original repository for review.

Another challenge was selecting the correct base and comparison branches. I confirmed that my pull request should merge my docs/add-acknowledgements branch into main.

I also used ChatGPT to help understand the issue and draft the documentation. However, I learned that AI-generated wording still needs to be checked against the actual repository and the requirements of the issue.

**What I'd Do Differently Next Time**

Next time, I would make better use of the project's contribution tools before starting implementation. I would use the issue scout to evaluate candidate issues, maintain better notes about the tools used throughout each unit, and record links to important comments and commits as they happen.

I would also review the repository's contributing guidelines earlier, establish my development workflow before making changes, and complete the PR monitoring process rather than waiting until the end of the assignment.

Most importantly, I would document each stage of the contribution as I work so that I have accurate evidence of decisions, difficulties, and improvements.

---

## Resources Used
ITK Issue #454: Create an Acknowledgements section for the README
ITK Official Repository
My Pull Request #1
My README commit
ITK Contributing Guidelines
ITK README
ITK: Enabling Reproducible Research and Open Science

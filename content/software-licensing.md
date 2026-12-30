# Software licensing in practice

```{objectives}
- Know what happens if you publish code without a license
- Tell the three families of open-source licenses apart
- Add a license to your own repository
```

```{discussion} Limitations and context of this lesson

This lesson is practical educational material for researchers and research software engineers. It is **not formal legal advice**.

* **Countries differ:** EU directives set only minimum requirements in some areas. Member States implement them differently and may add national rules not covered here. For example, some Member States let university researchers retain ownership of the programs they write, instead of applying the employer rule in Art. 2(3) of Directive 2009/24/EC.
* **Institutions differ:** Employment contracts, grant agreements, and university policies heavily influence who owns software and how it can be licensed.
* **Scope:** This lesson covers only the general principles of open-source reuse, copyright scope, and software adaptation.

**When to ask for legal advice:** The background knowledge you gain from this lesson will help you spot when to contact your institution's legal services. It will also help you ask more detailed and to-the-point questions when you do.

References for further reading:

* [EU Directive 2009/24/EC on the legal protection of computer programs](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32009L0024)
* [Compendium of U.S. Copyright Office Practices (3rd Ed.), Chapter 700, Section 721: Computer Programs](https://www.copyright.gov/comp3/)
* [Chinese Regulations on Computer Software Protection (search for "计算机软件保护条例")](https://xzfg.moj.gov.cn/)
* [Joinup Licensing Assistant (JLA)](https://interoperable-europe.ec.europa.eu/collection/eupl/solution/licensing-assistant/find-and-compare-software-licenses)
* [FSFE REUSE Initiative](https://reuse.software/)
* [Research Software Alliance Policy Directory](https://www.researchsoft.org/software-policies/)
```

In this lesson, we learn why it is important to include a license, why
the right license matters, and how to mix and match code from different
sources without breaking the law.

There are three parts to this lesson. We only cover the first one here:

1. **Software licensing in practice (this lesson):** the minimum you need to license your code and reuse code from others.
2. **[Choosing a software license](software-licensing-choosing.md) (focusing on Joinup Licensing Assistant - JLA):** what copyright protects, and which license fits your situation, with nine worked scenarios.
3. **[Applying a license and checking compliance](software-licensing-compliance.md) (technical implementation and checks):** how to mark your files, and how to check your licenses automatically.


```{raw} html
<style>
table.wrap-table td, table.wrap-table th { white-space: normal !important; }
</style>
```

## What is a software license?

**Code without a license is "All Rights Reserved".** Others may not copy, change, or
share it, even if it is publicly available online. A license is how the copyright holder gives
that permission, and on what terms.

**Open-source licenses** let anyone use, change, and share the code. Almost
all of them ask people to keep your copyright notice. They come in three families. The
one you choose for your code decides how others may distribute it as part of their product:

```{mermaid}
%%{init: {'themeVariables': { 'edgeLabelBackground': '#faf5ff', 'fontSize': '16px' }, 'flowchart': { 'rankSpacing': 28, 'nodeSpacing': 30 }}}%%

flowchart TB

  A["<b>My code</b>"] -->|"no license"| B["<b>All Rights Reserved</b><br/>Nobody may run,<br/>copy or modify it"]
  A -->|"I attach an<br/>open-source license"| C["✅ <b>Others may run and<br/>modify it for own use</b>"]
  C --> Q{"When others<br/>distribute my code,<br/>my choice decides:"}

  Q --> D["<b>If I chose permissive</b><br/><i>MIT, Apache-2.0</i><br/>━━━━━━━━<br/>Others may distribute it<br/>inside a product that is<br/><b>closed source</b>"]
  Q --> W["<b>If I chose weak copyleft</b><br/><i>LGPL, MPL-2.0</i><br/>━━━━━━━━<br/>Others may distribute it<br/>inside a product that is<br/><b>closed source</b>, but<br/>my part stays <b>open</b>"]
  Q --> E["<b>If I chose copyleft</b><br/><i>GPL-3.0, EUPL-1.2</i><br/>━━━━━━━━<br/>Others may distribute it<br/>inside a product only if<br/>that is <b>open source</b> too"]

   classDef green fill:#e6ffe6,stroke:#2b8a3e,stroke-width:2px,color:#1b4332;
   classDef amber fill:#fff3bf,stroke:#f08c00,stroke-width:2px,color:#5c3c00;
   classDef yellow fill:#fff9db,stroke:#f59f00,stroke-width:2px,color:#5c3c00;
   classDef dashed_red fill:#ffe3e3,stroke:#adb5bd,stroke-width:2px,stroke-dasharray: 5 5,color:#000000;
   classDef white fill:#f8f9fa,stroke:#adb5bd,stroke-width:2px,color:#212529;

   class D green;
   class W amber;
   class E yellow;
   class B dashed_red;
   class A,C,Q white;
```

Four rules of thumb:

* **Commercial does not mean closed source.** Every open-source license lets companies use and sell your code. The families differ in whether they must also share the source code.
* **Copyleft only applies when you share the code.** Running modified GPL code on your own machine or cluster creates no obligations. With AGPL and EUPL, letting others use it online, for example through a web service, can count as sharing too.
* **"Weak" copyleft still has conditions.** If you ship an LGPL library with a closed-source product, users must still be able to modify and debug that library.
* **Copyleft licenses often don't mix.** Code under two different copyleft licenses may not be combinable.

None of the families is better than the others. They fit different goals.


## Five steps to license your code

### Step 1: Check that you are allowed to decide

If you wrote the code at work, your employer often holds the rights, even though you
are the author. The rules can be different for research and academic staff, for
engineering staff (including research software engineers), and for students. They also
differ between countries and institutions. Look up your institution's policy on software
or intellectual property, and check which group you belong to. Many institutions allow
open-source release.

**Decide early: before you publish, and ideally before you start coding.** Check with your
employer and get permission to release the code as open source while the project is
still small. It becomes more complicated later:

* When others contribute, you need their agreement to choose or change the license.
* When you add libraries or copy in code, their licenses can limit your choice.

### Step 2: Did you include anything that belongs to others?

Go through the project and look for code that came from somewhere else:

```{table}
:class: wrap-table

| You have... | What to do |
| :--- | :--- |
| Only your own code, plus libraries that users install themselves | Go to step 3. If a library is GPL, see [Scenario 5](#scenario-5) first |
| Code copied from a project under MIT, BSD, or Apache-2.0 | Keep its copyright notice and license text, then go to step 3 |
| Code copied from a GPL or EUPL project | **Stop.** It affects your choice: see [Scenario 4](#scenario-4) |
| Code copied from Stack Overflow | Credit it with a link. For more than a few simple lines, see [Scenario 4](#scenario-4) |
| Code copied from a project with no license | **Do not use it.** Ask the author, or find an alternative |
| Code that was fully or partly generated by AI | Check that it contains no verbatim code from others: see [Scenario 8](#scenario-8) |
```

### Step 3: Pick a license

If your group, institution, or funder already recommends one, use that. Otherwise,
start from what you want to happen:

```{table}
:class: wrap-table

| You want... | Choose | Full name |
| :--- | :--- | :--- |
| Anyone to be able to use it, including in closed-source products | `MIT`, or<br>`Apache-2.0` if patents could matter | MIT License<br>Apache License 2.0 |
| Everyone who shares an improved version to share their changes too | `GPL-3.0` or<br>`EUPL-1.2` | GNU General Public License v3.0<br>European Union Public License 1.2 |
| Changes to your library to stay open, while any program may use it | `LGPL-3.0` or<br>`MPL-2.0` | GNU Lesser General Public License v3.0<br>Mozilla Public License 2.0 |
```

Use a standard license and do not change its wording.

### Step 4: Add the license to your repository

Put the full text of the license in a file called `LICENSE`, in the top folder of your
repository. You can copy the text from [spdx.org/licenses](https://spdx.org/licenses/).
This works wherever your code is stored.

GitHub and GitLab also have templates for common licenses, so that you do not have to
copy the text yourself:

```{table}
:class: wrap-table

| | GitHub | GitLab |
| :--- | :--- | :--- |
| 1. Create a file | **Add file**, then **Create new file** | The plus icon (**+**), then **New file** |
| 2. Name it | `LICENSE` | `LICENSE` |
| 3. Open the templates | **Choose a license template** | **Apply a template** |
| 4. Select your license | Pick it from the list | Pick it from the list, or type part of its full name in **Filter** |
| 5. Save it | **Review and submit**, then **Commit changes** | **Commit changes** |
```

**Check the name in the copyright line before you save.** Some licenses, such as MIT, have
a line for the year and the copyright holder. The template may fill in your own name, but
the holder may be your institution (see step 1). If so, change the name.

**Good habit:** files are often copied without the rest of the project. Add two lines at
the top of your main files, so that the license travels with them:

```python
# SPDX-FileCopyrightText: 2026 Author Name <author@institute.eu>
# SPDX-License-Identifier: MIT
```

Replace the year, the name, and `MIT` with your own. For more information, see
[Applying a license and checking compliance](software-licensing-compliance.md), which
explains these tags and how to check them automatically.

### Step 5: Check it, and keep it true

Check that your platform recognizes the license. GitHub shows its name on the main page
of the repository. GitLab shows it when you open the `LICENSE` file.

Go back to step 2 whenever you add code that someone else, or an AI tool, wrote.


## Exercise

````{exercise} Licensing-1: Add a license to a repository (10 min)
Use a repository of your own, or create an empty one for practice.

1. Go through steps 1 to 3 for your project. Did you have to stop anywhere?
2. Add the license by following step 4.
3. Does your platform recognize the license (step 5)?

```{solution}
You should see the name of the license, for example "MIT License". If you do not, check
that the file is called `LICENSE`, that it is in the top folder, and that the license
text has not been changed.

If you had to stop in step 1 or 2, you have found the question to solve before you
publish. That is a good result: it is much easier to fix now than after others have
started to use the code.
```
````


## Do I need to read more?

**Probably not**, if you got through step 2 without being sent to a scenario, and none
of these fits you.

**Yes, if you code with AI:**

* I use AI to assist my coding: [Scenario 8](#scenario-8)
* I generate code with AI: [Scenario 8](#scenario-8)
* I have AI agents that maintain a code base for me: [Scenario 8](#scenario-8), and [automatic license checks](software-licensing-compliance.md), since you may not see every change yourself

**Yes, if you share more than source code:**

* I publish container images: [Scenario 7](#scenario-7)
* I share datasets or trained models: [Scenario 9](#scenario-9)

Terms are explained in the [glossary](software-licensing-glossary.md).

```{keypoints}
- No license means nobody else may use your code.
- Check who holds the rights, and choose a license before you publish.
- Know where your code came from, including code written by AI tools.
- Pick a standard license that fits your goal, and put it in a file called `LICENSE`.
```

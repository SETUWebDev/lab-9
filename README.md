# Lab Sheet 9: Forms & semantic HTML

A short lab: three exercises that test Section 10 (semantic HTML, accessible forms, regex patterns with friendly error messages), and an extension that adds an accessible contact form to your own Introduce yourself site.

Hand in by committing and pushing every exercise to this repository, which already holds the starter files.

The full brief, with live previews and automatic checks for every exercise, is in **Lab 9** on the course site (Section 10).

> **Due date to be confirmed.**
>
> **Comments (header and body) should be included in all files.**
>
> **Declare any AI use: an AI: line in every commit message, and AI-DISCLOSURE.md filled in (see Using AI).**

## Your progress

Tick each one off as you commit it (edit this README on github.com, or in VS Code).

- [ ] Exercise 1: Fix an inaccessible page (`E1.html`)
- [ ] Exercise 2: An accessible booking form (`E2.html`)
- [ ] Exercise 3: Patterns and custom messages (`E3.html`)
- [ ] Extension 4: A contact form on your own site (the `E4` folder)
- [ ] `AI-DISCLOSURE.md` filled in, and an `AI:` line in every commit message

## Exercise 1: Fix an inaccessible page

E1.html is a page for the college library. It looks fine, but it fails an accessibility check in six ways.

- [ ] Add lang="en" to the html element.
- [ ] Replace the divs with header, nav (labelled "Main"), main and footer. Keep the class names.
- [ ] Make the page title an h1 and the two section titles h2s.
- [ ] Give the photo a short, useful alt.
- [ ] Rewrite the "click here" link so the link text says where it goes.
- [ ] Replace the "Renew" div with a real `<button type="button">`.

**Commit as:** `E1.html`

## Exercise 2: An accessible booking form

E2.html is a form to book a study room. It has no labels and the wrong input types.

- [ ] Give every input and the select a visible `<label>` connected with for and id.
- [ ] Use type="email" and type="date", and add autocomplete="name" and autocomplete="email".
- [ ] Make name, email and date required, and say "(required)" in their labels.
- [ ] Group the room-size radio buttons in a fieldset with a legend, each radio inside its own label.
- [ ] Style the form: font: inherit on all controls, a min-height of 44px on the inputs, select and button, and a clear :focus-visible outline.

**Commit as:** `E2.html`

## Exercise 3: Patterns and custom messages

E3.html is a form to order a replacement student card. Add a regex pattern to each field and replace the browser's messages with your own.

- [ ] Student number: a letter then 8 digits, e.g. C00123456. Required.
- [ ] Module code: 4 capital letters then 4 digits, e.g. PROG1234. Required.
- [ ] Eircode: e.g. R93 X2E1, with the space optional. Required.
- [ ] College email: one or more letters, digits, full stops or hyphens, then @setu.ie. Remember to write the full stop in setu.ie as \. and a hyphen inside [ ] as \-.
- [ ] Give each field a message in the page saying what's expected, with an example. Link it with aria-describedby.
- [ ] Hide the messages and show each one with .field:has(input:user-invalid) .error. Give invalid inputs a red border with :user-invalid.

**Commit as:** `E3.html`

## Extension 4: A contact form on your own site

Copy your Introduce yourself site into the E4 folder of this repository, then make it semantic and add a contact page.

- [ ] Check every page has lang, one h1, headings that don't skip levels, and header, nav, main and footer landmarks.
- [ ] Add contact.html with a form: name, email, a subject select, a message textarea, a fieldset of radio buttons (e.g. how you'd like a reply) and a submit button. Every control needs a label and the right autocomplete.
- [ ] Add at least one regex pattern (e.g. a student number or phone number) with a message in the page that gives an example.
- [ ] Style the form: font: inherit, 44px targets, a clear :focus-visible ring, and errors shown with :user-invalid.
- [ ] Test it with only the keyboard, then with a screen reader (NVDA, Narrator or VoiceOver). Write three sentences in a comment at the top of contact.html about what you found and fixed.
- [ ] Run Lighthouse and fix everything under Accessibility.

**Commit in:** the `E4` folder

## Handing it in: commit and push

There's no saving to a share drive. **Your work is handed in when you push it to this repository.** Whatever is here at the deadline is what gets marked.

1. **Accept the invitation** from GitHub (check your email) so you can push to this repository.
2. **Clone** it to your computer:
   - **VS Code:** *Source Control* → *Clone Repository* → paste this repository's address.
   - **GitHub Desktop:** *File* → *Clone repository*.
   - **Command line:** `git clone <this repository's address>`
3. Work in the cloned folder: edit the starter files that are already here (`E1.html`, `E2.html` …). Open them in **Chrome** to check them. The same exercises are on the course site, with live previews and automatic checks: copy your finished code back into these files.
4. **Commit** each time you finish an exercise, with a short message saying what you did, e.g. "Finish exercise 2", and a last line saying whether you used AI (see *Using AI* below). Little and often is best: your commit history shows how you built your work.
5. **Push** your commits to GitHub. Check on github.com that your latest work is there.

Commits pushed after the deadline aren't marked.

## Using AI

AI is allowed in this module, but you must declare it, **as you go** and **at the end**. Together they keep a history of how you worked.

- **Every commit message ends with a line starting `AI:`** that says whether and how you used AI for that work:

  ```
  Finish exercise 2

  AI: ChatGPT explained :nth-child; I wrote the selectors myself
  ```

  or simply `AI: none`. In **VS Code**, press Enter for a new line in the commit message box. In **GitHub Desktop**, put it in *Description*. On the **command line**: `git commit -m "Finish exercise 2" -m "AI: none"`.
- **Pasting in code from AI?** Commit it unchanged first (`AI: pasted from Copilot`), then commit your own changes, so the difference between the two commits shows exactly what you changed.
- **Before the deadline, fill in [`AI-DISCLOSURE.md`](AI-DISCLOSURE.md)**: whether you used AI, where, your prompts or share links, the code you got, how you changed it, and what you learned. Commit it with your work.

## Feedback

After marking, your mark and feedback appear in this repository as `FEEDBACK.md`.

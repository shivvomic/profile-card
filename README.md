# Shivam Singh Profile Card

A responsive personal profile card built as a single, standalone HTML file.

## Live demo

[https://YOUR-USERNAME.github.io/profile-card/](https://YOUR-USERNAME.github.io/profile-card/)

## Features

- Light and dark theme toggle that saves the selected theme and follows the system preference until a choice is saved.
- Copy Email button with a success or failure toast message.
- GitHub and LinkedIn profile links.(Note LinkedId may not be visible due to privacy setting )
- Responsive single-column mobile layout and two-column desktop layout.

## How to use it

No installation or build step is needed.

- Double-click `index.html` to open the page in a browser, or open the project in VS Code and use the Live Server extension.
- Use the sun/moon button in the card’s top corner to change the theme. The selection is remembered after refresh.
- Edit `index.html` to change the name, role, skills, email address, or social-link URLs. The relevant text and links are grouped in the card’s HTML section.

## Built with Codex

The complete page was generated and then improved through conversations with OpenAI Codex. Codex helped create the layout, styling, accessibility details, responsive behavior, and small interaction features while keeping the project in one readable HTML file.

## Prompt history

1. ### Prompt 1

    ````text
    Hey, I need your help with a small assignment for a job application. I have to build a personal profile card webpage, and I'll have to explain the code to the interviewers later, so please keep it simple and easy to read. No fancy tricks.\
    \
    Put everything in one file called index.html in this folder, with the CSS and JavaScript inside the same file. Don't use any frameworks or outside libraries. I want to be able to just double-click the file and have it open.\
    \
    The card should show my name, Shivam Singh, my role, Software Engineer, and three skills: C++, Node.js and React. Show the skills as small rounded badges. Add a short two-line bio under the role, something friendly and confident without sounding too polished. For the profile picture, don't use an image file. Just make a round avatar with my initials "SS" on a nice gradient.\
    \
    I need a light and dark mode button in the top right corner. When I click it, the colors should change smoothly, and the icon should switch between a sun and a moon. Please use CSS variables for the colors so it's easy to follow. It should also remember what I picked after I refresh the page. If I haven't picked anything yet, go with whatever my device is set to.\
    \
    For the extra feature, add a "Copy Email" button that copies shivam@example.com to the clipboard. After I click it, show a small message at the bottom saying "Email copied!" that fades away after a couple of seconds. If copying doesn't work in some browser, it shouldn't break the page.\
    \
    It has to look good on phones and desktop. Think of a card in the middle of the screen, around 420px wide, with rounded corners and a soft shadow. At 320px width there should be no sideways scrolling, and the text should be easy to read in both modes. Make the buttons big enough to tap comfortably, and give them a clear hover and focus look. I should also be able to use everything with just the keyboard.\
    \
    Please add short comments in the code explaining what each part does, and use clear names for classes and functions.\
    \
    Once you're done, check your own work for mistakes. Make sure the toggle works, the theme is still there after a reload, the copy button doesn't crash, and nothing sticks out on a small screen. Fix whatever you find. Then tell me how to open the file and what I should test myself.
    ````

    Codex created a self-contained `index.html` with the card, theme toggle, avatar, badges, responsive styles, and copy-email feature. It also checked the JavaScript syntax and listed manual tests.

2. ### Prompt 2

    ````sql
    ```sql
    I tested it and have a few small fixes, please do them all in one go and keep the code simple.

    1. In the copy button, check whether the copy actually worked. Only show "Email copied!" on success, and show "Couldn't copy, please try again" if it fails.
    2. Set the toast text each time it appears so screen readers announce it.
    3. Give the avatar role="img" and turn the skills into a proper list (ul/li) with the same look.
    4. Wrap the localStorage reads and writes in try/catch so the page still works if storage is blocked.
    5. Add two small icon links under the bio, GitHub and LinkedIn, using placeholder URLs that open in a new tab with rel="noopener noreferrer". Also add a gentle fade-in when the card first loads (and keep it off for reduced-motion users).

    Don't change the design or the colors. Tell me what you changed.
    ```
    ````

    Codex made the copy result explicit, improved the live toast announcement, and strengthened the semantic markup and storage handling. It also added accessible social icons and a reduced-motion-safe entrance animation.

3. ### Prompt 3

    ````vbnet
    ```vbnet
    The one problem is that on a big desktop screen the small card feels lost in the middle of an empty background. Please improve the full-screen look without breaking anything that already works. Keep everything in the same index.html.

    Here's what I'd like:

    1. Background: replace the flat colour with a soft gradient, and add two or three large blurred colour glows behind the card for depth. They should have their own colours for light and dark mode, and stay subtle so the text is still easy to read. Make them purely decorative and hidden from screen readers.

    2. Desktop layout: on wide screens (around 900px and up), make the card wider, up to about 860px, with two columns. The avatar, name and role go on the left. The bio, skills, social icons and Copy Email button go on the right. On tablets and phones it should go back to the current single-column layout, with the card still centred.

    3. Scaling: use clamp() for font sizes, padding and the avatar size so everything grows a little on large screens and shrinks nicely on small ones. It should still look right at 320px, 375px, 768px, 1280px and 1920px, with no sideways scrolling.

    4. Text: fix the bio line wrapping so there's no single orphan word on the last line, for example with text-wrap: balance and by removing the manual line break.

    5. Keep the theme toggle, the saved theme, the copy button with its toast, the focus styles and the reduced-motion handling working exactly as they do now. The toggle should stay in the top corner of the card on every screen size.

    When you're done, quickly check your own work: both themes, all the widths above, and keyboard navigation. Then tell me what changed and what I should test.
    ```
    ````

    Codex added theme-aware gradient glows and reorganized the card into a two-column desktop view from 900px upward. It retained the mobile layout and existing interactions while adding fluid sizing and balanced bio wrapping.

4. ### Prompt 4

    ````text
    Small update, please. The GitHub and LinkedIn icons under my bio currently point to the github.com and linkedin.com home pages. Please change them to my real profiles:\
    \
    GitHub: https\://github.com/shivvomic\
    LinkedIn: https\://www\.linkedin.com/in/shivam-singh-40600a344/\
    \
    Keep them opening in a new tab with rel="noopener noreferrer". Update the aria-labels to "Shivam Singh on GitHub" and "Shivam Singh on LinkedIn", and add a title attribute to each so a tooltip shows on hover.\
    \
    Don't change anything else in the design, the layout or the JavaScript. Just tell me which lines you changed.
    ````

    Codex replaced the placeholder social URLs with Shivam Singh’s profile URLs. It also updated the accessible labels and hover tooltips without changing the layout or JavaScript.

5. ### Prompt 5

    ````text
    Please add a README.md file in this project folder for my profile card project. It's for a hiring assignment, so I want it to look clear and honest.\
    \
    Include these sections:\
    \
    1\. Project title and a one-line description.\
    2\. Live demo link: https\://YOUR-USERNAME.github.io/profile-card/ (leave it as a placeholder if you don't know my username).\
    3\. Features: the light/dark toggle that saves my choice and follows the system theme, the Copy Email button with a toast message, the GitHub and LinkedIn links, and the responsive layout.\
    4\. How to use it: how to open index.html by double-clicking it or with Live Server in VS Code, how the theme toggle works, and how to change the name, role, skills, email and social links by editing index.html. Mention that no installation or build step is needed.\
    5\. How I built it with Codex: a short paragraph explaining that the whole page was generated and improved with OpenAI Codex.\
    6\. Prompt history: every prompt I sent in this Codex conversation, in order, copied exactly as I wrote it, each one followed by a short summary of what Codex did in response (two or three sentences, not the full reply). Use a numbered list with headings like "Prompt 1", "Prompt 2".\
    7\. Testing: what was checked, such as the toggle, reload persistence, the copy button, layouts from 320px to desktop in both themes, and keyboard navigation.\
    8\. Author: Shivam Singh, with my GitHub (https\://github.com/shivvomic) and LinkedIn (https\://www\.linkedin.com/in/shivam-singh-40600a344/) links.\
    \
    Only include prompts that are actually in this conversation. Don't invent or reword any of them. Use clean markdown with simple headings, and keep the tone natural. Don't change index.html.
    ````

    Codex created this README and left `index.html` unchanged. The README documents the project, usage, features, testing, authorship, and the conversation history.

## Testing

- Code review covered the light/dark toggle, saved-theme logic, Copy Email success/failure paths, and toast messages.
- Responsive rules were reviewed for layouts from 320px through desktop widths in both themes.
- Keyboard-focusable controls and visible focus styles were reviewed in the markup and CSS.
- Before submitting, manually test theme persistence after reload, email copying, each responsive width, and Tab/Enter keyboard navigation in a browser.

## Author

Shivam Singh — [GitHub](https://github.com/shivvomic) · [LinkedIn](https://www.linkedin.com/in/shivam-singh-40600a344/)

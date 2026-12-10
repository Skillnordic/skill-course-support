# Skill Course and Skill Portal

This repository holds the documentation, the terms of sale and the issue tracker for two Moodle plugins from Skill Nordic: **Skill Course** (`mod_skill`) and **Skill Portal** (`local_skillportal`). The code is not here. Both are sold through [Moodle Marketplace](https://marketplace.moodle.com), one by one. Each works without the other.

- **Report a fault or ask a question:** [Issues](https://github.com/Skillnordic/skill-course-support/issues), for both plugins. Say which plugin it is about.
- **Terms of sale:** [TERMS.md](TERMS.md), the same terms for both plugins.
- **Data processing agreement:** [data processing agreement](https://www.skillnordic.no/terms/data-processing-agreement/), for both plugins.

Skill Course is described first. [Skill Portal](#skill-portal) has its own section further down.

# Skill Course

Learning tools from Skill Nordic inside Moodle courses: conversation exercises with a voice, quizzes and learning games, simulators, a study companion that answers from the course, a course builder, and Skill blocks for the text editor. Sold through [Moodle Marketplace](https://marketplace.moodle.com).

## Requirements

- Moodle 4.5 to 5.3. Tested with PostgreSQL and MariaDB.
- A Skill Nordic subscription for the tools. Buy a plan in Moodle Marketplace. Without a subscription the plugin installs and works, and the free Skill blocks library is available.
- The Moodle server must reach `https://www.skillnordic.no` over HTTPS.

## Plans

All tools are included in every plan. The plans differ only in how many AI credits you get each month. AI use in every tool is drawn from one shared pool of credits. If you run out, you can buy extra credits in Moodle Marketplace. They last for the rest of the month.

| Plan | AI credits |
|---|---|
| Free trial | 300 AI credits (free trial account) |
| Plan S | 1,500 AI credits every month |
| Plan M | 3,000 AI credits every month |
| Plan L | 6,000 AI credits every month |
| Plan XL | 10,000 AI credits every month |
| Extra AI credits | 1,000 extra AI credits for the rest of the current month |

The prices are shown in Moodle Marketplace. For refunds, see point 7 in the [terms of sale](TERMS.md).

## Install

1. Download the zip file from Moodle Marketplace.
2. Go to *Site administration → Plugins → Install plugins*, and upload the zip file. Or unzip it, put the folder `skill` in `mod/`, and go to *Site administration → Notifications*.

## Connect to Skill Nordic

When you buy a plan in Moodle Marketplace, we create an account for your organisation and send an e-mail to the address you used. The e-mail has a link to create your password.

1. Log in to your account on www.skillnordic.no and open *Connect to Moodle*. It shows the server address and your connection key.
2. In Moodle, press *Connect to Skill*. Administrators see this button at the top of the Moodle pages until the site is connected, and on *Site administration → Plugins → Activity modules → Skill Course*. You can also enter the server address (`https://www.skillnordic.no/moodle`) and the key by hand on that settings page.
3. The settings page shows whether the connection works and which tools your organisation has.

## Using it

- **Teachers** add the activity *Skill Course* to a course and choose a tool and its content.
- **Students** use the tool inside Moodle. The result can give a grade and complete the activity.
- **Groups:** the report and the student lists follow separate and visible groups and groupings.
- **Course builder:** in an empty course, teachers who can edit the course see a short bar that opens the course builder. A finished course is brought back into Moodle, and can be updated later.
- **Skill blocks:** ready-made content blocks in the Moodle text editor.
- **Moodle app:** the activities also open in the Moodle app.

## When the subscription ends

The tools keep working for 14 days after the end of the last paid period. Then they are turned off. All content, grades and completion in Moodle stay.

## Your data

The plugin only sends what each tool needs: a pseudonymous user id (never the Moodle user id), the activity settings, the course text for tools that read the course, the student's voice and messages during a conversation exercise (deleted when the feedback is ready), and the teacher's e-mail when a teacher opens Skill Nordic tools from Moodle. Moodle's privacy registry lists the details. Subprocessors: Serve the World (servers in Norway), Anthropic (AI), ElevenLabs (voice), Hetzner (backup).

## Update

Download the new zip file from Moodle Marketplace and install it the same way. Your settings and content are kept.

# Skill Portal

Skill Portal shapes a Moodle site with what an organisation has made in Skill Nordic. It does not use AI and does not use AI credits.

- **The site from the site builder:** colours, fonts, logo, top menu, the home page, My courses, the course pages and the login page.
- **The teacher panel:** one page where teachers and leaders see which students need contact, what is waiting to be graded, and the classes they follow up.
- **The intranet** for staff: messages, yearly tasks, surveys, meetings, a handbook, documentation, and reports of deviations with follow-up.
- **Classrooms:** a class page for each class, with class courses and forums.
- **Workshop tools:** a link to presentations made in Skill Nordic.

## Requirements

- Moodle 4.5 to 5.3.
- A Skill Nordic subscription for Skill Portal. Buy it in Moodle Marketplace.
- Skill Course is not needed. Skill Portal has its own connection to Skill Nordic. If Skill Course is installed and connected, Skill Portal uses the same key, so you connect once.
- The Moodle server must reach `https://www.skillnordic.no` over HTTPS.

## Plan

There is one plan, and all parts are included. The first 14 days are a free trial. The price is shown in Moodle Marketplace. For refunds, see point 7 in the [terms of sale](TERMS.md).

## Install and connect

1. Download the zip file from Moodle Marketplace.
2. Go to *Site administration → Plugins → Install plugins*, and upload the zip file. Or unzip it, put the folder `skillportal` in `local/`, and go to *Site administration → Notifications*.
3. Press *Connect to Skill* on *Site administration → Plugins → Local plugins → Skill Portal*. Skip this if Skill Course is installed and connected.
4. Publish the site in the site builder in your account on www.skillnordic.no. Skill Portal fetches it within ten minutes, or at once with *Fetch now* on the settings page.

## When the subscription ends

The parts keep working for 14 days after the end of the last paid period or the free trial. Then they are turned off. Courses, users, enrolments and grades are never changed.

## Your data in Skill Portal

Skill Portal fetches the published site and the status of each part from Skill Nordic every ten minutes, and stores them in Moodle. It sends the address of the site, and which parts are in use. No data about users is sent, except when a user opens the site builder or the workshop tools: then the user's e-mail address and language go to Skill Nordic, so the user is signed in there. The teacher panel sends nothing about students. If an administrator connects the intranet to a Microsoft Teams channel, the title, the author's name and a short excerpt of new messages and meetings are sent to that channel. Moodle's privacy registry lists the details.

## Licence

Skill Course and Skill Portal are free software under the GNU General Public License, version 3 or later. © 2026 Skill Nordic AS.

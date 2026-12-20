[Bhavya Gupta](README.md) / [Résumé (PDF)](https://business.bhavyagupta.space/Bhavya_Gupta_Resume.pdf) / [Contact](https://business.bhavyagupta.space/)

# Project directory

Each project name opens the source. Demo links open the app or the part you can try publicly. Screenshots use sample data.

[Study tools](#study-tools) · [Web apps](#web-apps) · [Data and automation](#data-and-automation) · [Earlier versions](#earlier-versions) · [Community projects](#community-projects)

## Study tools

### From a practice problem to a plan

**[DSA Intelligencia](https://github.com/PRITHVIBO/Dsa_track_app)** · [Try the app](https://prithvibo.github.io/Dsa_track_app/) · [Screenshot](previews/dsa-intelligencia.webp)

Finding the right problem to revisit gets harder as the list grows. Filter 839 problems by pattern, compare two approaches and put a problem back in the review queue.

**[QueryQuest](https://github.com/PRITHVIBO/sql-tracker-app)** · [Try the app](https://prithvibo.github.io/sql-tracker-app/) · [Screenshot](previews/queryquest.webp)

SQL practice spans several sites. I brought 478 entries into one searchable library that links to the originals. Save queries and notes locally, then export them when switching browsers.

**[StackForge](https://github.com/PRITHVIBO/web-dev-tracker)** · [Screenshot](previews/stackforge.webp)

A reference repository and my own implementation can be easy to mix up. StackForge keeps the reference, my repository and the deployed site in separate fields alongside build notes.

**[CloudLab](https://github.com/PRITHVIBO/cloud-project-tracker)** · [Screenshot](previews/cloudlab.webp)

Getting an app running locally is only part of a deployment. CloudLab tracks the steps from reading the setup instructions to documenting hosting costs and security decisions.

**[DayPilot](https://github.com/PRITHVIBO/daypilot-main)** · [Sign in](https://projects.bhavyagupta.space/) · [Case study](writing/daypilot.md) · [Setup guide](https://github.com/PRITHVIBO/daypilot-main/blob/main/CONNECTED-DASHBOARD.md)

To plan across all four tools, I built a dashboard that combines optional progress summaries with tasks and GitHub activity. An offline queue keeps task edits until the connection returns.

## Web apps

### Helping students choose their next step

<p align="center">
  <a href="https://prithvibo.github.io/PUPIL-MERN/legacy-reference/pupil-html/"><img src="previews/pupil.webp" width="49%" alt="Explore PUPIL’s original HTML curriculum"></a>
  <a href="https://prithvibo.github.io/Tutify/"><img src="previews/tutify.webp" width="49%" alt="View Tutify’s landing page and tutoring features"></a>
</p>

- **[PUPIL](https://github.com/PRITHVIBO/PUPIL-MERN)** turns a collection of study links into six tracks with 36 modules. The [original HTML site](https://prithvibo.github.io/PUPIL-MERN/legacy-reference/pupil-html/) is public. The [feature map](https://github.com/PRITHVIBO/PUPIL-MERN/blob/main/docs/LEGACY_FEATURE_MAP.md) traces the move to React and the addition of a personal planner.
- **[Tutify](https://github.com/PRITHVIBO/Tutify)** connects a student’s subject choice to a tutor, a session request and feedback. The [public landing page](https://prithvibo.github.io/Tutify/) introduces the prototype. The [booking API](https://github.com/PRITHVIBO/Tutify/blob/main/api/book_session.php) shows the PHP implementation.
- **[TechForum](https://github.com/PRITHVIBO/DiscussionForum)** keeps answers beside the original question in searchable discussion threads. The [project report](https://github.com/PRITHVIBO/DiscussionForum/blob/main/Discussion_Forum_Report_v2.md) covers the PHP and MySQL design, replies and moderation.
- **[EDTEL](https://github.com/PRITHVIBO/EDTEL)** lets learners find their enrolled courses again on a personal dashboard. The [project guide (PDF)](https://github.com/PRITHVIBO/EDTEL/blob/main/docs/EDTEL_Project_Documentation.pdf) walks through enrollment, API requests, storage and testing.
- **[Info Media](https://github.com/PRITHVIBO/Prototype1)** is an educational media prototype in staging. [Development status](https://github.com/PRITHVIBO/Prototype1/blob/main/README.md)

### Carrying choices from one screen to the next

[![Accent International dental catalogue and quote request](previews/accent.webp)](https://accent-international.vercel.app/)

**[Accent International](https://github.com/PRITHVIBO/accent-international-site)** · [Browse the catalogue](https://accent-international.vercel.app/) · [Enquiry form code](https://github.com/PRITHVIBO/accent-international-site/blob/main/assets/js/app.js)

A dental student needs a kit. A lab needs specific materials. I designed the catalogue so a buyer can choose their role and add products directly to a quote request. Adding the same item twice keeps one copy in the message.

Two smaller apps explore how an interface can make changes visible immediately.

- **[FocusTodo](https://github.com/PRITHVIBO/react-todo-app)** uses React and browser storage to keep edits and completed tasks across reloads. [Try it](https://prithvibo.github.io/react-todo-app/) · [Screenshot](previews/focus-todo.webp)
- **[Expense Tracker](https://github.com/PRITHVIBO/expense-tracker)** updates income, expenses and the running balance as transactions change. [Try it](https://prithvibo.github.io/expense-tracker/) · [Screenshot](previews/expense-tracker.webp)

## Data and automation

- **[Telecom Churn Dashboard](https://github.com/PRITHVIBO/Telecom_Churn_Dashboard)** lets someone explore a model without running a notebook. Change a customer profile in Streamlit and compare churn estimates in the prediction history. [Training notebook](https://github.com/PRITHVIBO/Telecom_Churn_Dashboard/blob/main/Telecom_Churn_Training.ipynb)
- **[FoodExpress CI](https://github.com/PRITHVIBO/foodexpress-ci)** checks cart totals and discounts before packaging the Python code. The [Jenkins pipeline](https://github.com/PRITHVIBO/foodexpress-ci/blob/main/Jenkinsfile) runs [pytest checks](https://github.com/PRITHVIBO/foodexpress-ci/blob/main/test_cart.py) on each build.

I also keep smaller exercises in [C++](https://github.com/PRITHVIBO/CPP-Programming) and [Python](https://github.com/PRITHVIBO/Python-Programming), including [array operations](https://github.com/PRITHVIBO/CPP-Programming/blob/main/arropp.cpp) and [feature scaling](https://github.com/PRITHVIBO/Python-Programming/blob/main/Feature_Scaling.ipynb).

## Earlier versions

- DayPilot grew from [tasks and reminders](https://github.com/PRITHVIBO/daypilot) to [searchable work logs](https://github.com/PRITHVIBO/DayPilot-2.0) and then the [connected dashboard](https://github.com/PRITHVIBO/daypilot-main).
- [The team version of TechForum](https://github.com/PRITHVIBO/PROJECT-1) preserves our earlier work on discussion threads. The [current repository](https://github.com/PRITHVIBO/DiscussionForum) includes the detailed project report.

## Community projects

These are forks. The upstream teams maintain the demos.

- [EaseMotion CSS](https://github.com/PRITHVIBO/EaseMotion-css) · [Component gallery](https://saptarshi-coder.github.io/EaseMotion-css/demo.html) · [My merged contributions](README.md#open-source)
- [NexaSphere](https://github.com/PRITHVIBO/NexaSphere) · [Community site](https://nexasphere-glb.vercel.app/)

[Back to my profile](README.md) · [Technical writing](README.md#technical-writing)

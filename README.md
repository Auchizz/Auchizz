<img src="./highlands.svg" width="100%" alt="Auchithya Danoj — Full-stack development and test automation in Sri Lanka">

I study software engineering at **SLIIT in Sri Lanka**. I build web apps for campus life and write automated tests for Sinhala language tools. [Connect on LinkedIn ↗](https://www.linkedin.com/in/auchithya-danoj-3161873a0/)

<p>
  <a href="https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/blob/main/backend/src/main/java/com/smartcampus/controller/BookingController.java"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/java/java-original.svg" alt="Java · Booking controller" title="Java · Booking controller" height="32" width="32"></a>&nbsp;&nbsp;
  <a href="https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/blob/main/backend/src/main/java/com/smartcampus/controller/TicketController.java"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/spring/spring-original.svg" alt="Spring Boot · Ticket controller" title="Spring Boot · Ticket controller" height="32" width="32"></a>&nbsp;&nbsp;
  <a href="https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/blob/main/frontend/src/pages/BookingsPage.jsx"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/react/react-original.svg" alt="React · Booking form" title="React · Booking form" height="32" width="32"></a>&nbsp;&nbsp;
  <a href="https://github.com/Auchizz/ITPM_ASSIGNEMENT/blob/main/tests/singlish-to-sinhala.spec.js"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/javascript/javascript-original.svg" alt="JavaScript · Translation tests" title="JavaScript · Translation tests" height="32" width="32"></a>&nbsp;&nbsp;
  <a href="https://github.com/Auchizz/ITPM_ASSIGNEMENT/blob/main/tests/singlish-to-sinhala.spec.js#L404"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/playwright/playwright-original.svg" alt="Playwright · Clear input test" title="Playwright · Clear input test" height="32" width="32"></a>&nbsp;&nbsp;
  <a href="https://github.com/Auchizz/ITPM-Assignment-1/blob/main/test_automation.py"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/python/python-original.svg" alt="Python · Excel runner" title="Python · Excel runner" height="32" width="32"></a>&nbsp;&nbsp;
  <a href="https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/actions/workflows/ci.yml"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/githubactions/githubactions-original.svg" alt="GitHub Actions · CampusFlow builds" title="GitHub Actions · CampusFlow builds" height="32" width="32"></a>
</p>

### [CampusFlow](https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81) &nbsp; [![CampusFlow build and test status](https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/actions/workflows/ci.yml)

I contributed React pages and Spring Boot controllers for bookings and support tickets. If a student requests a 20-seat room for 30 people, the booking form flags the problem before submission.

[Form validation](https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/blob/main/frontend/src/pages/BookingsPage.jsx#L75) · [Booking API](https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/blob/main/backend/src/main/java/com/smartcampus/controller/BookingController.java) · [Ticket API](https://github.com/Auchizz/it3030-paf-2026-CampusFlow-81/blob/main/backend/src/main/java/com/smartcampus/controller/TicketController.java)

### Testing Singlish-to-Sinhala translation

`mama dhaen vaeda karanavaa.` → **මම දැන් වැඩ කරනවා.** (“I’m working now.”)

- **[Playwright suite](https://github.com/Auchizz/ITPM_ASSIGNEMENT/blob/main/tests/singlish-to-sinhala.spec.js#L46)** — I wrote 35 JavaScript tests covering everyday phrases, mixed-language input and what happens when a user clears the text.
- **[Excel test runner](https://github.com/Auchizz/ITPM-Assignment-1/blob/main/test_automation.py#L521)** — My Python script reads cases from Excel, runs them in Chromium with Playwright and writes the actual output and result back to the workbook using openpyxl.

<details>
<summary>How I test the Clear button</summary>

I enter `mama gedhara yanavaa`, wait for Sinhala text to appear, then click **Clear**. The test checks that the input is empty and the previous translation has disappeared from the page.

[Read the UI test](https://github.com/Auchizz/ITPM_ASSIGNEMENT/blob/main/tests/singlish-to-sinhala.spec.js#L404)

</details>

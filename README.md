# Hacking: a cybersecurity awareness website

A one-page educational website that explains what hacking is, the most common
attack techniques, and how individuals and organizations can defend against them.

**Live site:** https://rodionbm.github.io/hacking/

## What's on the page

- **What is hacking**: definition and how the modern threat landscape looks.
- **How does hacking work?**: common techniques explained in plain language:
  social engineering and phishing, password attacks (brute force, dictionary),
  malware, insecure Wi-Fi, backdoors and Trojans, email interception,
  keyloggers, and botnets / DDoS.
- **Defending against hackers**: strong passwords and authentication, security
  training, patch management, security AI and automation, threat detection and
  response, data security, and ethical hacking.
- **ECCC**: an overview of the European Cybersecurity Competence Centre.
- **About**: why the site was made.

## Features

- Single static page: plain HTML, CSS and JavaScript, no build step or dependencies.
- Dark "terminal" design: sticky navigation, full-screen hero, attack techniques
  and defenses shown as responsive card grids, and a side-by-side ECCC map.
  Works on phones, tablets and desktops.
- **Read Aloud** button that reads the page text using the browser's built-in
  Web Speech API (`speechSynthesis`), with pause and resume. The text is spoken
  sentence by sentence, so long pages are not cut off, and the button is hidden
  in browsers without speech support.
- Navigation bar and quick links that scroll smoothly to each section.
- Illustrated cards; all images are in [`images/`](images/).

## Run it locally

Clone the repository and open `index.html` in any modern browser:

```
git clone https://github.com/RodionBm/hacking.git
cd hacking
start index.html      # Windows. On macOS use `open`, on Linux `xdg-open`.
```

## Project structure

```
index.html   page content, styles and Read Aloud script
images/      illustrations and background images
```

## Sources

The content is based on these cybersecurity resources, cited on the page:

1. Fortinet: [What is hacking?](https://www.fortinet.com/resources/cyberglossary/what-is-hacking)
2. Kaspersky: [What is hacking and how to prevent it](https://www.kaspersky.com/resource-center/definitions/what-is-hacking)
3. IBM: [What is cyber hacking?](https://www.ibm.com/think/topics/cyber-hacking)
4. Wikipedia: [European Cybersecurity Competence Centre](https://en.wikipedia.org/wiki/European_Cybersecurity_Competence_Centre)

## About

Made by a cybersecurity enthusiast, not a professional, to share what I've
learned and help people protect themselves online. The site is for education
and awareness only.

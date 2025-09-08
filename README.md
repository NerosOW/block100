<p align="center">
<img src="https://user-images.githubusercontent.com/91664985/138204882-91148e1a-36af-4ac4-a395-f17233b6cbb8.png" width="200" height="200" />
</p>


   Intercept100

Intercept100 is a Safari browser extension built for iOS 15 / iPadOS 15. It blocks malicious in-page app redirects and removes deceptive ads that attempt to track or steer users into apps. It also detects pages that hide long-form content behind app-redirect tricks and automatically expands the full text to improve the browsing experience and protect user privacy.

⸻

Key features
	•	Block in-page app redirects that attempt to open native apps.
	•	Remove intrusive or misleading ads that attempt to induce app downloads or tracking.
	•	Automatically expand long-form content hidden by redirect scripts so users can read the full article in the browser.
	•	Modular site- and app-specific rules so maintainers can add or update protections without changing core logic.

⸻

Requirements
	•	Xcode (to open and run the Safari Web Extension App project)
	•	iOS 15 / iPadOS 15 target (project is developed for Safari on iOS/iPadOS)

⸻

Quick start — install and run
	1.	Open Xcode and create a new Safari Extension App project (or open the supplied Xcode project if available).
	2.	In the created project, locate the Safari Web Extension subfolder (the extension bundle). Replace the Resources folder in that extension with the Resources folder from this repository.
	3.	Build and run the project from Xcode on a device or simulator.
	4.	Open Safari and enable the extension in Safari’s Extensions settings (or follow Xcode prompts to load the extension for debugging). Visit target sites to verify blocking, ad removal, and automatic content expansion.

⸻

Project structure (important folders)

		Resources/
		├─ jumpapp/         # Rules for preventing app redirects
		│  ├─ <app-folder>/ # Each app redirect has its own folder
		│  │  └─ script.js  # JS that blocks or neutralizes the app redirect
		│  └─ ...
		├─ domain/          # Site-specific rules for removing ads and expanding content
		│  ├─ example.com/
		│  │  ├─ call.js    # Ad-removal code for example.com
		│  │  ├─ read.js    # Auto-expand/read-full-article code for example.com
		│  │  └─ example.com.md  # (optional) human-readable site notes / name
		│  ├─ domain.js     # Mapping of site keys → match rules (see explanation below)
		│  └─ ...
		├─ content.js       # Injects site/app scripts into page context as needed
		├─ background.js    # Background logic, message routing, and runtime config
		└─ ...

What each part does
	•	Resources/jumpapp — Contains one folder per app-type redirect. Add or edit files here to neutralize app-open attempts originating from specific scripts or domains. content.js chooses which script to inject based on the page domain and runtime checks.
	•	Resources/domain — Per-site folders named after the matched domain (like news.example.com or example.com). Each folder may include:
	•	call.js: code to remove ads and UI elements used for forced app prompts.
	•	read.js: code that expands or restores hidden/obfuscated long-form content when the site tries to hide it behind a redirect/overlay.
	•	*.md: optional human-readable notes (site name, observations, changelog).
	•	Resources/domain/domain.js — Central list of supported sites and the URL-matching rules used by content.js and background.js. Keys correspond to the folder names under Resources/domain. Update this file to add or change matching rules when adding a new site folder.

⸻

How to add support for a new site or app
	1.	Add the site folder
	•	Create Resources/domain/<your-domain>/.
	•	Add call.js (ad-removal) and/or read.js (expand content). Add a <your-domain>.md file for notes if desired.
	2.	Register the site
	•	Add a mapping entry to Resources/domain/domain.js that links the site URL pattern(s) to the folder name. The key must match the folder name.
	3.	Add app-redirect protections (optional)
	•	If the site uses an app redirect or a mobile-app scheme, create or update the corresponding folder in Resources/jumpapp/ with a blocking script.
	4.	Update runtime files if required
	•	If you created new behavior that needs special runtime handling, update content.js and/or background.js to load/inject the new scripts. Keep changes minimal and document them in a comment.
	5.	Test
	•	Run the extension from Xcode and test the site in Safari. Use debug logging to inspect DOM interactions and confirm that the script executed as expected.

⸻

Development and debugging tips
	•	Use console.log() inside your call.js / read.js scripts during development to trace execution. Open Safari Web Inspector (or device console via Xcode) to view logs.
	•	If a script doesn’t run:
	•	Confirm the domain matching entry in domain.js matches the URL you are testing.
	•	Verify content.js is set to inject the script for that domain.
	•	Clear Safari cache / website data if stale content is interfering.
	•	Keep DOM queries and selectors resilient (use querySelector with fallbacks) since sites change frequently.
	•	Document site-specific quirks inside the site folder’s *.md for future maintainers.

⸻

Contributing

We welcome contributions of new site rules, fixes, and improvements.

Recommended contribution workflow:
	1.	Fork the repository on GitHub.
	2.	Clone your fork locally:

	git clone https://github.com/your-username/intercept100.git
	cd intercept100

3.	Create a feature branch

		git checkout -b feat/add-example-com


4.	Implement changes: add folder(s) under Resources/domain/ or Resources/jumpapp/, update domain.js as needed, and run local tests.
	5.	Commit with a clear message describing the change and why it was made:

		git add .
		git commit -m "Add support for example.com: auto-expand and ad removal"


	6.	Push your branch and open a Pull Request against the upstream repository. In the PR description include:
	•	What the change does
	•	Test steps and test results
	•	Any limitations or follow-up tasks
	7.	Issue reporting: If you find a site that behaves badly, please open an Issue with the URL, symptoms, and any console output.

Consider adding a small test case or a short recording (screenshots or logs) to speed review.

⸻

Community & support

If you have feature suggestions, bug reports, or questions, please open an Issue on the repository. Provide:
	•	The URL of the affected page
	•	A description of what happens (expected vs actual)
	•	Any console logs or screenshots helpful for reproducing the issue

⸻

Code of conduct

Please follow respectful, constructive behavior when interacting in issues and pull requests. Keep discussions focused on technical problems and solutions.

⸻

License & copyright

Copyright (c) 2021–2028 UU Momentum Network Technology Co., Ltd. All rights reserved.

This project is licensed under the GNU General Public License version 2 (GPLv2). You may not use this file except in compliance with the License. The full license is available at:

https://www.gnu.org/licenses/gpl-2.0.html

Disclaimer: Unless required by law or agreed to in writing, the software is provided “AS IS,” without warranties or conditions of any kind. See the GPLv2 for specific terms and limitations.

⸻

Extras you may find useful
	•	Consider a CHANGELOG.md to track site updates and rule changes.
	•	Add a templates/ folder with PR and issue templates to standardize contributions.
	•	An automated test harness (scripted headless-browser checks) can help ensure site rules keep working as pages evolve.

If you’d like, I can convert this into a concise README.md file ready to drop into your repo or produce example domain.js and site rule templates to speed contributions.
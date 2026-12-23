# The CodeFather

**Advanced Cardiovascular Life Support (ACLS) megacode simulator**

*Inspired by real incidents over two decades, grounded in scientific evidence.*

**Version:** 0.8.1 · **Build:** 23 December 2026  
**Developed by:** Prof. Jyotirmay Kirtania  
Department of Anaesthesiology, Critical Care & Pain  
MPMMCC & HBCH (Tata Memorial Centre), Varanasi, India  
**Licence:** GNU General Public License v3.0 or later (GPL-3.0-or-later)

## About

The CodeFather is a free, standalone, browser-based educational simulator for adult resuscitation and peri-arrest crisis management. It places the learner in the role of a code-team leader, responsible for interpreting live monitor signals, delegating tasks, investigating reversible causes, selecting interventions and reassessing the evolving virtual patient.

The simulator draws on the 2025 American Heart Association (AHA) Guidelines for Cardiopulmonary Resuscitation and Emergency Cardiovascular Care (CPR and ECC), as identified in the application's source. It also offers an alternative departmental scoring protocol.

The emphasis is on **recognition, reasoning, timing, teamwork, appropriate action, reassessment and debriefing**, rather than memorising a fixed sequence of answers.

The CodeFather is intended for anaesthesiology, critical care, emergency medicine and other healthcare trainees and qualified professionals, as well as faculty conducting supervised simulation-based teaching.

> **Educational use only.** All patients, findings and interventions are simulated. This software is not a medical device, clinical decision-support system, substitute for current clinical guidance, or official AHA certification course. Its scores are educational measures and do not independently establish clinical competency.

## Features at a glance

- **600 clinical scenarios:** 74 experience-inspired cases (C01–C74) and 526 catalogue-generated cases (G001–G526).
- **Nine clinical settings:** out-of-hospital, emergency department, operating room and perioperative, catheterisation and electrophysiology laboratory, imaging and procedure suites, intensive care, PACU/ward/hospital, pregnancy and peripartum, and trauma.
- **Three learning modes:** Practice, Exam and Sandbox.
- **Interactive virtual code team:** four team members with task delegation, delays, spoken read-backs and completion reports; additional obstetric assistance where applicable.
- **Dynamic patient monitor:** ECG, oxygen saturation and plethysmography, arterial pressure when applicable, non-invasive blood pressure, waveform capnography and temperature.
- **Virtual rescue equipment:** manual biphasic defibrillator, AED mode, synchronised cardioversion, transcutaneous pacing, airway and ventilation controls, vascular access and medication console.
- **Diagnostic workup:** history, bedside examination, blood gas and electrolytes, point-of-care ultrasound findings, 12-lead ECG and other bedside investigations.
- **Cause-specific interventions, peri-arrest and post-resuscitation scenarios:** including deteriorating, re-arresting and deliberately non-recoverable virtual patients.
- **Rhythm library:** 48 waveform examples and variants, with rhythm interpretation criteria and a self-test quiz.
- **Automated debriefing:** performance score, critical errors, omissions, consequences, time-stamped actions and teaching points.
- **Local records and exports:** CSV reports, JSON debrief copying and scenario catalogue export.
- **Offline operation:** one self-contained HTML file with embedded fonts, sound, synthetic voices and simulation code.

## Getting started

### System requirements

- A modern JavaScript-enabled web browser. Desktop Google Chrome is recommended.
- A laptop or desktop computer for the most comfortable workstation experience; a larger tablet is also practical. The layout adapts to smaller screens, although the monitor and controls may stack vertically.
- A mouse, trackpad or touchscreen. A physical keyboard is helpful for rapid commands.
- Speakers or headphones for team voices and monitor audio (optional).

No installation, account, server, database or permanent internet connection is required for the standalone application. The HTML file is approximately 23 MB because it includes embedded media and other assets.

### Open the application

1. Download the HTML application file from the repository or its release assets. If viewing source on GitHub, download the actual HTML file rather than the repository's code-view page.
2. Save it to a convenient folder on your device.
3. Open the file in Chrome. Double-clicking the downloaded file will normally launch your default browser; alternatively, right-click and choose **Open with → Google Chrome**.
4. On the opening screen, choose **Play**, **Play without sound** or **Skip**.
5. Enter a candidate name, CC number or roll number, if you want the debrief associated with a specific learner.
6. Select the learning mode and scoring standard.
7. Select a case, or choose **Random case**, read its introductory information and click **Begin**.

The application can be run entirely offline once the file has been downloaded. For an optional web-hosted deployment, the standalone file can also be served as a static HTML page.

## Help: choosing a case

The home screen displays the scenario catalogue. Each case card identifies the case, virtual patient's demographic information, setting and relevant tags.

Use the filters to narrow the catalogue by:

| Filter | Purpose |
| --- | --- |
| All causes | Explore scenarios by reversible cause (the Hs and Ts). |
| All types | Find shockable, non-shockable, peri-arrest, no-ROSC or combined-cause cases. |
| All locations | Select one of the nine clinical settings. |
| All sources | Distinguish experience-inspired cases from catalogue-generated cases. |
| All patient groups | Explore standard, unwitnessed, obese, frail elderly, pregnant, re-arrest, no-ROSC or pre-existing airway cases. |
| Search | Find relevant cases using keywords. |

Select **Show more** to display additional matching cases. **Catalogue CSV** downloads the currently filtered catalogue, including case descriptions and teaching points.

**Random case** draws from the full case collection, not just the visible filtered list. Its introductory screen withholds the case title, although the setting and presenting information are still provided. Random selection may include cases in which return of spontaneous circulation (ROSC) is not possible.

For assessment, faculty can assign a case identifier rather than allowing candidates to choose their own cases.

## Learning modes

| Mode | Behaviour | Recommended educational use |
| --- | --- | --- |
| **Practice** | Live feedback, contextual hints and a newly randomised course on each run. Completed debriefs are recorded. | Guided learning and independent rehearsal. |
| **Exam** | No hints or live performance verdicts; a fixed seeded course for a given case. Full feedback is available at the end. Completed debriefs are recorded. | Structured, faculty-supervised assessment and repeatable exercises. |
| **Sandbox** | Explore alternative action sequences and observe the simulated consequences. Completed attempts are not saved in the records list. | Experimentation, demonstrations and discussion of model behaviour. |

### Scoring standard

Choose the standard before beginning a case:

- **AHA 2025 strict** — the default, using the application's interpretation of the 2025 AHA framework.
- **Department protocol (MPMMCC & HBCH)** — applies the alternate departmental assessment logic implemented in this build.

Use the same version, mode, case and scoring standard when comparing learner performance. The departmental option should be understood in its local educational context; selecting a standard does not confer official certification.

## Help: the simulation workstation

You are the team leader. The virtual patient, monitor and team respond to the commands you issue. The application models elapsed time, availability of team members, equipment states, completion delays and consequences of selected actions.

### Monitor, team and clock

The monitor presents live synthetic waveforms and numerical observations. Some measurements appear only after the relevant virtual monitoring has been established; a dashed or blank reading is not necessarily a software fault.

The team display shows the patient, team members, equipment and task activity. Listen to the team's read-back and completion report, or follow the written timeline if using the application without sound.

The top bar shows case time and, when applicable, arrest time or ROSC information. Use **Pause** and **Resume** to control the simulation clock. The **Fast-forward ×8** control accelerates uninterrupted simulated compressions until the current cycle ends. It is not a general skip-to-outcome command.

### Action console

The seven tabs organise the virtual commands by task.

| Tab | What it contains |
| --- | --- |
| **1 — BLS / CPR** | Initial assessment, team activation, compression commands, rhythm checks, compressor rotation and rhythm declaration. |
| **2 — Defib / pace** | Manual/AED modes, pad attachment, device settings, charge and discharge commands, safety-clear commands and pacing controls. |
| **3 — Airway** | Oxygen delivery, bag-mask ventilation, advanced airway options, waveform capnography, ventilation-rate and oxygen-concentration controls. |
| **4 — Access & drugs** | IV/IO access, arterial monitoring, route selection, flush setting, medications and fluids grouped by purpose. |
| **5 — H&T workup** | History, examination, investigations, POCUS, ECG, temperature, glucose and declaration of suspected reversible causes. Requested findings appear in this tab as they become available. |
| **6 — Procedures** | Additional cause-specific virtual procedures, airway rescue, equipment-related interventions and specialist assistance. |
| **7 — Post-ROSC** | Virtual stabilisation, investigations, ongoing management and transfer commands after recovery of circulation. |

Select an action by clicking or tapping its button. Where provided, enter or select the relevant virtual device settings, route or option first.

Some controls are intentionally disabled when their prerequisites are not met. During a simulated rhythm-check pause, a dedicated panel exposes frequently used actions and the hands-off timer. The console switches to **Post-ROSC** when the simulator reports ROSC.

### Findings and feedback

- Open **H&T workup** to request investigations and read their results.
- Use the cause declaration checkboxes to communicate your working diagnosis to the simulation.
- Review the **Timeline** to see actions, their completion, team messages and feedback.
- In Practice or Sandbox, use **What now?** for contextual guidance. Exam mode hides hints and immediate performance verdicts.

The interface does not prescribe a universal sequence of actions. The appropriate response depends on the virtual case and its evolving state.

## Keyboard shortcuts

Shortcuts are available during a running case, subject to the same action availability rules as the on-screen buttons. They may be inactive while a text field or modal dialogue has focus.

| Key | Virtual command | Key | Virtual command |
| --- | --- | --- | --- |
| R | Check responsiveness | H | Call for help |
| K | Check breathing and pulse | C | Start/resume CPR |
| X | Pause for rhythm check | V | Change compressor |
| F | Fast-forward | P | Attach pads |
| J | Charge | L | Clear |
| O | Clear and move oxygen away | S | Deliver virtual shock |
| D | Disarm | B | Bag-mask |
| G | Supraglottic airway | T | Intubate |
| W | Capnography | I | Peripheral IV |
| N | Humeral IO | E | Epinephrine command |
| A | Amiodarone command | Y | History |
| Q | Examination | Z | Blood gas |
| U | Lung/IVC/FAST POCUS | 8 | Subxiphoid POCUS |
| 1–7 | Select console tab | M | Toggle sound |
| 0 | Pause alarm audio | ? | Open keyboard help |

The keyboard shortcuts issue commands only inside the virtual environment. Refer to the in-app **Keys** panel for the exact command labels in your build.

## Audio and voices

- **Sound:** toggle audio on or off.
- **Volume & voices:** independently adjust pulse beep, alarm/defibrillator sounds and team voices; change the voice assigned to individual virtual team members.
- **Pause alarms:** temporarily silence alarm audio for two minutes; the on-screen alarm remains visible.
- Team voices are synthetic. They are not recordings of the people whose names appear in the simulator.

If audio is unavailable, the written timeline and visual monitor remain usable. Browser autoplay restrictions can require a click or tap before sound is enabled.

## Completing a case and reviewing performance

When the virtual patient reaches a suitable ending state, **End case → debrief** becomes available. Some scenarios end automatically. The simulator also contains a **Consider termination** dialogue for appropriate virtual scenarios; its outcome is assessed within the software.

The configured pass rule is:

> **Score of at least 84% AND no critical errors.**

This is the application's own educational scoring rule, not an external certification threshold.

The debrief contains:

- Overall score and pass/fail result.
- Final simulated outcome: ROSC, stabilisation, termination or no ROSC.
- Critical errors and omitted actions.
- Case duration and relevant quality/timing metrics, including chest compression fraction, longest pause, time to CPR and first shock, where applicable.
- Itemised score sheet.
- Chronological action log, feedback and modelled consequences.
- Case-specific teaching points.
- Case identifier, scoring standard, learning mode and simulation seed.

A no-ROSC case is not necessarily a failed attempt. Some virtual patients are deliberately non-recoverable; the assessment reflects the learner's process rather than requiring a successful physiological outcome.

### Debrief controls

| Control | Purpose |
| --- | --- |
| **Run again** | Reopen the same case using the selected learning mode. |
| **Continue: scenario evolves** | Open a linked follow-on scenario when one exists. |
| **Copy CSV** | Copy the detailed timeline and score sheet to the clipboard. |
| **Copy JSON** | Copy the structured debrief, including detailed events and metrics. |
| **Download CSV** | Save the individual debrief as a CSV file. |
| **All cases** | Return to the scenario catalogue. |

Export the debrief before leaving if you require a durable record.

## ECG rhythm library

Select **Rhythm library** on the home screen to practise rhythm recognition independently of a case.

1. Choose a rhythm from the list.
2. Observe the live synthetic ECG waveform.
3. Review its four interpretation categories: rate, rhythm, P waves and PR/QRS.
4. Select **Quiz me** to identify randomly presented waveforms from multiple-choice answers.
5. Review the feedback and select **Next rhythm** to continue.

The 48 entries include rhythm variants and different rates, not 48 wholly distinct rhythm diagnoses. Waveforms are produced by the original parametric ECG engine and are not clinical ECG recordings.

## Candidate records and privacy

Select **Records** on the home screen to review completed Practice and Exam attempts. Sandbox attempts are not recorded.

The record list includes the candidate identifier, case, date, mode, outcome, score and result. Open **Debrief** to revisit an individual attempt.

- **Copy all as CSV** or **Download CSV** exports the summary of saved attempts.
- **Clear records** deletes all saved debriefs from the current browser after confirmation.
- Records are stored in browser local storage, not in a central server or cloud database managed by the application.
- The application retains up to 60 recent debriefs, subject to available browser storage; it falls back to a smaller list if storage capacity is exceeded.
- Clearing browser/site data, changing browser or device, using private browsing, or opening the application from a different location/origin may affect record availability.

Use a non-identifying candidate code where practical, especially on shared computers. Do not enter real patient identifiers or confidential patient information. Export assessment records to an appropriate institutionally approved location and remove them from shared devices when no longer needed. Do not publish candidate records to the public GitHub repository.

## Suggestions for faculty

- Begin with a selected Practice case and a facilitated discussion.
- Use the rhythm library for independent recognition exercises.
- Use Sandbox to compare alternative simulated strategies and reveal the consequences of actions.
- For structured assessment, assign the case ID, software version, Exam mode and scoring standard in advance.
- Use the same configuration for comparable attempts, and retain exported debriefs.
- Review the critical-error list, timing, omitted actions and case-specific teaching points with the learner rather than relying on the total percentage alone.
- Combine simulation results with supervised clinical skills assessment and independent faculty judgement.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The browser shows HTML source instead of the simulator. | Download the actual HTML file and open it in a browser, rather than viewing the GitHub source page. |
| The opening film seems slow. | Choose **Skip**. The simulation itself does not require the opening film. |
| No audio or voices. | Select **Play** or enable **Sound**; adjust **Volume & voices** and check the browser/device volume. A click may be necessary to enable audio. |
| A measurement is blank. | Check whether its virtual sensor or monitoring device has been established and whether the measurement is available in the current case state. |
| A command is disabled. | Check the case phase, virtual equipment state and whether the team member or command is available. |
| The clock is paused. | Select **Resume** on the top bar. |
| I cannot find a case. | Clear the filters and search text; use **Show more** if necessary. |
| Hints are missing. | Check whether you selected Exam mode. |
| My attempt is not listed in Records. | Check the learning mode, whether the case was completed and whether local storage is available. Sandbox attempts are not saved. |
| Clipboard or CSV export is unavailable. | Try opening the downloaded file in Chrome and use the available download control. Check the browser's permissions and download folder. |
| The display feels crowded. | Use a larger display or landscape orientation and reduce browser zoom if appropriate. |

## Technical overview

The CodeFather is distributed as a self-contained HTML document containing CSS, JavaScript, embedded media, the scenario catalogue and the simulation engine. Its principal software components include:

- An original parametric ECG waveform generator.
- Authored case definitions and a seeded scenario catalogue generator.
- An event-driven virtual patient, equipment and team-task simulation.
- An assessment and debriefing subsystem.
- Canvas-based monitor rendering, synthetic audio and an interactive browser interface.
- Browser-local persistence and CSV/JSON export.

The application is designed for offline educational use; no backend service is needed. The full source is available in the HTML application. The physiological and pharmacological models are educational abstractions and do not reproduce every possible clinical response.

### Reporting issues and contributing

If you encounter a reproducible problem, use the repository's issue tracker (if enabled). Include the following information where appropriate:

- Application version/build and browser/operating system.
- Case ID, learning mode and scoring standard.
- Simulation seed from the debrief, if available.
- Exact sequence of commands and approximate simulation times.
- Expected and observed behaviour.
- A de-identified screenshot or debrief export, if useful.

For proposed source changes, preserve the offline architecture, distinguish software defects from changes in clinical assumptions, and verify the behaviour against relevant scenarios. Do not include patient or identifiable candidate data in public issues or contributions.

## Credits and licence

Copyright © 2026 Prof. Jyotirmay Kirtania,  
Department of Anaesthesiology, Critical Care & Pain,  
MPMMCC & HBCH, Varanasi, India.

The CodeFather is free software under the **[GNU General Public License, version 3 or any later version](https://www.gnu.org/licenses/gpl-3.0.html)**. It is distributed without warranty, including implied warranties of merchantability or fitness for a particular purpose.

- Clinical algorithm framework: 2025 AHA Guidelines for CPR and ECC, as identified in the application.
- ECG waveform generator: original parametric implementation.
- Team speech: synthetic speech generated using Kokoro-82M (Apache License 2.0).
- Embedded fonts: Cinzel, Barlow Condensed, IBM Plex Sans and IBM Plex Mono (SIL Open Font License 1.1).

The application is a separate educational project; no AHA affiliation, endorsement, accreditation or certification is claimed.

---

**Learn the rhythm. Lead the team. Understand the cause. Reflect on the response.**

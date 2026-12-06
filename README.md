# GlucoAware

**A context-aware diabetes supertool for older adults.**
Interactive prototype for *CS1352: Human-Centered Intelligent Systems Design*, Imam Mohammad Ibn Saud Islamic University, Fall 2026.

**Live demo:** https://abdulsalamalasmari.github.io/glucoaware/

![Scenario 1 screens](screenshots/scenario1-screens.png)

---

## The problem

Saudi Arabia has one of the highest rates of diabetes in the world: about 5.3 million adults lived with it in 2024. Many older adults with type 2 diabetes have the same two problems:

- They **miss or delay their tablets** when the day does not follow the clock, for example when guests visit, at prayer times or in Ramadan.
- They **don't notice falling blood sugar** in time. Older patients feel fewer warning signs, and fasting in Ramadan adds more risk.

Simple reminder apps ring at a fixed time. They don't know that lunch is late, that the user is in the mosque or that the user is fasting. Users learn to switch them off.

## The idea

GlucoAware connects a **CGM sensor**, a **smartwatch**, a **smart pillbox with a light ring** and a **simple phone app**. It senses the context (time, activity, location, people nearby and the glucose trend) and picks the right moment and the right level of interruption.

It is designed as a **supertool, not an agent**. The system senses, predicts and explains, and the user makes every important decision with **Accept, Modify or Reject**.

## Persona

**Abu Fahad (Saad Al-Qahtani), 64.** A retired teacher in Riyadh with type 2 diabetes. He fasts in Ramadan, has mild diabetic retinopathy and stiff fingers, and has medium-low comfort with technology. He wants to stay independent and understand his own readings.

## The two scenarios

| | Scenario 1: A late lunch with guests | Scenario 2: Falling sugar while fasting |
| --- | --- | --- |
| **Trigger** | Dose time passes and the pillbox stays closed | CGM reads 84 mg/dL and is falling fast |
| **Context** | Friday, at home, guests in the majlis | Ramadan, walking to the mosque, 2 h before iftar |
| **System response** | Amber light, then one gentle vibration with a reason | Strong vibration and a spoken alert with a reason |
| **User control** | Modify ("after lunch") by tap or palm gesture; Undo | "Show me", checks with his finger meter, then decides himself |
| **Uncertainty / override** | The pillbox can't confirm a tablet was taken, so it asks | He verifies before following the alert |

![Scenario 2 screens](screenshots/scenario2-screens.png)

## Features shown in the prototype

- **Intervention ladder:** silent logging, an ambient light, a gentle notification, then an interruptive alert, chosen by urgency, confidence and context.
- **Explanations on every card:** a one-line reason, evidence on request (a 2-hour glucose graph and the prediction confidence), and verification with the finger meter.
- **User control everywhere:** Accept, Modify and Reject in the same place on every device, plus Undo, "This is wrong" and "What GlucoAware has learned".
- **Interaction beyond the screen:** a tangible pillbox (opening the lid = Accept), a light ring, vibration patterns, spoken prompts, voice replies and a palm-cover gesture.
- **Honest uncertainty:** a "Low confidence" label, and the system asks instead of guessing.
- **Consent and privacy:** Ramadan mode is opt-in, sharing with family is off by default, it asks before sharing, location is coarse only, and audio is never recorded.
- **Failure recovery:** alerts move to the phone and pillbox if the watch isn't worn, and important decisions are checked with the finger meter.

## Scenario mode

Tap the buttons on the devices to move through each scenario. The highlighted button is what Abu Fahad chooses, and nothing moves on until you tap. **Auto play** runs both scenarios by itself (useful for a screen recording). Each step shows:

- the **scene** (time, place and situation),
- the **devices** (watch, phone and pillbox),
- a **live log** of what happens beyond the screen: the light, the vibration (the screen shakes, and the device vibrates on a phone), **spoken voice prompts** in the browser, and Abu Fahad's own actions and voice replies.

You can also tap the buttons on the devices, use **Next** and **Back**, or the arrow keys. **Sound: on/off** turns the voice and sounds on or off.

![Scenario 1 in context](screenshots/scenario1-in-context.png)
![Scenario 2 in context](screenshots/scenario2-in-context.png)

## Human-centred AI principles

- **High human control and high automation** (Shneiderman's two-dimensional HCAI framework). Low-risk, reversible tasks such as logging are automated. Medical, personal and religious decisions stay with the user.
- **Usability goals:** safety, learnability and efficiency. **Design principles:** visibility, feedback and constraints.
- **Calibrated trust:** the system explains its reasons and limits, so the user neither over-trusts nor ignores it.
- **Inclusive design:** large high-contrast text, 44 px touch targets, and non-visual cues (voice, vibration and light).

## How to run

No installation and no build step. It is a single `index.html` file.

- Online: open the live demo link above.
- Offline: download the repository and open `index.html` in Chrome, Edge or Safari.

## Tech

Plain HTML, CSS and JavaScript in one file. It uses the Web Speech API for the spoken prompts, the Web Audio API for the chime and buzz, and the Vibration API on supported phones. Glucose values and times are the scenario values from the project, **not real patient data**.

## Team

- Abdulsalam Alasmari (team leader)
- Mohammad Alduaiji

The prototype code was generated with the help of Claude (Anthropic), an AI assistant, from the team's own persona, scenarios and design decisions, and was reviewed by the team.

> This is a course prototype for learning purposes. It is not a medical device and must not be used for real treatment decisions.

# Accessibility Compliance Notes

**Project:** Team Room, VR Team-Based Learning (Anatomy and Physiology)
**Files:** team-room-vr-tbl.html, team-room-voices.js, team-room-instructor-key.html
**Date:** December 22, 2026

## 1. Target
WCAG 2.2 AA on the web pages. An automated check (axe-core, A through AAA contrast plus best practices) ran on eight student views at desktop and phone width, and on the instructor key.

## 2. Color contrast
| Use | Pair | Ratio | Result |
|---|---|---|---|
| Body text | #CFCFD3 on #1B1B1D | 11.1:1 | AAA |
| Headings | #FAFAF9 on #1B1B1D | 16.5:1 | AAA |
| Card text | #FAFAF9 on #26262C | 14.4:1 | AAA |
| Card notes | #CFCFD3 on #26262C | 9.7:1 | AAA |
| Champagne labels and links | #D9BC82 on #1B1B1D | 9.4:1 | AAA |
| Champagne on a card | #D9BC82 on #26262C | 8.2:1 | AAA |
| Champagne on a selected card | #D9BC82 on #322D24 | 7.5:1 | AAA |
| Main button | #FAFAF9 on #8B3A2E | 7.3:1 | AAA |
| Main button, hover | #FAFAF9 on #A34838 | 5.7:1 | AA |
| Voice button when on | #1B1B1D on #D9BC82 | 9.4:1 | AAA |

The oxblood line beside each teammate's words is decoration (2.9:1). The teammate's name carries the meaning.

## 3. Keyboard
Full sessions in three topics (one physiology, one anatomy, one lab) were completed by script with focus and the Enter key only. Focus moves to the new heading on each step and was never lost. All model controls are buttons.

## 4. Screen reader
**Not tested with a real screen reader yet.** Built in: landmarks, headings, a live region that reads teammate replies, named vote lists, and labels that give the points placed.

## 5. Sound and motion
Voices are off until the student turns them on, and every spoken line is also shown as text. "Pause beat" stops the heartbeat. With reduced motion turned on, the heart starts paused and view changes are instant.

## 6. Known limits
- VR mode has no screen reader support. The web page gives the same questions, choices, and teammate replies.
- Not yet tested on a physical Meta headset. Tested with a simulated Quest 3.
- Long answer explanations scroll on the VR board with Up and Down buttons or the thumbstick.
- Natural recorded voices cover the heart topic. Other topics use the voice built into the student's device, if it has one.

## 7. Reviewer
Prepared by Claude. Human review pending: Dr. Sharilyn Rennie.

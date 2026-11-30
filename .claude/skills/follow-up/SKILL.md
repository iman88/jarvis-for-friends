---
name: follow-up
description: When a recruiter or company replies about a job (email, LinkedIn message, call notes, interview invite), save the job details, update the existing application instead of adding a duplicate, research the company and any agency behind it, check the fit against the user's own CV, prepare the interview, and draft a reply for the user to approve. Use when the user pastes or describes a reply, says "I heard back", "I have an interview", "prepare me for the interview", or asks about a company they are talking to.
---

# Follow-up: after you hear back

Always read `me/profile.md`, `me/cv.md` and `me/applications.md` first. Everything this skill writes
goes in `me/`, which is never committed.

Start the answer to the user with the conclusion (good fit or not, the one thing to do next), then
the details. Keep the chat short; the full material goes in the files.

## 1. Save what came in

- Make a folder `me/notes/YYYY-MM-<company>/` (lowercase, hyphens; the agency's name if the client
  isn't named yet).
- `job-description.md`: the job text **as written** (paste it, don't summarise), where it came from
  (agency, recruiter's name and role, date), and the practical facts: contract type, rate or salary,
  length, remote or hybrid, location, notice period, start date. Mark anything not stated as "not
  stated".
- Keep other people's data to what the job needs: the recruiter's name and company are enough. No
  phone numbers or emails of third parties in the notes unless the user wants them there.

## 2. Find the existing application first

Search `me/applications.md` for the company, the agency and the role before adding anything. A
"new" message is often about a role already in the tracker (a second recruiter, a renamed title,
the same agency writing again). If it matches, **update that row**: stage, next step, and a link
to the notes folder. Add a new row only when it really is a new role. Tell the user which one it was.

## 3. Company research (agency and client)

Research both the agency and the company the work is for. Use web search and the company's own
site; note every source you used at the end of the file.

- **What they do**, size, founded, where they are, whether they work remote, recent news.
- **Who the work is really for.** A consultancy or agency usually places you at one of *their*
  clients: name the likely end client or say it's unknown, and add "which client is it?" to the
  questions. The stack, the time zone and the rules (security, tools, AI use) are often the end
  client's.
- **Same-name trap:** check that every source is about the same company (same website, country,
  business). Say so when you find a namesake.
- **Claims are claims:** client logos and "trusted by" lists on a company's own site are
  self-reported. Say so.
- **Red flags**, plainly: unpaid tests longer than a few hours, vague role, pay far below the
  market, a fully remote ad that turns out hybrid on the careers page, pressure to decide today.

Write it into `review.md` under "The companies".

## 4. Fit review (`review.md`)

Compare the job with **the user's own CV and what they told you**, never with invented experience.

| They ask | What you have (from me/cv.md) | Fit |
|---|---|---|

- Fit is Strong, Good, Partial or Gap. Be honest about gaps: a gap named early is a prepared answer,
  a gap hidden is a bad moment in the interview.
- **For each gap, a short honest answer** the user can say: what they have that is close, and how
  fast they would learn the rest. If a small practice task before the interview would close a gap
  (an evening with a tool they lack), suggest it.
- **Practical check** against `me/profile.md`: location, remote/hybrid, contract type, pay, notice,
  languages. Flag anything that breaks their rules.
- **Verdict first** at the top of the file, in two or three lines.

## 5. Interview prep (`interview-prep.md`)

- **Logistics:** date, time **with the time zone converted to the user's**, format (video, phone,
  on site), who they meet, how long. If two interviews are on the same day, check they don't
  clash.
- **60-second intro** tailored to this job, in the user's words.
- **3-5 stories** from their CV, each 2 minutes (situation, what *they* did, result, what they
  learned), mapped to what the job asks. Numbers only if the user gave them and can share them.
- **Likely questions** for this role (technical and behavioural) with short answer notes from their
  experience, including the gap answers from step 4.
- **Questions to ask them:** the role, the team, how success is measured, the end client, tools,
  contract details. Ask sensitive things (pay, remote, tools allowed) neutrally.
- If the user wants, run a **mock interview** in the chat: ask one question at a time, wait, then
  give short, specific feedback.

## 6. Reply draft

If the message expects an answer (CV, availability, phone number, time slot), write a short reply
in plain words and **show it; never send it** without an explicit OK. Attach the right CV version
(`me/cv.pdf`, or a tailored one from the cv skill). The user sends it themselves unless they ask you
to send it through the browser.

## 7. Log

Update the tracker row (step 2): stage (Screening, Take-home, Interviews...), material sent, next
step with the date, and the link to `me/notes/...`. After the interview, add one line on how it
went and what to improve; after a rejection, one lesson if there is one, then move on.

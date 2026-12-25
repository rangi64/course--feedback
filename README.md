# Course feedback

A single-page course feedback form with a live results dashboard. Participants give a 1–5 star rating, their name, mobile number and a short comment. The average rating, rating distribution and newest comments update on the same page.

## Where responses are saved

**Responses save only in the published Claude artifact.** The page stores them in the artifact's own database, which exists only inside Claude.

A copy hosted anywhere else, including GitHub Pages, or `index.html` opened from your computer, shows the form but cannot save or display responses. It shows a "Live data is unavailable" message and the Submit button stays disabled.

## Files

- `index.html`: the whole page (HTML, CSS and JavaScript, with no build step or dependencies).

This repository is a copy of the page. Changes merged here do not update the artifact; it has to be republished in Claude.

## Privacy

The form collects names and mobile numbers. Never commit responses, exports or screenshots that contain participant details to this repository.

Access to the stored mobile numbers is controlled by the artifact's database rules, which are not part of `index.html`. Participants can read only their own record (`phones/<their id>`), and the facilitator can read them all. Anyone reusing this page with another database must set up those rules again.

## Repeat submissions

The form blocks a second response with the same mobile number from the same Claude account. It cannot block the same number used from a different account, because that check would need participants' browsers to read other people's records. Instead, the facilitator sees "Same number used more than once" on those responses.
